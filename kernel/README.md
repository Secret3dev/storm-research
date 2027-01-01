# TDX direct-map patch (`v4`)

A patch for the host kernel of a machine that runs Intel TDX guests.

While a guest or the TDX module owns a page of memory — guest private RAM, Secure EPT page tables, or TD control pages (`TDR`, `TDCS`, `TDVPR`, `TDCX`) — the host kernel has no present mapping of that page in its direct map.

`v4` keeps every `v3` direct-map protection and eliminates the hot-path per-4 KiB cross-CPU TLB shootdown for guest private RAM by maintaining a **pre-shielded direct-map page pool**: pages are split to 4 KiB, cache-flushed, and unmapped (`P=0`) in 64 MiB background batches (one `flush_tlb_all()` per 16,384 pages), handed directly to `guest_memfd` from per-CPU 512-page magazines (per-CPU spinlock), diverted locklessly in `__free_pages_prepare()` on teardown, and scrubbed asynchronously back to host ownership via write-combining (`WC`) `use_temporary_mm()` `MOVDIR64B` + `CLFLUSHOPT` workers.

**Status:** Direct-map shielding is **confirmed working** against runtime SMI storms (9 consecutive days, 0 runtime storms on `v1`/`v2`, where stock kernels hit storms in 4 minutes to 22.5 hours; 8/8 concurrent TDs and 8/8 consecutive live teardowns on `v3`). **`v4`** (`7.0.0-38-generic`) passed a **10,000,000-cycle** off-host burn-in (`0` `#PF`, `0` splats, `0` leaks, `0` `memcg` drift) and live Xeon 6746E hardware benchmarks (`5.89 s` median / `5.32 s` best cold boot for a 24 GiB confidential build TD, `0` `pool_fallback_v3`, `0` SMIs). See [Results](../README.md#results-confirmed-working) on the front page.

## Target

| | |
|---|---|
| CPU | Intel Xeon 6746E (Sierra Forest), one socket, 112 cores |
| Host OS | Ubuntu 26.04 LTS, amd64 |
| Kernel source | Ubuntu `linux` `7.0.0-44.44` (built as `7.0.0-38-generic`) |
| TDX module | 1.5.36 |
| Guests | QEMU 10.2, private memory from `guest_memfd` |

Nothing in the patch is hardcoded to a specific CPU model. It changes code that every TDX host on this kernel runs, and enables `MOVDIR64B` reset on any CPU reporting `X86_FEATURE_MOVDIR64B`. The table is the platform where it has been verified.

On a different kernel version the patch has to be carried over by hand. `build.sh` stops when it does not apply cleanly (`-F 0`).

## Why

In TDX integrity mode, every 64-byte cache line carries a hardware TD-owner bit set when written with a TD's private KeyID. A host-key read returns zeros and does not poison memory, but a host-key **write** or dirty cache-line **write-back** clears the TD-owner bit and marks the 64-byte line poisoned. When a guest reads a poisoned line, it raises a machine check — which on hosts lacking `SEAM_NR` turns into the [SMI storm](../guard/README.md#the-problem). On this host, rapid TD teardown after suspected poisoning has also ended in an unrecoverable machine check (`CATERR`) and host reset.

By default, the Linux host kernel keeps all RAM mapped writable in its direct map — including TDX guest private pages, Secure EPT tables, and TD control pages. In addition, upstream Linux 7.0 gates `tdx_quirk_reset_paddr()` (`MOVDIR64B` full-line reset on page reclaim) on `X86_BUG_TDX_PW_MCE`, which is only set on Sapphire Rapids / Emerald Rapids and skipped on Xeon 6746E (Sierra Forest).

`v3` closed the direct-map window for guest RAM, Secure EPT, and TD control pages, but hiding each 4 KiB guest page individually at `TDH.MEM.PAGE.ADD`/`AUG` time required a cross-CPU TLB shootdown (`flush_tlb_kernel_range()`) on every page fault — costing several seconds of IPI overhead during cold boot of ephemeral TDs on a 112-core host. `v4` moves direct-map unmapping and reclaim scrubbing off the fault/teardown hot path while keeping every page strictly `P=0` while TDX-owned.

## Exactly what `v4` does

1. **Pre-shielded 4 KiB page pool (`tdx-pool-refill`).**
   - At `late_initcall` (when `X86_FEATURE_TDX_HOST_PLATFORM` is present, or `tdx_pool_selftest=1` is passed on an off-host test VM), `v4` allocates three `max_pfn`-bounded PFN bitmaps (`shielded`, `in_seam`, `needs_scrub`; every lookup checks `pfn < tdx_bitmap_nr_pfns && pfn_valid(pfn)`) and enables the `tdx_pool_active` static key.
   - `tdx-pool-refill` allocates order-0 `GFP_KERNEL | __GFP_ZERO` pages in batches of up to 16,384 pages (64 MiB), splits each to 4 KiB, runs `CLFLUSHOPT`, clears the direct-map PTE (`P=0`), sets `shielded`, issues **one** `flush_tlb_all()` for the entire 64 MiB batch, runs post-unmap write-combining (`WC`) `CLFLUSHOPT` + `mb()`, and publishes the pages into a global pool feeding per-CPU 512-page magazines (`tdx_pool_mags`, per-CPU spinlock).
2. **Zero-IPI guest RAM fault and teardown hot path.**
   - `virt/kvm/guest_memfd.c` allocates order-0 pages from `tdx_pool_alloc_page()` and marks them `folio_mark_uptodate()` (pre-zeroed and already `P=0`), so `kvm_gmem_get_pfn()` never dereferences the direct map via `clear_highpage()`. `GUEST_MEMFD_FLAG_MMAP` and `GUEST_MEMFD_FLAG_INIT_SHARED` are rejected for TDX-shielded inodes, and non-private KVM MMU / `kvm_vcpu_map()` paths assert `KVM_BUG_ON(tdx_pfn_is_shielded(...))`.
   - `tdh_mem_page_add()` and `tdh_mem_page_aug()` detect already-shielded pool pages (`tdx_pfn_is_shielded()`), mark `in_seam` + `needs_scrub` before the SEAMCALL (reversing on failure), and skip the per-page TLB shootdown. `tdh_mem_page_add()` still flushes the `P=1` source page before `TDH.MEM.PAGE.ADD`. If the pool is ever empty, both paths fall back seamlessly to `v3` immediate-hide (`pool_fallback_v3`).
   - On private page removal (`tdx_sept_remove_private_spte()`), `tdx_clear_page_in_seam()` runs strictly after both `TDH.MEM.PAGE.REMOVE` and `TDH.PHYMEM.PAGE.WBINVD` succeed, leaving pool pages `P=0` in the direct map.
3. **Lockless `__free_pages_prepare()` divert and async WC `MOVDIR64B` scrub.**
   - In `mm/page_alloc.c`, `__free_pages_prepare()` runs `tdx_pool_check_compound_quarantine()`, `mem_cgroup_uncharge()`, and `tdx_pool_try_divert_free()` strictly **before** `kernel_poison_pages()`, `kernel_init_pages()` (`init_on_free`), and `arch_free_page()`, returning `false` to abort PCP/buddy insertion so a `P=0` page is never dereferenced or returned to the buddy allocator.
   - `tdx_pool_try_divert_free()` takes zero spinlocks: pages that still have `in_seam=1` are quarantined (`SetPageReserved`, `in_seam_quarantined`, `leak_pinned`); pages with `needs_scrub=1` are pushed onto lockless `tdx_scrub_llist` and woken via `irq_work_queue()`; unused clean pool pages return directly via `tdx_clean_return_llist`.
   - 2–4 `tdx-pool-scrub` kthreads (scaled to `clamp(online_cpus / 8, 2, 4)`) map up to 64 pages at a time into a per-worker non-global write-combining temporary `mm` (`pgprot_writecombine(PAGE_KERNEL) & ~_PAGE_GLOBAL`) via `preempt_disable()` + `use_temporary_mm()`, run 64× `MOVDIR64B` from `ZERO_PAGE(0)` → `mb()` → `clflush_cache_range()` → `pte_clear()` → `flush_tlb_one_user()` → `unuse_temporary_mm()`, clear `needs_scrub`, and republish clean `P=0` pages to the pool with zero cross-CPU TLB IPIs.
4. **Full `v3` shielding preserved for Secure EPT, TD control pages, and safety.**
   - Secure EPT (`TDH.MEM.SEPT.ADD`) and TD control pages (`TDR`, `TDCS`, `TDVPR`, `TDCX`) remain pre-split to 4 KiB on sleepable paths, hidden immediately after their SEAMCALLs, restored with `_PAGE_PRESENT | _PAGE_RW | _PAGE_GLOBAL` (`set_direct_map_default_global_noflush()`) on reclaim, and reset with `MOVDIR64B` on every CPU reporting `X86_FEATURE_MOVDIR64B`.
   - `tdx_leak_private_page()` is refcount-0 safe and idempotent (`SetPageReserved`), pinning any page whose reclaim or unshield fails (including all 3 `TDR` reclaim failure paths and all 5 `tdx_sept_remove_private_spte` error paths). Any `order > 0` compound page containing a shielded or `in_seam` sub-PFN is quarantined rather than split or freed.
5. **Dynamic pool sizing, shrinker, and CPU hotplug.**
   - Default target is `98304` MiB (96 GiB), tunable at boot via `tdx_pool_mb=<MiB>` or live via `/sys/kernel/mm/tdx_pool/target_mb`.
   - An automatic headroom floor keeps at least `128 GiB` available on hosts with `> 256 GiB` RAM, or at least `25%` of RAM available on smaller hosts/VMs.
   - Under host memory pressure (or when `target_mb` is lowered), the `tdx_preshield_pool` shrinker drains clean pages (including per-CPU magazines), restores `P | RW | G` via `set_direct_map_default_global_noflush()`, clears `shielded`, and returns them to the buddy allocator (`pool_shrink_restored`).
   - A `CPUHP_AP_ONLINE_DYN` callback (`tdx_pool_cpu_offline`) drains a dying CPU's 512-page magazine back to the global pool.
6. **Observability.** `/proc/tdx_direct_map` exports 21 live counters (all 14 `v3` counters first, followed by 7 `v4` pool counters), and `/sys/kernel/mm/tdx_pool/` exposes live controls and a boot-gated off-host selftest harness (`tdx_pool_selftest=1`).

| File | Change |
|---|---|
| `arch/x86/virt/vmx/tdx/tdx.c` | `v3` hide/unshield/S-EPT/control/MOVDIR64B paths; refcount-0 safe `tdx_leak_private_page()`; `max_pfn`-bounded PFN bitmaps; per-CPU 512-page magazines + CPUHP offline drain; `tdx-pool-refill` 64 MiB batched unmap; WC `use_temporary_mm()` `MOVDIR64B`+`CLFLUSHOPT` `tdx-pool-scrub` workers; shrinker buddy-restore; `/sys/kernel/mm/tdx_pool/`; 21-counter `/proc/tdx_direct_map`; `tdx_pool_selftest=1` harness |
| `arch/x86/kvm/vmx/tdx.c` | 4 KiB splits for `TDR`/`TDCS`/`TDVPR`/`TDCX`; `TDR` reclaim leak-pin on all 3 error paths; post-`REMOVE`+`WBINVD` `tdx_clear_page_in_seam()` keeping pool pages `P=0` (with `v3` unshield fallback and 5-path `err_leak`) |
| `mm/page_alloc.c` | `__free_pages_prepare()` compound quarantine + `mem_cgroup_uncharge()` + lockless `tdx_pool_try_divert_free()` strictly before poison / `init_on_free` / `arch_free_page()`, returning `false` |
| `virt/kvm/guest_memfd.c` | 4 KiB split fast-path plus order-0 `tdx_pool_alloc_page()` + `folio_mark_uptodate()` and `GUEST_MEMFD_FLAG_MMAP` / `GUEST_MEMFD_FLAG_INIT_SHARED` rejection for TDX inodes |
| `arch/x86/kvm/mmu/mmu.c`, `arch/x86/kvm/mmu/tdp_mmu.c`, `virt/kvm/kvm_main.c` | Sleepable 4 KiB split of `mmu_external_spt_cache` plus non-private KVM MMU / `kvm_vcpu_map()` `KVM_BUG_ON(tdx_pfn_is_shielded(...))` guards |
| `arch/x86/include/asm/tdx.h` | `v3` declarations plus `v4` pool, bitmap, divert, and `tdx_pool_active` static-key declarations |
| `arch/x86/mm/pat/set_memory.c`, `arch/x86/mm/tlb.c` | `set_direct_map_default_global_noflush()` and symbol exports for KVM module |

The complete unified diff is [`tdx-direct-map.patch`](tdx-direct-map.patch).

## What it costs

- **Guest private RAM faults and teardowns incur zero cross-CPU TLB shootdowns** while the pool has free pages (`pool_fallback_v3 == 0`). Only Secure EPT and TD control pages (a few hundred pages per TD) still perform individual shootdowns.
- **Pool memory reservation.** Up to `tdx_pool_mb` (default 96 GiB, capped by the host headroom floor) is held pre-shielded as order-0 `P=0` pages; the `tdx_preshield_pool` shrinker and live `target_mb` sysfs control return clean pages to the host allocator under memory pressure.
- **The direct map stays split** for pages that have passed through the pool or `v3` shielding; `DirectMap4k` in `/proc/meminfo` grows accordingly.
- **`CONFIG_DEBUG_PAGEALLOC` must remain disabled** (enforced by `build.sh`) because pre-shielded pool pages intentionally remain `P=0` in the direct map.
- **A stray kernel write to a hidden page is a kernel oops.** That is by design: with `kdump` enabled, any software writer that touches a hidden TD page leaves a full kernel stack trace instead of silently corrupting guest memory.

## Boot parameters and sysfs controls

| Parameter / Path | Default | Meaning |
|---|---|---|
| `tdx_pool_mb=<MiB>` | `98304` (96 GiB) | Initial pre-shielded pool target in MiB. Automatically capped by the host headroom floor (`>= 128 GiB` free on `> 256 GiB` hosts; `>= 25%` free on smaller hosts/VMs) |
| `tdx_pool_selftest=1` | `0` (off) | Enables `/sys/kernel/mm/tdx_pool/selftest` and allows pool init on non-TDX test VMs for off-host burn-in |
| `/sys/kernel/mm/tdx_pool/target_mb` | RW | Read or adjust target pool size live (lowering trims clean pages back to buddy) |
| `/sys/kernel/mm/tdx_pool/free_pages` | RO | Current clean `P=0` 4 KiB pages ready in pool + per-CPU magazines |
| `/sys/kernel/mm/tdx_pool/scrub_pending` | RO | Diverted pages awaiting async WC `MOVDIR64B` + `CLFLUSHOPT` scrub |
| `/sys/kernel/mm/tdx_pool/warmup_wait` | RW | Reading prints `ready <free>/<target>` or `warming <free>/<target>`; writing `<seconds>` (max `1800`) blocks until `free_pages >= target` |
| `/sys/kernel/mm/tdx_pool/selftest` | RW (`-EPERM` unless enabled) | Accepts `burnin [N]`, `memcg [N]`, `shrink [N]`, or `quarantine` when booted with `tdx_pool_selftest=1` |

## Build the packages

On Ubuntu 26.04, amd64. It does not have to be the TDX host.

```
sudo apt-get install -y curl dpkg-dev fakeroot patch python3
./build.sh
```

The first run stops if build dependencies are missing and prints the single `apt-get build-dep` command that installs them. Re-running `./build.sh` continues from where it stopped. Use a fresh work directory if `./build` still contains an earlier `v1`/`v2`/`v3` tree.

What the script does:

1. Downloads Ubuntu's `linux` `7.0.0-44.44` source from Launchpad and verifies its SHA-256 against the pinned `.dsc` hash.
2. Dry-runs and applies `tdx-direct-map.patch` with zero fuzz (`-F 0`).
3. Sets a distinct ABI number (`38` by default → `7.0.0-38-generic`) so the packages install beside Ubuntu's stock `7.0.0-44-generic` (and beside any `v3` `7.0.0-39-generic`) without replacing them.
4. Disables DWARF/BTF debug info and ensures `CONFIG_DEBUG_PAGEALLOC=n` while keeping the rest of Ubuntu's generic amd64 config intact.
5. Compiles, packs, and verifies that the built `System.map` contains all 33 `v3`+`v4` symbols, `CONFIG_INTEL_TDX_HOST=y`, `CONFIG_KVM_INTEL_TDX=y`, and no `CONFIG_DEBUG_PAGEALLOC=y`.

It never asks for root and installs nothing. The work directory defaults to `./build` and needs about 10 GB.

| Variable | Default | Meaning |
|---|---|---|
| `SOURCE_VERSION` | `7.0.0-44.44` | Ubuntu source version the patch targets |
| `ABI` | `38` | Package ABI number (`7.0.0-38-generic`). Staying below Ubuntu's `44` keeps Ubuntu's stock kernel first in GRUB |
| `JOBS` | every CPU | Parallel compile jobs |
| `KBUILD_BUILD_USER`, `KBUILD_BUILD_HOST` | `build`, `storm-research` | Recorded in `/proc/version` so the build machine's names stay out of the binary |

The path of the work directory is compiled into the kernel as well. A build that will be shared wants a path with nothing private in it.

The build produces two packages in the work directory:

```
linux-modules-7.0.0-38-generic_7.0.0-38.44_amd64.deb
linux-image-unsigned-7.0.0-38-generic_7.0.0-38.44_amd64.deb
```

## Install

Confirm no `7.0.0-38` kernel is installed already:

```
dpkg -l | grep 7.0.0-38
```

Install the modules package first, then the unsigned image:

```
sudo dpkg -i linux-modules-7.0.0-38-generic_7.0.0-38.44_amd64.deb
sudo dpkg -i linux-image-unsigned-7.0.0-38-generic_7.0.0-38.44_amd64.deb
ls /boot/vmlinuz-7.0.0-38-generic /boot/initrd.img-7.0.0-38-generic
```

Installing does not reboot and removes nothing. Ubuntu's stock `7.0.0-44-generic` kernel stays installed and stays GRUB entry 0.

- **Secure Boot.** The image is unsigned; Secure Boot must be disabled (or the image signed with a trusted MOK).
- **No headers package / no BTF.** DKMS out-of-tree modules and `/sys/kernel/btf/vmlinux` are not built.

## Boot it

`7.0.0-38` sorts below Ubuntu's `7.0.0-44`, so GRUB still defaults to Ubuntu's stock kernel. The patched kernel is `Ubuntu, with Linux 7.0.0-38-generic` under `Advanced options for Ubuntu`.

To select it for the next boot only:

```
sudo grub-reboot "Advanced options for Ubuntu>Ubuntu, with Linux 7.0.0-38-generic"
```

Notes:

- **One-shot fallback:** Any later reboot goes back to Ubuntu's stock kernel unless chosen or re-armed again.
- **GRUB on software RAID / LVM `/boot`:** GRUB clears a one-time choice by writing `/boot/grub/grubenv`, which it cannot write when `/boot` is on software RAID or LVM; clear it from Linux with `sudo grub-editenv /boot/grub/grubenv unset next_entry` if needed.
- **Pool warmup:** Wait for `/sys/kernel/mm/tdx_pool/warmup_wait` to report `ready` (or write a timeout in seconds, e.g. `echo 600 > /sys/kernel/mm/tdx_pool/warmup_wait`) before launching latency-sensitive TDs so they hit the warm pool with `pool_fallback_v3 == 0`.
- **Never software-reboot a host with a paused/stormed guest.** See [Why it never kills](../guard/README.md#why-it-never-kills).

## Check that it works

```
uname -r                                  # 7.0.0-38-generic
cat /sys/kernel/mm/tdx_pool/warmup_wait   # ready <free>/<target>
cat /proc/tdx_direct_map
grep DirectMap4k /proc/meminfo
```

| Counter | Counts | Healthy |
|---|---|---|
| `hide_ok` | Total pages removed from direct map via immediate-hide (`v3` path: S-EPT + TD control + any `pool_fallback_v3` RAM) | Rises on S-EPT/control allocs |
| `hide_fail` | Pages that could not be hidden (e.g. still a large page; left mapped safely) | `0` |
| `hide_full_flush` | Immediate hides that fell back to `flush_tlb_all()` (non-global PTE) | Small or `0` |
| `unshield_ok` | Total pages restored to direct map via `tdx_unshield_private_page()` (S-EPT + TD control + any `v3`-fallback RAM) | Rises as guests stop |
| `unshield_fail` | Pages that could not be restored or were already mapped as a large page (true restore failures leak via `leak_pinned`) | `0` (when `hide_fail == 0`) |
| `leak_pinned` | Pages intentionally pinned and leaked after a reclaim/unshield/quarantine failure | `0` |
| `leak_pin_fail` | Pages that could not be pinned | `0` |
| `sept_hide_ok` | Subset of `hide_ok`: Secure EPT pages hidden (`TDH.MEM.SEPT.ADD`) | Rises as guests map private memory |
| `sept_hide_fail` | Subset of `hide_fail`: Secure EPT pages that could not be hidden | `0` |
| `ctrl_hide_ok` | Subset of `hide_ok`: TD control pages hidden (`TDR`, `TDCS`, `TDVPR`, `TDCX`) | Rises when guests/vCPUs start |
| `ctrl_hide_fail` | Subset of `hide_fail`: TD control pages that could not be hidden | `0` |
| `reclaim_unshield_ok` | Secure EPT and TD control pages restored on reclaim (subset of `unshield_ok` while `hide_fail == 0`) | Rises when guests stop |
| `reclaim_unshield_fail` | Secure EPT / TD control pages that failed restore (leaked safely) | `0` |
| `reset_movdir64b_ok` | `MOVDIR64B` page resets executed (reclaim path plus async `tdx-pool-scrub` WC resets) | Rises on reclaim / pool scrub |
| `pool_free_pages` | Clean pre-shielded `P=0` 4 KiB pages currently available in the pool + per-CPU magazines | Near `target_mb * 256` after warmup |
| `pool_hit` | Guest private RAM pages served directly from the pre-shielded pool (zero hot-path TLB IPIs) | Rises as guests boot / fault RAM |
| `pool_fallback_v3` | Guest private RAM `ADD`/`AUG` calls that fell back to `v3` immediate-hide because the pool was empty | `0` when pool is sized above active demand |
| `pool_refill_pages` | Pages newly allocated, split, flushed, unmapped in 64 MiB batches, and published by `tdx-pool-refill` | Rises during initial warmup and refill |
| `pool_scrub_pages` | Diverted pool pages asynchronously scrubbed via WC `MOVDIR64B` + `CLFLUSHOPT` and republished | Rises as guests free RAM / stop |
| `pool_shrink_restored` | Clean pool pages restored (`P\|RW\|G`) and returned to the buddy allocator by the shrinker or `target_mb` trim | `0` unless trimmed / under memory pressure |
| `in_seam_quarantined` | Pool pages freed while `in_seam=1` and quarantined via `SetPageReserved` rather than scrubbed or recycled | `0` |

Counters reset to `0` on every boot.

## Off-host selftest & burn-in

Before deploying to a TDX host, the `v4` pool lifecycle can be stress-tested inside a plain multi-vCPU QEMU/KVM VM by booting `7.0.0-38-generic` with `tdx_pool_selftest=1 tdx_pool_mb=512 init_on_alloc=1 init_on_free=1`:

```
echo 60 > /sys/kernel/mm/tdx_pool/warmup_wait
echo "burnin 10000000" > /sys/kernel/mm/tdx_pool/selftest   # 4 threads, 10M cycles
echo "memcg 10000" > /sys/kernel/mm/tdx_pool/selftest       # run inside a fresh cgroupv2; verify memory.current returns to 0
echo "shrink 2048" > /sys/kernel/mm/tdx_pool/selftest       # buddy-restore shrinker path
echo "quarantine" > /sys/kernel/mm/tdx_pool/selftest        # compound, refcount-0 leak, in_seam=1, out-of-range PFN
cat /sys/kernel/mm/tdx_pool/selftest
```

This harness was verified off-host across **10,000,000** burn-in cycles, **10,000** `memcg` charge/uncharge cycles (`0` drift), **5×** `drop_caches` passes, **5×** CPU hotplug offline/online magazine drains, shrinker trim, and fault-injection quarantine checks with **`0` `#PF`, `0` kernel splats, and `0` unexpected leaks**.

## Go back

Reboot into Ubuntu's stock kernel (or `v3` `7.0.0-39-generic`), then:

```
sudo apt-get remove --purge linux-image-unsigned-7.0.0-38-generic linux-modules-7.0.0-38-generic
```

## Evolution (`v1` → `v4`)

1. **No freeing while unmapped (fixed in `v2`):** Failed reclaims or unshields pin and leak the page (`tdx_leak_private_page`) rather than returning an unmapped page to the buddy allocator.
2. **Safe reuse across PCIDs (fixed in `v2`):** Direct-map restore sets `_PAGE_GLOBAL` in a single CPA update (`set_direct_map_default_global_noflush()`), and hide falls back to `flush_tlb_all()` if `_PAGE_GLOBAL` is ever missing.
3. **Fast-path 4 KiB check and no redundant restore flush (fixed in `v2`):** Already-4 KiB pages skip the CPA lock, and NP→P restores skip TLB shootdowns.
4. **Secure EPT and TD control pages hidden + `MOVDIR64B` wipe on reclaim (added in `v3`):** Closes the remaining S-EPT and TD control-page direct-map window and runs `MOVDIR64B` on every CPU with `X86_FEATURE_MOVDIR64B`.
5. **Pre-shielded direct-map page pool + WC async scrub (added in `v4`):** Eliminates per-4 KiB cross-CPU TLB shootdowns on guest private RAM faults and teardowns via batched 64 MiB background pre-unmapping, per-CPU 512-page magazines (per-CPU spinlock), lockless `__free_pages_prepare()` diversion, async WC `use_temporary_mm()` `MOVDIR64B`+`CLFLUSHOPT` scrub workers, refcount-0 safe quarantine, shrinker buddy-restore, and CPU hotplug draining.

## What it does not cover

- **Writes outside the host kernel direct map:** DMA devices, SMM firmware, or the TDX module itself.
- **The SMI loop:** If a line is damaged outside the direct map, a host without `SEAM_NR` still enters an SMI storm on a guest read. Keep [`guard/`](../guard/) enabled.

## License

The patch is a change to the Linux kernel and carries the kernel's license, GPL-2.0-only. `build.sh` is MIT, like the rest of this repository.
