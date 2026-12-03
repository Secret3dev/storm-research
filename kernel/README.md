# TDX direct-map patch (`v3`)

A patch for the host kernel of a machine that runs Intel TDX guests.

While a guest or the TDX module owns a page of memory — guest private RAM, Secure EPT page tables, or TD control pages (`TDR`, `TDCS`, `TDVPR`, `TDCX`) — the host kernel has no present mapping of that page in its direct map. When a page is reclaimed, its direct-map entry is restored and the full page is converted back to host ownership with `MOVDIR64B` before reuse.

**Status:** Direct-map shielding is **confirmed working** against runtime SMI storms (9 consecutive days, 0 runtime storms on `v1`/`v2`, where stock kernels hit storms in 4 minutes to 22.5 hours). **`v3`** extends hiding to Secure EPT and TD control pages and enables `MOVDIR64B` reset on reclaim as defense in depth; it has booted and exercised all 14 counters (including teardown reclaims) with zero failures while long-run teardown soak continues. See [Results](../README.md#results-confirmed-working) on the front page.

## Target

| | |
|---|---|
| CPU | Intel Xeon 6746E (Sierra Forest), one socket, 112 cores |
| Host OS | Ubuntu 26.04 LTS, amd64 |
| Kernel source | Ubuntu `linux` `7.0.0-44.44` |
| TDX module | 1.5.36 |
| Guests | QEMU 10.2, private memory from `guest_memfd` |

Nothing in the patch is hardcoded to a specific CPU model. It changes code that every TDX host on this kernel runs, and enables `tdx_quirk_reset_paddr()` on any CPU reporting `X86_FEATURE_MOVDIR64B`. The table is the platform where it has been verified.

On a different kernel version the patch has to be carried over by hand. `build.sh` stops when it does not apply.

## Why

In TDX integrity mode, every 64-byte cache line carries a hardware TD-owner bit set when written with a TD's private KeyID. A host-key read returns zeros and does not poison memory, but a host-key **write** or dirty cache-line **write-back** clears the TD-owner bit and marks the 64-byte line poisoned. When a guest reads a poisoned line, it raises a machine check — which on hosts lacking `SEAM_NR` turns into the [SMI storm](../guard/README.md#the-problem). On this host, rapid TD teardown after suspected poisoning has also ended in an unrecoverable machine check (`CATERR`) and host reset.

By default, the Linux host kernel keeps all RAM mapped writable in its direct map — including TDX guest private pages, Secure EPT tables, and TD control pages. In addition, upstream Linux 7.0 gates `tdx_quirk_reset_paddr()` (`MOVDIR64B` full-line reset on page reclaim) on `X86_BUG_TDX_PW_MCE`, which is only set on Sapphire Rapids / Emerald Rapids and skipped on Xeon 6746E (Sierra Forest).

Removing guest private RAM, Secure EPT, and TD control pages from the host direct map while TDX owns them closes the direct-map window, and running `MOVDIR64B` on reclaim adds defense in depth before pages return to the host allocator.

## Exactly what `v3` does

1. **Pre-split to 4 KiB on sleepable paths.** Splitting a 2 MiB or 1 GiB direct-map entry into 4 KiB PTEs can allocate page tables and sleep, so it must never run under `mmu_lock` or spinlocks. `v3` splits pages beforehand in sleepable paths (with a `lookup_address()` fast path so already-4 KiB pages skip the global CPA lock):
   - Guest private RAM in `virt/kvm/guest_memfd.c` (`kvm_gmem_get_pfn`, `__kvm_gmem_populate`).
   - Secure EPT (`S-EPT`) page-table pages in `arch/x86/kvm/mmu/mmu.c` (`mmu_topup_memory_caches` splits every cached object in `mmu_external_spt_cache`).
   - TD control pages (`TDR`, `TDCS`, `TDVPR`, `TDCX`) in `arch/x86/kvm/vmx/tdx.c` immediately after `alloc_page(GFP_KERNEL_ACCOUNT)` via `tdx_split_direct_map_4k()`.
2. **Hide after successful SEAMCALL.** Once the TDX module accepts a page, the patch flushes its cache lines while it is still mapped (`CLFLUSHOPT` faults if unmapped), clears its 4 KiB direct-map entry (`P=0`), and flushes the kernel TLB on all CPUs:
   - Guest RAM: `TDH.MEM.PAGE.ADD`, `TDH.MEM.PAGE.AUG` (counted in `hide_ok` / `hide_fail`).
   - Secure EPT: `TDH.MEM.SEPT.ADD` (counted in `hide_ok` / `hide_fail` AND `sept_hide_ok` / `sept_hide_fail`).
   - TD control pages: `TDH.MNG.CREATE`, `TDH.MNG.ADDCX`, `TDH.VP.CREATE`, `TDH.VP.ADDCX` (counted in `hide_ok` / `hide_fail` AND `ctrl_hide_ok` / `ctrl_hide_fail`).
   - If the 4 KiB PTE lacks `_PAGE_GLOBAL`, it uses `flush_tlb_all()` (`hide_full_flush`) so PCID-tagged TLB entries on other processes cannot retain a stale mapping. Failed SEAMCALLs leave the page untouched.
3. **Restore with `_PAGE_GLOBAL`, or leak safely on error.**
   - Guest private pages (`tdx_sept_remove_private_spte`): after `TDH.PHYMEM.PAGE.WBINVD` succeeds, `tdx_unshield_private_page()` restores the 4 KiB leaf to `_PAGE_PRESENT | _PAGE_RW | _PAGE_GLOBAL` in a single CPA call (`set_direct_map_default_global_noflush()`) with no unnecessary TLB flush on NP→P, before `tdx_quirk_reset_page()`.
   - Secure EPT and TD control pages (`tdx_reclaim_page()` and `TDR` teardown after `TDH.PHYMEM.PAGE.WBINVD`): `tdx_reclaim_unshield_page()` restores the direct-map entry via `tdx_unshield_private_page()` (counted in both `unshield_ok`/`fail` and `reclaim_unshield_ok`/`fail`) before `tdx_quirk_reset_page()` and `__free_page()`.
   - **Never frees while unmapped:** if reclaim or unshield fails on any path, `tdx_leak_private_page()` takes an extra page reference (`leak_pinned` / `leak_pin_fail`) and aborts before `MOVDIR64B` or freeing, so the buddy allocator never hands out an unmapped page.
4. **Unconditional `MOVDIR64B` wipe on reclaim (defense in depth).** `tdx_quirk_reset_paddr()` runs 64-byte `MOVDIR64B` writes followed by `mb()` on every CPU with `X86_FEATURE_MOVDIR64B` (not only `X86_BUG_TDX_PW_MCE` models), converting reclaimed lines back to host ownership without reading the old line (`reset_movdir64b_ok`).
5. **Counters.** `/proc/tdx_direct_map` exports 14 live counters (all 7 `v2` names preserved first, followed by the 7 `v3` counters).

| File | Change |
|---|---|
| `arch/x86/virt/vmx/tdx/tdx.c` | Hide/unshield/leak/4 KiB-split helpers; hide hooks after `ADD`, `AUG`, `SEPT.ADD`, `MNG.CREATE`, `MNG.ADDCX`, `VP.CREATE`, `VP.ADDCX`; `X86_FEATURE_MOVDIR64B` reset in `tdx_quirk_reset_paddr`; 14-counter `/proc/tdx_direct_map` |
| `arch/x86/kvm/vmx/tdx.c` | 4 KiB splits after `alloc_page()` for `TDR`, `TDCS`, `TDVPR`, `TDCX`; safe unshield-or-leak in `tdx_sept_remove_private_spte`, `tdx_reclaim_page`, and `TDR` reclaim before reset and free |
| `arch/x86/kvm/mmu/mmu.c` | Sleepable 4 KiB split of `mmu_external_spt_cache` objects in `mmu_topup_memory_caches()` |
| `virt/kvm/guest_memfd.c` | Sleepable 4 KiB split (with fast-path check) in `kvm_gmem_get_pfn()` and `__kvm_gmem_populate()` |
| `arch/x86/include/asm/tdx.h` | Declarations for `tdx_split_direct_map_4k`, `tdx_unshield_private_page`, `tdx_reclaim_unshield_page`, `tdx_leak_private_page`, and `set_direct_map_default_global_noflush` |
| `arch/x86/mm/pat/set_memory.c`, `arch/x86/mm/tlb.c` | `set_direct_map_default_global_noflush()` and symbol exports for KVM module |

The complete unified diff is [`tdx-direct-map.patch`](tdx-direct-map.patch).

## What it costs

- **Guest start and stop are slightly slower.** Every page hidden costs a cross-CPU TLB shootdown (`flush_tlb_kernel_range()`). Restores (`NP → P`) do not shoot down TLBs.
- **The direct map stays split.** Memory a guest has used stays mapped in 4 KiB entries until host reboot; `DirectMap4k` in `/proc/meminfo` grows accordingly.
- **A stray kernel write to a hidden page is a kernel oops.** That is by design: with `kdump` enabled, any software writer that ever touches a hidden TD page leaves a full kernel stack trace instead of silently corrupting guest memory.

## Build the packages

On Ubuntu 26.04, amd64. It does not have to be the TDX host.

```
sudo apt-get install -y curl dpkg-dev fakeroot patch python3
./build.sh
```

The first run stops if build dependencies are missing and prints the single `apt-get build-dep` command that installs them. Re-running `./build.sh` continues from where it stopped.

What the script does:

1. Downloads Ubuntu's `linux` `7.0.0-44.44` source from Launchpad and verifies its SHA-256 against the pinned `.dsc` hash.
2. Dry-runs and applies `tdx-direct-map.patch`.
3. Sets a distinct ABI number (`39` by default → `7.0.0-39-generic`) so the packages install beside Ubuntu's stock `7.0.0-44-generic` without replacing it.
4. Disables DWARF/BTF debug info (the slow part of Ubuntu kernel builds) while keeping the rest of Ubuntu's generic amd64 config intact.
5. Compiles, packs, and verifies that the built `System.map` contains all `v3` symbols and `CONFIG_INTEL_TDX_HOST=y` / `CONFIG_KVM_INTEL_TDX=y`.

It never asks for root and installs nothing. The work directory defaults to `./build` and needs about 10 GB.

| Variable | Default | Meaning |
|---|---|---|
| `SOURCE_VERSION` | `7.0.0-44.44` | Ubuntu source version the patch targets |
| `ABI` | `39` | Package ABI number (`7.0.0-39-generic`). Staying below Ubuntu's `44` keeps Ubuntu's stock kernel first in GRUB |
| `JOBS` | every CPU | Parallel compile jobs |
| `KBUILD_BUILD_USER`, `KBUILD_BUILD_HOST` | `build`, `storm-research` | Recorded in `/proc/version` so the build machine's names stay out of the binary |

The path of the work directory is compiled into the kernel as well. A build that will be shared wants a path with nothing private in it.

The build produces two packages in the work directory:

```
linux-modules-7.0.0-39-generic_7.0.0-39.44_amd64.deb
linux-image-unsigned-7.0.0-39-generic_7.0.0-39.44_amd64.deb
```

## Install

Confirm no `7.0.0-39` kernel is installed already:

```
dpkg -l | grep 7.0.0-39
```

Install the modules package first, then the unsigned image:

```
sudo dpkg -i linux-modules-7.0.0-39-generic_7.0.0-39.44_amd64.deb
sudo dpkg -i linux-image-unsigned-7.0.0-39-generic_7.0.0-39.44_amd64.deb
ls /boot/vmlinuz-7.0.0-39-generic /boot/initrd.img-7.0.0-39-generic
```

Installing does not reboot and removes nothing. Ubuntu's stock `7.0.0-44-generic` kernel stays installed and stays GRUB entry 0.

- **Secure Boot.** The image is unsigned; Secure Boot must be disabled (or the image signed with a trusted MOK).
- **No headers package / no BTF.** DKMS out-of-tree modules and `/sys/kernel/btf/vmlinux` are not built.

## Boot it

`7.0.0-39` sorts below Ubuntu's `7.0.0-44`, so GRUB still defaults to Ubuntu's stock kernel. The patched kernel is `Ubuntu, with Linux 7.0.0-39-generic` under `Advanced options for Ubuntu`.

To select it for the next boot only:

```
sudo grub-reboot "Advanced options for Ubuntu>Ubuntu, with Linux 7.0.0-39-generic"
```

Notes:

- **One-shot fallback:** Any later reboot goes back to Ubuntu's stock kernel unless chosen or re-armed again.
- **GRUB on software RAID / LVM `/boot`:** GRUB clears a one-time choice by writing `/boot/grub/grubenv`, which it cannot write when `/boot` is on software RAID or LVM; clear it from Linux with `sudo grub-editenv /boot/grub/grubenv unset next_entry` if needed.
- **Never software-reboot a host with a paused/stormed guest.** See [Why it never kills](../guard/README.md#why-it-never-kills).

## Check that it works

```
uname -r                    # 7.0.0-39-generic
cat /proc/tdx_direct_map
grep DirectMap4k /proc/meminfo
```

| Counter | Counts | Healthy |
|---|---|---|
| `hide_ok` | Total pages removed from direct map (guest RAM + S-EPT + TD control) | Rises as guests boot / allocate memory |
| `hide_fail` | Pages that could not be hidden (e.g. still a large page; left mapped safely) | `0` |
| `hide_full_flush` | Hides that fell back to `flush_tlb_all()` (non-global PTE) | Small or `0` |
| `unshield_ok` | Total pages restored to direct map (guest RAM + S-EPT + TD control) | Rises as guests free RAM / stop |
| `unshield_fail` | Pages that could not be restored or were already mapped as a large page (non-4K skips safely; true restore failures leak via `leak_pinned`) | `0` (when `hide_fail == 0`) |
| `leak_pinned` | Pages intentionally pinned and leaked after a reclaim/unshield failure | `0` |
| `leak_pin_fail` | Pages that could not be pinned (already zero refcount) | `0` |
| `sept_hide_ok` | Subset of `hide_ok`: Secure EPT pages hidden (`TDH.MEM.SEPT.ADD`) | Rises as guests map private memory |
| `sept_hide_fail` | Subset of `hide_fail`: Secure EPT pages that could not be hidden | `0` |
| `ctrl_hide_ok` | Subset of `hide_ok`: TD control pages hidden (`TDR`, `TDCS`, `TDVPR`, `TDCX`) | Rises when guests/vCPUs start |
| `ctrl_hide_fail` | Subset of `hide_fail`: TD control pages that could not be hidden | `0` |
| `reclaim_unshield_ok` | Secure EPT and TD control pages restored on reclaim (subset of `unshield_ok` while `hide_fail == 0`) | Rises when guests stop |
| `reclaim_unshield_fail` | Secure EPT / TD control pages that failed restore (leaked safely) | `0` |
| `reset_movdir64b_ok` | `tdx_quirk_reset_paddr()` calls executed with `MOVDIR64B` (page reclaims and any PAMT init resets) | Rises on page reclaim |

Counters reset to `0` on every boot.

## Go back

Reboot into Ubuntu's stock kernel, then:

```
sudo apt-get remove --purge linux-image-unsigned-7.0.0-39-generic linux-modules-7.0.0-39-generic
```

## Fixed since `v1`

Every gap documented in `v1` is fixed in `v3`:

1. **No freeing while unmapped (fixed in `v2`):** Failed reclaims or unshields now pin and leak the page (`tdx_leak_private_page`) rather than returning an unmapped page to the buddy allocator.
2. **Safe reuse across PCIDs (fixed in `v2`):** Direct-map restore sets `_PAGE_GLOBAL` in a single CPA update (`set_direct_map_default_global_noflush()`), and hide falls back to `flush_tlb_all()` if `_PAGE_GLOBAL` is ever missing.
3. **Fast-path 4 KiB check and no redundant restore flush (fixed in `v2`):** Already-4 KiB pages skip the CPA lock, and NP→P restores skip TLB shootdowns.
4. **Secure EPT and TD control pages hidden + `MOVDIR64B` wipe on reclaim (added in `v3`):** Closes the remaining S-EPT and TD control-page direct-map window and runs `MOVDIR64B` on every CPU with `X86_FEATURE_MOVDIR64B`.

## What it does not cover

- **Writes outside the host kernel direct map:** DMA devices, SMM firmware, or the TDX module itself.
- **The SMI loop:** If a line is damaged outside the direct map, a host without `SEAM_NR` still enters an SMI storm on a guest read. Keep [`guard/`](../guard/) enabled.

## License

The patch is a change to the Linux kernel and carries the kernel's license, GPL-2.0-only. `build.sh` is MIT, like the rest of this repository.
