# Modular Custom Linux 7.0 TDX Host Kernel (`v5` — DRAFT)

> **DRAFT — Awaiting Live Hardware Proof.**
> `v5` (`7.0.0-37-generic`) has passed full off-host Debug-Hardened and Production `.deb` QEMU burn-in suites (`ALL PASS`, zero kernel splats, zero `#PF`, zero unexpected leaks). Live 6th-Gen TDX hardware 0-SMI verification, cold-boot / dirty-teardown timings, and live workload benchmarks are pending and will be recorded here before `v5` is promoted to confirmed production status.

A modular, auditable host-kernel patch series for Linux `7.0` machines running Intel TDX confidential VMs.

While a guest or the TDX module owns a page of memory — guest private RAM (4 KiB or 2 MiB), Secure EPT page tables, or TD control pages (`TDR`, `TDCS`, `TDVPR`, `TDCX`) — the host kernel has no present mapping of that page in its direct map.

`v5` evolves the single direct-map shielding patch into a **6-patch modular custom TDX host kernel** targeting Ubuntu 26.04 (`linux` `7.0.0-44.44`, built side-by-side as `7.0.0-37-generic`):

1. **`0001` (`v4` base):** Direct-map shielding + pre-shielded 4 KiB `P=0` page pool + lockless `__free_pages_prepare()` divert + async write-combining (`WC`) `use_temporary_mm()` `MOVDIR64B` + `CLFLUSHOPT` scrub.
2. **`0002` (refill/trim hysteresis):** Pool refill and trim hysteresis (`effective = free + scrub_pending`, low watermark `target - max(target/10, 262144)` floored at `target/2`, high watermark `target + max(target/20, 131072)`, 2 s idle debounce, mandatory warmup/selftest/pressure/shrink bypasses).
3. **`0003` (zero-IPI S-EPT & control pages):** Pre-shielded pool allocation for Secure EPT and TD control pages (`TDR`, `TDCS`, `TDVPR`, `TDCX`) — eliminating steady-state per-page `hide_ok` shootdowns during TD creation and growth.
4. **`0004` (`maple_tree` memory attributes):** Range-native `struct maple_tree` replacing per-GFN `xarray` for `kvm->mem_attr_tree`.
5. **`0005` (`2 MiB` S-EPT & bimodal pool):** `PG_LEVEL_2M` TDX private Secure EPT + bimodal `2 MiB / 4 KiB` pre-shielded direct-map pool (`__pmd(0)` ↔ `PAGE_KERNEL_LARGE`, `512 × TDH.PHYMEM.PAGE.WBINVD`, fault/conversion `DEMOTE` + `TDH.MEM.RANGE.UNBLOCK` error recovery, partial-punch locked `tdx_split_2m_folio()`, housekeeping `scrub_cpus`, 31 `/proc/tdx_direct_map` counters, extended off-host selftest).
6. **`0006` (batched initial population):** 64-page batched `KVM_TDX_INIT_MEM_REGION` population.

**Status:** Direct-map shielding (`v1`–`v4`) is **confirmed working** against runtime SMI storms on 6th-Gen TDX hardware (9 consecutive days, 0 runtime storms on `v1`/`v2`; 8/8 concurrent TDs and 8/8 consecutive live teardowns on `v3`; `5.89 s` median / `5.32 s` best 24 GiB TD boot with `0` SMIs and `0` fallbacks on `v4`). **`v5`** (`7.0.0-37-generic`) is **off-host QEMU burn-in verified** (both Debug-Hardened and Production `.deb` suites `ALL PASS`, 0 splats, 0 `#PF`, 0 unexpected leaks) and **awaiting live 6th-Gen TDX hardware 0-SMI proof**. See [Results](../README.md#results).

## Target

| | |
|---|---|
| CPU | 6th-Gen TDX E-core server, single socket, 112 cores |
| Host OS | Ubuntu 26.04 LTS, amd64 |
| Kernel source | Ubuntu `linux` `7.0.0-44.44` (built as `7.0.0-37-generic`) |
| TDX module | 1.5.36 |
| Guests | QEMU 10.2, private memory from `guest_memfd` |

Nothing in the patch series is hardcoded to a specific CPU model. It changes code that every TDX host on this kernel runs, and enables `MOVDIR64B` reset on any CPU reporting `X86_FEATURE_MOVDIR64B`.

On a different kernel version the patch series has to be carried over by hand. `build.sh` stops when it does not apply cleanly (`-F 0`).

## Why

In TDX integrity mode, every 64-byte cache line carries a hardware TD-owner bit set when written with a TD's private KeyID. A host-key read returns zeros and does not poison memory, but a host-key **write** or dirty cache-line **write-back** clears the TD-owner bit and marks the 64-byte line poisoned. When a guest reads a poisoned line, it raises a machine check — which on hosts lacking `SEAM_NR` turns into the [SMI storm](../guard/README.md#the-problem). Rapid TD teardown after suspected poisoning has also ended in an unrecoverable machine check (`CATERR`) and host reset.

By default, the Linux host kernel keeps all RAM mapped writable in its direct map — including TDX guest private pages, Secure EPT tables, and TD control pages. In addition, upstream Linux 7.0 gates `tdx_quirk_reset_paddr()` (`MOVDIR64B` full-line reset on page reclaim) on `X86_BUG_TDX_PW_MCE`, which is only set on 4th/5th-Gen TDX platforms and skipped on 6th-Gen E-core TDX platforms.

- `v3` closed the direct-map window for guest RAM, Secure EPT, and TD control pages, at the cost of per-4 KiB cross-CPU TLB shootdowns during guest boot and faults.
- `v4` moved 4 KiB guest private RAM unmapping and reclaim scrubbing off the hot path via a pre-shielded `P=0` page pool and async WC `MOVDIR64B` scrub workers.
- `v5` removes the remaining architectural bottlenecks on large confidential hosts: per-page S-EPT/control-page shootdowns, background refill churn during burst allocations, per-GFN `xarray` overhead on multi-GiB `guest_memfd` ranges, 4 KiB-only TDX private S-EPT mappings and page faults, and single-page `KVM_TDX_INIT_MEM_REGION` ioctl loops.

## Modular patch series (`patches/0001..0006`)

All six patches live under [`patches/`](patches/) and apply cleanly with `patch -p1 -F 0` in order against pristine Ubuntu `linux` `7.0.0-44.44`. The unified [`tdx-direct-map.patch`](tdx-direct-map.patch) is byte-for-byte equivalent to applying `0001..0006` sequentially.

| Patch | Component | What it changes |
|---|---|---|
| [`0001-tdx-direct-map-shield-pool-v4.patch`](patches/0001-tdx-direct-map-shield-pool-v4.patch) | `v4` direct-map shield + 4 KiB pool | `max_pfn`-bounded PFN bitmaps (`shielded`, `in_seam`, `needs_scrub`), `tdx-pool-refill` 64 MiB batched unmap (`1` `flush_tlb_all()` per 16,384 pages), per-CPU 512-page magazines + CPUHP offline drain, lockless `__free_pages_prepare()` divert before `kernel_poison_pages()` / `init_on_free` / `arch_free_page()`, WC `use_temporary_mm()` `MOVDIR64B` + `CLFLUSHOPT` async scrub workers, refcount-0 safe `tdx_leak_private_page()` quarantine, shrinker buddy restore, and `MOVDIR64B` reclaim on all `X86_FEATURE_MOVDIR64B` CPUs |
| [`0002-tdx-pool-refill-hysteresis.patch`](patches/0002-tdx-pool-refill-hysteresis.patch) | Refill/trim hysteresis | Tracks `effective = free + scrub_pending` against `low = target - max(target/10, 262144)` (floored at `target/2`) and `high = target + max(target/20, 131072)` with a 2 s (`2 * HZ`) idle debounce (`tdx_pool_last_alloc_jiffies`) synced identically between loop and wait predicate, plus mandatory bypasses for explicit warmup, selftest, host memory pressure, and target shrink |
| [`0003-tdx-pool-sept-ctrl-zero-ipi.patch`](patches/0003-tdx-pool-sept-ctrl-zero-ipi.patch) | Zero-IPI S-EPT & TD control pages | Serves Secure EPT pages (`mmu_topup_external_spt_cache_pool`) and TD control pages (`TDR`, `TDCS`, `TDVPR`, `TDCX`) from the pre-shielded `P=0` 4 KiB pool with zero hot-path TLB shootdowns (`hide_ok == 0` in steady state), skips redundant 4 KiB splits in `mmu_split_external_spt_cache_4k()`, preserves the critical `tdh_phymem_page_wbinvd_tdr()` → `tdx_clear_page_in_seam()` ordering on TDR reclaim, and retains `GFP_KERNEL_ACCOUNT` + `v3` immediate-hide fallback if the pool is empty |
| [`0004-kvm-mem-attr-maple-tree.patch`](patches/0004-kvm-mem-attr-maple-tree.patch) | `maple_tree` GPA memory attributes | Replaces per-GFN `xarray` (`kvm->mem_attr_array`) with a range-native `struct maple_tree` (`kvm->mem_attr_tree`, `MT_FLAGS_USE_RCU \| MT_FLAGS_LOCK_EXTERN` bound to `kvm->slots_lock`, locked `__mt_destroy()` on teardown) and `mas_walk()` range queries that handle empty trees and leading, middle, and trailing attribute gaps without per-4 KiB metadata scans |
| [`0005-kvm-tdx-2m-sept-bimodal-pool.patch`](patches/0005-kvm-tdx-2m-sept-bimodal-pool.patch) | `2 MiB` TDX S-EPT + bimodal `2M`/`4K` pool | Adds order-9 (`2 MiB`) pre-shielded direct-map folios (with separate `tdx_pool_2m_last_alloc_jiffies` debounce and folio watermark margins `max(target/10, 512)` / `max(target/20, 256)`) alongside the 4 KiB pool and enables `PG_LEVEL_2M` TDX private S-EPT mappings, fault/conversion `TDH.MEM.PAGE.DEMOTE` + `TDH.MEM.RANGE.UNBLOCK` recovery, `guest_memfd` partial-punch locked `tdx_split_2m_folio()`, housekeeping `scrub_cpus` cpumask, 31 `/proc/tdx_direct_map` counters, and extended off-host selftest coverage |
| [`0006-kvm-tdx-batch-init-mem-region.patch`](patches/0006-kvm-tdx-batch-init-mem-region.patch) | Batched `KVM_TDX_INIT_MEM_REGION` | Batches initial TD memory population (`kvm_gmem_populate()`) up to 64 pages per call instead of 1 page per iteration |

## Key `v5` design & safety invariants

1. **`__pmd(0)` `_PAGE_PSE` safety (`set_direct_map_2m_*`).**
   - `set_direct_map_2m_invalid_noflush()` captures `bool can_sleep = preemptible()` **before** taking `cpa_lock` (returning `-EAGAIN` if a covering 1 GiB PUD split is needed in a non-sleepable context), then clears the 2 MiB PMD leaf to `__pmd(0)` (clearing `_PAGE_PRESENT | _PAGE_PSE | _PAGE_PROTNONE` so `pmd_present()` is false and hardware page walks stop at PMD). The refill kthread unmaps in 64 MiB batches (`32 × 2 MiB`) followed by a single `flush_tlb_all()` and WC `CLFLUSHOPT`.
   - `set_direct_map_2m_default_global_noflush()` restores from `__pmd(0)` using the caller's saved folio PFN (`pfn_pmd(pfn, PAGE_KERNEL_LARGE)`), never reading `pmd_pfn()` on a zeroed PMD.
   - `set_direct_map_2m_split_np()` calls `might_sleep()`, allocates a fresh 4 KiB PTE table via `pte_alloc_one_kernel(&init_mm)` **before** taking `cpa_lock`, populates all 512 entries via `pfn_pte(pfn + i, np_prot)` (clearing `_PAGE_PRESENT | _PAGE_RW | _PAGE_DIRTY | _PAGE_PROTNONE` while retaining each sub-page PFN so later per-4 KiB restores work without ever exposing a sub-page as `P=1`), and installs the non-leaf PMD.
2. **`512 × TDH.PHYMEM.PAGE.WBINVD` on 2 MiB reclaim.**
   - When tearing down or reclaiming a `PG_LEVEL_2M` private S-EPT entry, KVM runs `TDH.PHYMEM.PAGE.WBINVD` across **all 512 constituent 4 KiB sub-pages** before calling `tdx_clear_pages_in_seam()`. If `TDH.MEM.PAGE.REMOVE` or any sub-page `WBINVD` fails, the entire 512-page folio is quarantined via `tdx_leak_private_pages()` so no un-WBINVD'd line can ever be scrubbed or reused.
3. **`[0, 10 MiB)` & TDVF 4 KiB boundary + fail-closed 2 MiB `AUG`.**
   - `KVM_TDX_INIT_MEM_REGION` (`TDH.MEM.PAGE.ADD`), low memory (`[0, 10 MiB)`, `gfn < 0xA00`), and the TDVF region (`0xFF000 <= gfn < 0x100000`) stay strictly 4 KiB.
   - `PG_LEVEL_2M` `TDH.MEM.PAGE.AUG` requires a 2 MiB-aligned GPA, uniform private attribute across the entire 2 MiB range (`maple_tree` range query), and an order-9 folio from `tdx_pool_alloc_folio_2m()`. If the 2 MiB pool is empty or any precondition is unmet, KVM fails closed to 4 KiB (`pool_2m_fallback_4k`) rather than issuing unshielded huge mappings.
4. **Fault/conversion `DEMOTE` vs. `guest_memfd` partial-punch `tdx_split_2m_folio()`.**
   - On fault or private↔shared attribute conversion inside a 2 MiB S-EPT mapping, KVM runs `split_external_spte` → `tdx_sept_split_private_spte()`: `TDH.MEM.RANGE.BLOCK(level=1)` → `TDH.MEM.TRACK` → `TDH.MEM.PAGE.DEMOTE` (SEAMCALL leaf 15) installing a pre-shielded 4 KiB S-EPT table under the MMU write lock. If `DEMOTE` fails, KVM issues `TDH.MEM.RANGE.UNBLOCK` (SEAMCALL leaf 39) to restore the blocked 2 MiB range cleanly and increments `pool_2m_demote_fail`. After live `DEMOTE`, the S-EPT is 4 KiB while the backing order-9 folio can remain `__pmd(0)` in the host direct map until punched.
   - On partial `guest_memfd` hole punches (`fallocate(PUNCH_HOLE)`) — and in the `split2m` selftest — KVM runs locked `tdx_split_2m_folio()`, which converts the unmapped `__pmd(0)` PMD into 512 PFN-retaining `P=0` 4 KiB PTEs (`set_direct_map_2m_split_np()`) and splits the folio via `split_folio()` with full error propagation.
5. **Housekeeping `scrub_cpus` affinity.**
   - `tdx_scrub_cpus=<cpulist>` (and live `/sys/kernel/mm/tdx_pool/scrub_cpus`) pins `tdx-pool-scrub` workers to designated housekeeping CPUs so background WC `MOVDIR64B` scrubbing does not contend with latency-sensitive guest vCPUs.

## Modified kernel files

| File | Change |
|---|---|
| `arch/x86/virt/vmx/tdx/tdx.c`, `arch/x86/virt/vmx/tdx/tdx.h` | `v3`/`v4` shielding + refill hysteresis + S-EPT/control pool SEAMCALL hooks + bimodal `2M`/`4K` pool, `tdh_mem_page_demote` (leaf 15), `tdh_mem_range_unblock` (leaf 39), `tdx_split_2m_folio`, `scrub_cpus` cpumask, 31-counter `/proc/tdx_direct_map`, 8-attribute `/sys/kernel/mm/tdx_pool/`, extended `tdx_pool_selftest=1` harness |
| `arch/x86/kvm/vmx/tdx.c`, `arch/x86/kvm/vmx/tdx_errno.h` | Pool-backed S-EPT & TD control pages with post-`wbinvd_tdr` `in_seam` invariant; `PG_LEVEL_2M` S-EPT `AUG`/`REMOVE` (`512 × WBINVD`), `[0, 10 MiB)` & TDVF 4K boundary, `split_external_spte` (`BLOCK`→`TRACK`→`DEMOTE` + `UNBLOCK` recovery); 64-page batched `KVM_TDX_INIT_MEM_REGION` |
| `arch/x86/mm/pat/set_memory.c`, `arch/x86/mm/tlb.c` | `set_direct_map_default_global_noflush()`, `set_direct_map_2m_invalid_noflush()`, `set_direct_map_2m_default_global_noflush()`, `set_direct_map_2m_split_np()`, and KVM symbol exports |
| `arch/x86/include/asm/tdx.h`, `arch/x86/include/asm/kvm-x86-ops.h`, `arch/x86/include/asm/kvm_host.h` | Pool, 2 MiB direct-map, `DEMOTE`/`UNBLOCK`, and `split_external_spte` declarations |
| `include/linux/kvm_host.h`, `virt/kvm/kvm_main.c` | Range-native `struct maple_tree mem_attr_tree` (`MT_FLAGS_USE_RCU \| MT_FLAGS_LOCK_EXTERN`), locked `__mt_destroy()`, `mas_walk()` range queries, and `kvm_vcpu_map()` shielded-PFN guard |
| `arch/x86/kvm/mmu/mmu.c`, `arch/x86/kvm/mmu/mmu_internal.h`, `arch/x86/kvm/mmu/tdp_mmu.c`, `arch/x86/kvm/mmu/tdp_mmu.h` | `mmu_topup_external_spt_cache_pool()` + skip redundant 4K split; `PG_LEVEL_2M` external S-EPT fault/zap/pre-zap demote + write-lock mirror split + non-private shielded-PFN guards |
| `virt/kvm/guest_memfd.c` | Bimodal `2M`/`4K` pool allocation (`tdx_pool_alloc_folio_2m()` / `tdx_pool_alloc_page()`), `folio_mark_uptodate()`, locked `tdx_split_2m_folio()` on partial punch, and `MMAP`/`INIT_SHARED` rejection for TDX inodes |
| `mm/page_alloc.c` | `__free_pages_prepare()` compound quarantine + `mem_cgroup_uncharge()` + lockless 4 KiB and 2 MiB (`order == 9`) divert strictly before `kernel_poison_pages()` / `init_on_free` / `arch_free_page()` |

## What it costs

- **Zero hot-path TLB shootdowns in steady state.** Guest private RAM (both 2 MiB and 4 KiB), Secure EPT, and TD control pages are all served from pre-shielded `P=0` pools (`hide_ok == 0`, `pool_fallback_v3 == 0` when pools are sized above active demand).
- **Pool memory reservation.** Up to `tdx_pool_mb` (default 96 GiB total, automatically split 50/50 between 4 KiB and 2 MiB pools when `tdx_pool_2m_mb=-1` and total `>= 64 MiB`, capped by the host headroom floor) is held pre-shielded; the shrinker and live sysfs controls return clean 4 KiB pages and 2 MiB folios to the buddy allocator under memory pressure.
- **Kernel config requirements.** `CONFIG_DEBUG_PAGEALLOC` must remain disabled (forced to `n` in Ubuntu annotations by `build.sh`) and `CONFIG_TRANSPARENT_HUGEPAGE=y` must be enabled (enabled by default in Ubuntu generic and verified post-build by `build.sh`).
- **A stray kernel write to a hidden page is a kernel oops.** By design: with `kdump` enabled, any software writer that touches a hidden TD page leaves a full kernel stack trace instead of silently corrupting guest memory.

## Boot parameters and sysfs controls

| Parameter / Path | Default | Meaning |
|---|---|---|
| `tdx_pool_mb=<MiB>` | `98304` (96 GiB) | Total pre-shielded pool target in MiB. Automatically capped by the host headroom floor (`>= 128 GiB` free on `> 256 GiB` hosts; `>= 25%` free on smaller hosts/VMs) |
| `tdx_pool_2m_mb=<MiB>` | `-1` (auto 50% when `>= 64 MiB`) | Target size in MiB for the order-9 (`2 MiB`) pre-shielded folio pool (`0` disables 2 MiB pool allocation) |
| `tdx_scrub_cpus=<cpulist>` | unset (all online CPUs) | Optional housekeeping CPU list pinning `tdx-pool-scrub` workers away from guest vCPU cores |
| `tdx_pool_selftest=1` | `0` (off) | Enables `/sys/kernel/mm/tdx_pool/selftest` and allows pool init on non-TDX test VMs for off-host burn-in |
| `/sys/kernel/mm/tdx_pool/target_mb` | RW | Read or adjust total pre-shielded pool target in MiB live (same total target as `tdx_pool_mb=`) |
| `/sys/kernel/mm/tdx_pool/target_2m_mb` | RW | Read or adjust 2 MiB folio pool target in MiB live (`-1` = auto 50%) |
| `/sys/kernel/mm/tdx_pool/free_pages` | RO | 4 KiB-equivalent total clean `P=0` pages across both pools (`4 KiB free + 512 × free 2 MiB folios`); differs from `/proc/tdx_direct_map`'s 4 KiB-only `pool_free_pages` |
| `/sys/kernel/mm/tdx_pool/free_2m_folios` | RO | Current clean `P=0` 2 MiB folios ready in the order-9 pool |
| `/sys/kernel/mm/tdx_pool/scrub_pending` | RO | Diverted pages (4 KiB + 512 × pending 2 MiB folios) awaiting async WC `MOVDIR64B` + `CLFLUSHOPT` scrub |
| `/sys/kernel/mm/tdx_pool/scrub_cpus` | RW | Read or update housekeeping CPU affinity mask for `tdx-pool-scrub` workers live |
| `/sys/kernel/mm/tdx_pool/warmup_wait` | RW | Reading prints `ready <total_4k_equiv_free>/<total_target_pages> (2m=<2m_free>/<2m_target>)` or `warming ...`; writing `<seconds>` (max `1800`) blocks until both pools reach target (or report stall) |
| `/sys/kernel/mm/tdx_pool/selftest` | RW (`-EPERM` unless enabled) | Accepts `burnin [N]`, `burnin2m [N]`, `memcg [N]`, `memcg2m [N]`, `split2m`, `shrink [N]`, `shrink2m [N]`, `maple [N]`, or `quarantine` when booted with `tdx_pool_selftest=1` |

## Build the packages

On Ubuntu 26.04, amd64. It does not have to be the TDX host.

```
sudo apt-get install -y curl dpkg-dev fakeroot patch python3
./build.sh
```

Set `USE_PATCH_SERIES=1 ./build.sh` to dry-run and apply `patches/0001..0006` sequentially instead of the unified `tdx-direct-map.patch` (both produce a byte-for-byte identical patched source tree).

The first run stops if build dependencies are missing and prints the single `apt-get build-dep` command that installs them. Re-running `./build.sh` continues from where it stopped. Use a fresh work directory if `./build` still contains an earlier `v1`/`v2`/`v3`/`v4` tree.

What the script does:

1. Downloads Ubuntu's `linux` `7.0.0-44.44` source from Launchpad and verifies its SHA-256 against the pinned `.dsc` hash.
2. Dry-runs and applies `tdx-direct-map.patch` (or verifies and applies `patches/0001..0006` in order) with zero fuzz (`-F 0`).
3. Sets a distinct ABI number (`37` by default → `7.0.0-37-generic`) so the packages install beside Ubuntu's stock `7.0.0-44-generic` (and beside any `v4` `7.0.0-38-generic` / `v3` `7.0.0-39-generic`) without replacing them.
4. Disables DWARF/BTF debug info and sets `CONFIG_DEBUG_PAGEALLOC=n` in annotations while keeping the rest of Ubuntu's generic amd64 config intact.
5. Compiles, packs, and verifies that the built `System.map` contains all **55** `v3`+`v4`+`v5` symbols (19 `v3` + 14 `v4` + 22 `v5`), `CONFIG_INTEL_TDX_HOST=y`, `CONFIG_KVM_INTEL_TDX=y`, `CONFIG_TRANSPARENT_HUGEPAGE=y`, and no `CONFIG_DEBUG_PAGEALLOC=y`.

| Variable | Default | Meaning |
|---|---|---|
| `SOURCE_VERSION` | `7.0.0-44.44` | Ubuntu source version the patch series targets |
| `ABI` | `37` | Package ABI number (`7.0.0-37-generic`). Staying below Ubuntu's `44` keeps Ubuntu's stock kernel first in GRUB |
| `JOBS` | every CPU | Parallel compile jobs |
| `USE_PATCH_SERIES` | `0` | Set to `1` to verify and apply `patches/0001..0006` sequentially |
| `KBUILD_BUILD_USER`, `KBUILD_BUILD_HOST` | `build`, `storm-research` | Recorded in `/proc/version` so the build machine's names stay out of the binary |

The build produces two packages in the work directory:

```
linux-modules-7.0.0-37-generic_7.0.0-37.44_amd64.deb
linux-image-unsigned-7.0.0-37-generic_7.0.0-37.44_amd64.deb
```

## Install & boot

Confirm no `7.0.0-37` kernel is installed already, then install modules first:

```
dpkg -l | grep 7.0.0-37
sudo dpkg -i linux-modules-7.0.0-37-generic_7.0.0-37.44_amd64.deb
sudo dpkg -i linux-image-unsigned-7.0.0-37-generic_7.0.0-37.44_amd64.deb
ls /boot/vmlinuz-7.0.0-37-generic /boot/initrd.img-7.0.0-37-generic
```

Installing does not reboot and removes nothing. Ubuntu's stock `7.0.0-44-generic` kernel stays installed and stays GRUB entry 0 (`7.0.0-37` sorts below `7.0.0-44`).

To select it for the next boot only:

```
sudo grub-reboot "Advanced options for Ubuntu>Ubuntu, with Linux 7.0.0-37-generic"
```

- **Secure Boot:** The image is unsigned; Secure Boot must be disabled (or the image signed with a trusted MOK).
- **GRUB on software RAID / LVM `/boot`:** GRUB cannot write `/boot/grub/grubenv` on software RAID/LVM; use an EFI one-shot flag or clear `next_entry` from Linux with `sudo grub-editenv /boot/grub/grubenv unset next_entry`.
- **Pool warmup:** Wait for `/sys/kernel/mm/tdx_pool/warmup_wait` to report `ready` before launching latency-sensitive TDs.
- **Never software-reboot a host with a paused/stormed guest.** See [Why it never kills](../guard/README.md#why-it-never-kills).

## Check that it works (`/proc/tdx_direct_map` — 31 counters)

```
uname -r                                  # 7.0.0-37-generic
cat /sys/kernel/mm/tdx_pool/warmup_wait   # ready <total_4k_equiv_free>/<total_target_pages> (2m=<2m_free>/<2m_target>)
cat /proc/tdx_direct_map
```

| Counter | Counts | Healthy |
|---|---|---|
| `hide_ok` | Immediate-hide (`v3` fallback) direct-map unmaps | `0` on steady-state `v5` boots (S-EPT & control pages come from pool) |
| `hide_fail` | Pages that could not be hidden (left mapped safely) | `0` |
| `hide_full_flush` | Immediate hides that fell back to `flush_tlb_all()` | `0` |
| `unshield_ok` | Pages restored via `tdx_unshield_private_page()` (`v3` fallback path) | `0` in steady state |
| `unshield_fail` | Pages that failed direct-map restore (leaked safely via `leak_pinned`) | `0` |
| `leak_pinned` | Pages intentionally pinned and leaked after a reclaim/unshield/quarantine failure | `0` |
| `leak_pin_fail` | Pages that could not be pinned | `0` |
| `sept_hide_ok` | Subset of `hide_ok`: Secure EPT pages hidden via `v3` fallback | `0` when 4 KiB pool is warm |
| `sept_hide_fail` | Subset of `hide_fail`: Secure EPT pages that could not be hidden | `0` |
| `ctrl_hide_ok` | Subset of `hide_ok`: TD control pages hidden via `v3` fallback | `0` when 4 KiB pool is warm |
| `ctrl_hide_fail` | Subset of `hide_fail`: TD control pages that could not be hidden | `0` |
| `reclaim_unshield_ok` | S-EPT and TD control pages restored on `v3` fallback reclaim | `0` when 4 KiB pool is warm |
| `reclaim_unshield_fail` | S-EPT / TD control pages that failed restore (leaked safely) | `0` |
| `reset_movdir64b_ok` | `MOVDIR64B` page resets executed | Rises on reclaim / pool scrub |
| `pool_free_pages` | Clean pre-shielded `P=0` 4 KiB pages currently available (4 KiB pool only) | Near 4 KiB target after warmup |
| `pool_hit` | 4 KiB pages served from the pre-shielded pool (guest RAM, S-EPT, TD control) | Rises as guests boot / fault |
| `pool_fallback_v3` | Allocations that fell back to `v3` immediate-hide because the 4 KiB pool was empty | `0` |
| `pool_refill_pages` | 4 KiB pages allocated, split, flushed, and unmapped in 64 MiB batches | Rises on warmup / refill |
| `pool_scrub_pages` | Diverted 4 KiB pool pages scrubbed via WC `MOVDIR64B` + `CLFLUSHOPT` | Rises on guest free / teardown |
| `pool_shrink_restored` | Clean 4 KiB pool pages restored (`P\|RW\|G`) to buddy by shrinker/trim | `0` unless trimmed / under pressure |
| `in_seam_quarantined` | Pool pages freed while `in_seam=1` and quarantined via `SetPageReserved` | `0` |
| `pool_2m_free_folios` | Clean pre-shielded `P=0` order-9 (`2 MiB`) folios currently available | Near 2 MiB target after warmup |
| `pool_2m_hit` | `2 MiB` private guest RAM folios served from the order-9 pool | Rises as guests fault 2 MiB private RAM |
| `pool_2m_fallback_4k` | 2 MiB allocation attempts that fell back cleanly to 4 KiB | `0` when 2 MiB pool is sized above demand |
| `pool_2m_refill_folios` | Order-9 folios allocated, flushed, and unmapped (`__pmd(0)`) in 64 MiB batches | Rises on warmup / refill |
| `pool_2m_scrub_folios` | Diverted 2 MiB folios scrubbed via WC `MOVDIR64B` + `CLFLUSHOPT` | Rises on guest free / teardown |
| `pool_2m_shrink_restored` | Clean 2 MiB folios restored (`PAGE_KERNEL_LARGE`) to buddy by shrinker/trim | `0` unless trimmed / under pressure |
| `pool_2m_demote_ok` | Successful `TDH.MEM.PAGE.DEMOTE` splits from 2 MiB to 512 × 4 KiB S-EPT | Rises on partial private/shared conversions |
| `pool_2m_demote_fail` | Failed `TDH.MEM.PAGE.DEMOTE` calls (recovered via `TDH.MEM.RANGE.UNBLOCK`) | `0` |
| `pool_2m_split_np_ok` | Successful `__pmd(0)` → 512 PFN-retaining `P=0` 4 KiB PTE direct-map splits | Rises when 2 MiB folios split on punch |
| `pool_2m_split_np_fail` | Failed non-present 2 MiB direct-map splits | `0` |

Counters reset to `0` on every boot.

## Off-host selftest & verified QEMU burn-in (`v5`)

Boot `7.0.0-37-generic` inside a multi-vCPU QEMU/KVM VM with `tdx_pool_selftest=1 tdx_pool_mb=512 init_on_alloc=1 init_on_free=1`:

```
echo 60 > /sys/kernel/mm/tdx_pool/warmup_wait
echo "burnin 10000000" > /sys/kernel/mm/tdx_pool/selftest   # 4K pool: 10M cycles
echo "burnin2m 20000"  > /sys/kernel/mm/tdx_pool/selftest   # 2M folio pool: 20k cycles
echo "memcg 10000"     > /sys/kernel/mm/tdx_pool/selftest   # 4K memcg charge/uncharge (0 drift)
echo "memcg2m 512"     > /sys/kernel/mm/tdx_pool/selftest   # 2M memcg charge/uncharge (0 drift)
echo "split2m"         > /sys/kernel/mm/tdx_pool/selftest   # __pmd(0) -> 512 PFN-retaining P=0 PTEs + split_folio
echo "shrink 2048"     > /sys/kernel/mm/tdx_pool/selftest   # 4K buddy-restore shrinker
echo "shrink2m 8"      > /sys/kernel/mm/tdx_pool/selftest   # 2M buddy-restore shrinker
echo "maple 2000"      > /sys/kernel/mm/tdx_pool/selftest   # maple_tree range/gap invariants
echo "quarantine"      > /sys/kernel/mm/tdx_pool/selftest   # order-1, REMOVE-fail, 4K+2M in_seam, OOB PFN
cat /sys/kernel/mm/tdx_pool/selftest
```

Verified off-host QEMU burn-in results on `7.0.0-37-generic`:

- **Debug-hardened QEMU burn-in (`ALL PASS`):** Built with `CONFIG_DEBUG_VM=y`, `CONFIG_PROVE_LOCKING=y`, `CONFIG_DEBUG_ATOMIC_SLEEP=y`, and booted with `init_on_alloc=1 init_on_free=1`: `burnin 10000000 PASS (0)`, `burnin2m 20000 PASS (0)`, `memcg 10000 PASS (0)`, `memcg2m 512 PASS (0)`, `split2m PASS (0)`, `shrink 2048/2048 PASS`, `shrink2m 8/8 PASS`, `maple 2000 PASS (0)` (leading, middle, and trailing gap checks), `quarantine PASS (0)` — **`0` kernel splats, `0` `#PF`, `0` unexpected leaks**.
- **Production `.deb` QEMU burn-in (`ALL PASS`):** Built via `build.sh` with all 55/55 `System.map` symbols verified, passing the identical full suite (`pool_hit 10010002`, `pool_2m_hit 20514`, `pool_2m_split_np_ok 1`, `pool_2m_split_np_fail 0`, `pool_2m_demote_fail 0`, `pool_fallback_v3 0`, `0` kernel splats, `0` `#PF`).

## Go back

Reboot into Ubuntu's stock kernel (`7.0.0-44-generic`) or `v4` (`7.0.0-38-generic`), then:

```
sudo apt-get remove --purge linux-image-unsigned-7.0.0-37-generic linux-modules-7.0.0-37-generic
```

## Evolution (`v1` → `v5`)

1. **No freeing while unmapped (`v2`):** Failed reclaims or unshields pin and leak the page (`tdx_leak_private_page`) rather than returning an unmapped page to the buddy allocator.
2. **Safe reuse across PCIDs & fast-path 4 KiB checks (`v2`):** Direct-map restore sets `_PAGE_GLOBAL` in a single CPA update (`set_direct_map_default_global_noflush()`), already-4 KiB pages skip the CPA lock, and NP→P restores skip TLB shootdowns.
3. **Secure EPT and TD control pages hidden + `MOVDIR64B` wipe on reclaim (`v3`):** Closes the remaining S-EPT and TD control-page direct-map window and runs `MOVDIR64B` on every CPU with `X86_FEATURE_MOVDIR64B`.
4. **Pre-shielded 4 KiB direct-map page pool + WC async scrub (`v4`):** Eliminates per-4 KiB cross-CPU TLB shootdowns on guest private RAM faults and teardowns via batched 64 MiB pre-unmapping, per-CPU 512-page magazines, lockless `__free_pages_prepare()` divert, and async WC `use_temporary_mm()` `MOVDIR64B` + `CLFLUSHOPT` workers.
5. **Modular custom Linux `7.0` TDX host kernel (`v5`, DRAFT):** Splits the kernel into six auditable patches (`0001..0006`) adding pool refill/trim hysteresis, zero-IPI pre-shielded S-EPT & TD control pages, range-native `maple_tree` GPA memory attributes, `2 MiB` TDX S-EPT + bimodal `2M`/`4K` pre-shielded pool with fault/conversion `DEMOTE` & partial-punch locked `split_folio`, and 64-page batched `KVM_TDX_INIT_MEM_REGION`.

## What it does not cover

- **Writes outside the host kernel direct map:** DMA devices, SMM firmware, or the TDX module itself.
- **The SMI loop:** If a line is damaged outside the direct map, a host without `SEAM_NR` still enters an SMI storm on a guest read. Keep [`guard/`](../guard/) enabled.

## License

The kernel patches are changes to the Linux kernel and carry the kernel's license, GPL-2.0-only. `build.sh` is MIT, like the rest of this repository.
