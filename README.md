<p align="center">
  <img src="assets/storm-research.png" alt="storm research" width="440">
</p>

# storm research

We bought a Xeon 6746E to run confidential VMs. 112 cores, TDX, the works.

Turns out one VM reading one bad 64-byte line of memory makes the whole box eat 2,000 SMIs a second, on every core, until something stops it. And killing that VM to make it stop resets the server. We know because it did that to us four times.

We went looking for the fix. Nothing from Intel, nothing in the kernel, and the internet has apparently never heard of this. So we wrote our own: a guard that freezes the VM before it drags the host down with it, and a kernel patch that stops the host kernel from mapping TDX private memory in its direct map.

**Update (2027-01-01): `v4` pre-shielded direct-map page pool + WC async scrub verified off-host and on live Xeon 6746E hardware.** Direct-map shielding eliminated runtime SMI storms across 9 consecutive days on `v1`/`v2` (vs. a storm every 4 minutes to 22.5 hours on stock kernels) and passed 8/8 concurrent TDs and 8/8 consecutive live teardowns on `v3`. **`v4`** (Ubuntu `linux` `7.0.0-44.44` built as `7.0.0-38-generic`) keeps every `v3` protection (guest RAM, Secure EPT, TD control pages, safe leak-on-failure, `MOVDIR64B` reset) and eliminates per-4 KiB hot-path cross-CPU TLB shootdowns by serving guest private RAM from a pre-shielded `P=0` direct-map page pool with async write-combining (`WC`) `MOVDIR64B` + `CLFLUSHOPT` scrubbing — cutting 24 GiB ephemeral TD cold-boot time by **40%** on the same workload (`10.94 s` → `6.53 s`, and **`5.89 s` median / `5.32 s` best** with a leaner guest footprint) with **`0` SMIs** and **`0` pool fallbacks**.

## What is here

| | What it does | State |
|---|---|---|
| [`guard/`](guard/) | A small service. It notices the storm, finds the guest that drives it and pauses that one guest. The host and the other guests keep running | Confirmed working. It has ended every storm it has met, each by pausing one guest |
| [`kernel/`](kernel/) | A host kernel patch (`v4`) and build script for Ubuntu 26.04 (`7.0.0-44.44` → `7.0.0-38-generic`). Keeps guest private RAM, Secure EPT, and TD control pages (`TDR`, `TDCS`, `TDVPR`, `TDCX`) unmapped in the host direct map while TDX-owned, serving guest RAM from a pre-shielded `P=0` page pool with batched 64 MiB refill and async WC `MOVDIR64B` scrubbing | **Confirmed working** against runtime SMI storms (`v1`/`v2`/`v3`), verified through **10,000,000-cycle** off-host burn-in (`0` `#PF`, `0` splats, `0` leaks, `0` `memcg` drift) and live 112-core Xeon 6746E benchmarks (`5.89 s` median / `5.32 s` best 24 GiB TD boot, `0` SMIs, `0` fallbacks). See [Results](#results-confirmed-working) |

The guard contains any storm that still occurs. The kernel patch removes the direct-map path that was corrupting guest memory. They are meant to run together.

## The fault

Intel TDX runs a virtual machine whose memory the host cannot read. Such a guest is called a TD here.

1. **A line of TD memory gets damaged.** Something on the host writes (or writes back a dirty cache line) into a TD's private memory using the host key instead of the TD's private key. That clears the TD-owner bit and marks the 64-byte line poisoned. The damage consistently lands at offset `0x000` (the first 64-byte line of a 4 KiB page) during busy disk, network, or guest-lifecycle activity. → the [kernel patch](kernel/)
2. **The guest reads the line and the host stalls.** The read should end in a machine check that stops one guest. On this CPU and firmware it becomes a system-management interrupt (SMI) instead, the guest is sent straight back to retry the read, and the loop runs about 2,000 times a second. Every round stops every CPU. → the [guard](guard/)
3. **The guest cannot be cleaned up.** Stopping or killing a guest that has entered the storm loop — or tearing down guests rapidly after suspected line poisoning — has reset the whole machine. A guest caught in an SMI storm stays paused until the host is power-cycled.

**What the CPU is missing.** Intel's condition for turning machine checks into SMIs on a TDX host is a CPU capability called `SEAM_NR`, bit 12 of `IA32_MCG_CAP`. The Xeon 6746E does not report it: `rdmsr -p 0 0x179` prints `f000c20`, and bit 12 (`0x1000`) is clear. The firmware turns the SMI mode on anyway. So a machine check inside a guest arrives as a plain SMI with no failure flag, the TDX module reports success, and the kernel sends the guest back in to read the same line again.

The whole chain in step 2 is written out in the [guard's README](guard/README.md#the-problem).

## Exactly what the `v4` kernel patch does

While a TDX guest or the TDX module owns a page, the host kernel has **no present mapping** for it in the direct map — and in `v4`, guest private RAM faults no longer pay a cross-CPU TLB shootdown per 4 KiB page:

1. **Pre-shielded 4 KiB page pool (`tdx-pool-refill` + per-CPU magazines):** A background kthread allocates zeroed order-0 pages in 64 MiB batches (16,384 pages), splits each to 4 KiB, flushes cache lines, clears the direct-map PTE (`P=0`), issues a **single** `flush_tlb_all()` per 64 MiB batch, runs post-unmap write-combining (`WC`) `CLFLUSHOPT`, and populates per-CPU 512-page magazines (`tdx_pool_mags`, per-CPU spinlock). `guest_memfd` allocates directly from the pool with `folio_mark_uptodate()`, rejects `MMAP`/`INIT_SHARED` on TDX VMs, and guards non-private KVM MMU / `kvm_vcpu_map()` paths with `KVM_BUG_ON(tdx_pfn_is_shielded(...))`.
2. **Zero-IPI guest RAM fault & lockless teardown divert + WC `MOVDIR64B` scrub:** `TDH.MEM.PAGE.ADD` and `TDH.MEM.PAGE.AUG` mark already-shielded pool pages `in_seam` with zero TLB shootdowns (falling back seamlessly to `v3` immediate-hide if the pool is ever empty). After `TDH.MEM.PAGE.REMOVE` + `TDH.PHYMEM.PAGE.WBINVD`, `in_seam` is cleared and the page stays `P=0`; `__free_pages_prepare()` diverts it locklessly before `kernel_poison_pages()` / `init_on_free` / `arch_free_page()` to 2–4 `tdx-pool-scrub` workers, which map 64-page batches into per-worker non-global WC temporary `mm`s (`use_temporary_mm()`), run `MOVDIR64B` + `MFENCE` + `CLFLUSHOPT` + `flush_tlb_one_user()`, and republish clean `P=0` pages with zero cross-CPU IPIs.
3. **Full `v3` shielding preserved for Secure EPT and TD control pages:** Secure EPT (`TDH.MEM.SEPT.ADD`) and TD control pages (`TDR`, `TDCS`, `TDVPR`, `TDCX`) remain pre-split to 4 KiB on sleepable paths, hidden immediately after their SEAMCALLs, restored with `_PAGE_PRESENT | _PAGE_RW | _PAGE_GLOBAL` (`set_direct_map_default_global_noflush()`) on reclaim, and reset with `MOVDIR64B` on every CPU with `X86_FEATURE_MOVDIR64B`.
4. **Safe quarantine, dynamic sizing, shrinker, and CPU hotplug:** Failed reclaims/unshields (including refcount-0 paths and `TDR` teardown) pin and reserve the page (`tdx_leak_private_page()`); `in_seam=1` frees and `order > 0` compound pages containing shielded sub-PFNs are quarantined safely. Pool size is tunable via `tdx_pool_mb=` (default `98304` MiB) and `/sys/kernel/mm/tdx_pool/target_mb`, capped by a host headroom floor, reclaimed cleanly to buddy by a kernel shrinker under memory pressure, and drained on CPU offline.
5. **Exposes 21 live counters** in `/proc/tdx_direct_map` (all 14 `v3` counters plus `pool_free_pages`, `pool_hit`, `pool_fallback_v3`, `pool_refill_pages`, `pool_scrub_pages`, `pool_shrink_restored`, and `in_seam_quarantined`), plus `/sys/kernel/mm/tdx_pool/` controls and a boot-gated `tdx_pool_selftest=1` verification harness.

Full technical breakdown, boot parameters, sysfs interface, and exact file list are in [`kernel/README.md`](kernel/README.md).

## Is a host affected?

Everything here was found and tested on this platform:

| | |
|---|---|
| CPU | Intel Xeon 6746E (Sierra Forest), one socket, 112 cores |
| Host OS | Ubuntu 26.04 LTS, kernel `7.0.0-44.44` (patched `v4`: `7.0.0-38-generic`) |
| TDX module | 1.5.36 |
| Guests | QEMU 10.2 |

The signs on a running host, and the three conditions for the storm, are in the [guard's README](guard/README.md#is-a-host-exposed). The short test is the SMI counter, read twice one second apart:

```
rdmsr -p 0 -d 0x34; sleep 1; rdmsr -p 0 -d 0x34
```

A difference under 20 is calm. A storm is in the thousands.

## Quick start

### The guard

```
cd guard
install -m 0755 smi-storm-guard.py /usr/local/sbin/smi-storm-guard
install -m 0644 smi-storm-guard.service /etc/systemd/system/smi-storm-guard.service
modprobe msr
smi-storm-guard --list
```

`--list` shows the guests it would watch and changes nothing. The rest, including a watch-only mode and a rehearsal, is in [`guard/README.md`](guard/README.md).

### The patched kernel (`v4`)

For Ubuntu 26.04 on amd64. Build the two packages from Ubuntu's `7.0.0-44.44` kernel source:

```
cd kernel
./build.sh
```

Then install them beside Ubuntu's kernel (modules first):

```
sudo dpkg -i linux-modules-7.0.0-38-generic_7.0.0-38.44_amd64.deb
sudo dpkg -i linux-image-unsigned-7.0.0-38-generic_7.0.0-38.44_amd64.deb
```

Nothing is replaced, and the host keeps starting Ubuntu's stock `7.0.0-44-generic` kernel until `7.0.0-38-generic` is chosen at boot. How to boot it, tune the pool, check it, run the off-host selftest, and remove it are in [`kernel/README.md`](kernel/README.md).

## Results (confirmed working)

### 1. Direct-map shielding eliminated runtime SMI storms (`v1` / `v2`, 2026-11-24 – 2026-12-03)

On the six boots before direct-map shielding, the first runtime SMI storm arrived between **4 minutes and 22.5 hours** after boot. After booting the first direct-map patch (`v1`) on **2026-11-24** and upgrading to `v2` on **2026-12-02** (which added safe leak-on-failure, `_PAGE_GLOBAL` restore, and a fast-path 4 KiB check on `7.0.0-44.44`):

- **9 consecutive days** of continuous multi-TD production workload across dozens of guest starts and stops.
- **0 runtime SMI storms.**
- **0 host kernel page-fault oopses** and **0 hide/unshield failures.**

### 2. Teardown machine check on `v2` that motivated `v3` (2026-12-03)

During four rapid back-to-back TD teardowns on `v2` (2026-12-03), the host hit a single unrecoverable machine check (`CATERR`) and reset. The processor crash log recorded `MC3_STATUS=0xbd80000000070135` (`VAL=1, UC=1, EN=1, MISCV=1, ADDRV=1, S=1, AR=1`, `MSCOD=0x0007` poisoned data consumed, `MCACOD=0x0135` L1 data write) with `MC3_ADDR` carrying the tearing-down TD's private KeyID at page offset `0x000`, and zero memory-channel/DIMM errors.

`v2` intentionally left two areas uncovered:

1. Secure EPT (`TDH.MEM.SEPT.ADD`) and TD control pages (`TDR`, `TDCS`, `TDVPR`, `TDCX`) remained writable on the host direct map.
2. Linux 7.0 skips `tdx_quirk_reset_paddr()` (`MOVDIR64B` wipe on reclaim) on Xeon 6746E (Sierra Forest) because `X86_BUG_TDX_PW_MCE` is gated to Sapphire Rapids / Emerald Rapids.

`v3` hides Secure EPT and TD control pages from the host direct map (closing the exposed direct-map window during guest lifetime and teardown) and enables `MOVDIR64B` wipe on reclaim as defense in depth.

### 3. Live `v3` verification (`7.0.0-39-generic`, 2026-12-03)

Booted cleanly on the Xeon 6746E host with 8 concurrent TDX guests running live workload, followed by **8 consecutive live TD teardowns and recreations** with zero CATERR resets, zero SMI storms, and zero counter failures:

| Counter / Check | Observed (`v3`) | Notes |
|---|---|---|
| Running kernel | `7.0.0-39-generic` | Patched from Ubuntu `7.0.0-44.44` |
| Concurrent TDX guests booted | 8 / 8 healthy | |
| Total pages hidden (`hide_ok` / `hide_fail`) | 12,267,574 / 0 | Includes guest RAM + S-EPT + TD control |
| — Secure EPT subset (`sept_hide_ok` / `sept_hide_fail`) | 23,985 / 0 | Subset of `hide_ok` |
| — TD control subset (`ctrl_hide_ok` / `ctrl_hide_fail`) | 503 / 0 | Subset of `hide_ok` |
| — Full TLB flush fallbacks (`hide_full_flush`) | 287 | Non-global PTE fallback |
| Total pages restored (`unshield_ok` / `unshield_fail`) | 6,783,374 / 0 | Includes guest RAM + S-EPT + TD control |
| — S-EPT & control reclaim (`reclaim_unshield_ok` / `fail`) | 11,072 / 0 | Subset of `unshield_ok` while `hide_fail == 0` |
| `MOVDIR64B` resets (`reset_movdir64b_ok`) | 6,783,374 | Full-line writes on reclaim |
| Leaked pages (`leak_pinned` / `leak_pin_fail`) | 0 / 0 | |
| Runtime SMI storms / host errors | 0 / 0 | |

### 4. Off-host `v4` burn-in & fault-injection proof (`7.0.0-38-generic`)

Before deploying `v4` to bare-metal TDX hardware, `7.0.0-38-generic` was exercised off-host inside a multi-vCPU QEMU/KVM VM with `tdx_pool_selftest=1`, `init_on_alloc=1 init_on_free=1`, and kernel debug assertions (`CONFIG_DEBUG_VM`, lockdep, and atomic-sleep checks):

- **10,000,000** concurrent 4-thread pool alloc / `filemap_add_folio` / scrub / `__free_pages_prepare` divert cycles (`0` `#PF`, `0` kernel splats, `0` leaks).
- **10,000**-cycle `memcg` charge/uncharge stress inside a fresh cgroupv2 verifying `0` byte drift (`memory.current` returns to `0`).
- **5×** `drop_caches` passes, **5×** CPU hotplug offline/online magazine drains, shrinker buddy-restore trim (`pool_shrink_restored`), and quarantine fault injection (order-1 compound page with shielded sub-PFN, refcount-0 `tdx_leak_private_page()`, `in_seam=1` free quarantine, and out-of-range PFN guard) — **`0` `#PF`, `0` kernel splats, `0` unexpected leaks**.

### 5. Live `v4` hardware verification & benchmarks (`7.0.0-38-generic`, 2027-01-01)

Booted live on the 112-core Xeon 6746E (Sierra Forest) TDX host with a 96 GiB pre-shielded pool (`tdx_pool_mb=98304`) and benchmarked across sequential full-recycle runs (`n=3` each) of a full **24 GiB / 4 vCPU** ephemeral confidential build TD (QEMU + OVMF, dm-verity rootfs, in-RAM `zram0` scratch, DCAP quote + RA-TLS readiness), compared against `v3` (`7.0.0-39-generic`) on the same host:

| Configuration (24 GiB / 4 vCPU TD, `n=3` medians) | `QEMU → kernel` | `Kernel → init` | `Init + Quote` | `QEMU → ready` | Teardown | Full replace | KVM mapped | `pool_fallback_v3` / SMIs |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| `v3` (`7.0.0-39-generic`, per-4 KiB shootdowns) — standard guest | 4.49 s | 2.60 s | 3.90 s | **10.94 s** | 3.05 s | 17.47 s | 380.0 MiB | n/a / 0 |
| `v4` (`7.0.0-38-generic`, 96 GiB pool) — same guest profile | 3.63 s | 1.39 s | 1.52 s | **6.53 s** | 2.82 s | **12.90 s** | 336.0 MiB | **0 / 0** |
| `v4` (`7.0.0-38-generic`, 96 GiB pool) — lean guest profile | 3.87 s | 1.16 s | 0.85 s | **5.89 s** *(5.32 s best)* | 2.59 s | **11.85 s** | 231.9 MiB | **0 / 0** |

*Per-column values are independent medians across the `n=3` runs, so stage medians may differ from the total median by a few hundredths of a second.*

Observed `/proc/tdx_direct_map` deltas and SMI counts across the two `v4` live benchmark series:

- **Standard guest series (`n=3`):** `295,478` `pool_hit`, `294,454` `pool_scrub_pages`, `pool_fallback_v3 = 0`, `hide_fail = 0`, `unshield_fail = 0`, `in_seam_quarantined = 0`, `0` SMIs (idle RSS `85.6 MiB`).
- **Lean guest series (`n=3`):** `212,534` `pool_hit`, `213,046` `pool_scrub_pages`, `pool_fallback_v3 = 0`, `hide_fail = 0`, `unshield_fail = 0`, `in_seam_quarantined = 0`, `0` SMIs (idle RSS `91.2 MiB`, best `QEMU → ready` `5.32 s`, best full replace `11.35 s`).

## What is still open

- **Exact source of the direct-map write.** Removing direct-map mappings stopped the runtime SMI storms without producing a host kernel oops. What originally issued the host-key write or dirty cache-line write-back through the direct map (for example, a path that handles `-EFAULT` cleanly without oopsing, or a silent hardware write-back of a host-mapped line) remains unknown.
- **Long-term `v4` multi-week soak.** `v4` passed 10M-cycle off-host burn-in and live multi-recycle TDX benchmarks with `0` SMIs, `0` fallbacks, and `0` failures; ongoing production soak continues.
- **The firmware SMI loop itself.** If a line is ever damaged outside the direct map (for example by DMA or firmware), a CPU without `SEAM_NR` still turns a guest poison read into an SMI storm. Keep the [guard](guard/) running alongside the patched kernel.

## License

MIT, see [LICENSE](LICENSE). The kernel patch is a change to Linux and carries the kernel's license, GPL-2.0-only.
