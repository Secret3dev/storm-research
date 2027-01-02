<p align="center">
  <img src="assets/storm-research.png" alt="storm research" width="440">
</p>

# storm research

We deployed a 112-core 6th-Gen TDX E-core server to run confidential VMs. 112 cores, Intel TDX, the works.

Turns out one VM reading one bad 64-byte line of memory makes the whole box eat 2,000 SMIs a second, on every core, until something stops it. And killing that VM to make it stop resets the server. We know because it did that to us four times.

We went looking for the fix. Nothing from the silicon vendor, nothing in the kernel, and the internet has apparently never heard of this. So we wrote our own: a guard that freezes the VM before it drags the host down with it, and a host kernel patch set that stops the host kernel from mapping TDX private memory in its direct map — now evolving into a **modular custom Linux `7.0` TDX host kernel**.

> **Update (`v5` — DRAFT, Awaiting Live Hardware Proof):** `storm-research` now ships a **6-patch modular custom Linux `7.0` TDX host kernel** (`v5`, Ubuntu `linux` `7.0.0-44.44` built side-by-side as `7.0.0-37-generic`) adding refill/trim hysteresis, zero-IPI pre-shielded Secure EPT & TD control pages, range-native `maple_tree` GPA memory attributes, `2 MiB` TDX S-EPT + bimodal `2 MiB / 4 KiB` pre-shielded direct-map pool, and 64-page batched `KVM_TDX_INIT_MEM_REGION`. **`v5` has passed full off-host Debug-Hardened and Production `.deb` QEMU burn-in suites (`ALL PASS`, zero kernel splats, zero `#PF`, zero unexpected leaks) and is awaiting live 6th-Gen TDX hardware 0-SMI verification before promotion to confirmed production status.** Meanwhile, `v1`–`v4` remain confirmed working on live 6th-Gen TDX hardware (`v4` cut 24 GiB ephemeral TD cold-boot time by **40%**, `10.94 s` → `6.53 s` same workload / **`5.89 s` median, `5.32 s` best** lean profile, with **`0` SMIs** and **`0` pool fallbacks**).

## What is here

| | What it does | State |
|---|---|---|
| [`guard/`](guard/) | A small service. It notices the storm, finds the guest that drives it and pauses that one guest. The host and the other guests keep running | **Confirmed working.** It has ended every storm it has met, each by pausing one guest |
| [`kernel/`](kernel/) | A modular 6-patch custom Linux `7.0` TDX host kernel (`v5`, Ubuntu 26.04 `7.0.0-44.44` → `7.0.0-37-generic`) and build script. Keeps guest private RAM (`2 MiB` & `4 KiB`), Secure EPT, and TD control pages (`TDR`, `TDCS`, `TDVPR`, `TDCX`) unmapped (`P=0`) in the host direct map while TDX-owned, backed by a bimodal `2 MiB / 4 KiB` pre-shielded pool, `maple_tree` GPA attributes, and async WC `MOVDIR64B` scrubbing | **`v1`–`v4` confirmed working** on live 112-core 6th-Gen TDX hardware (`0` runtime SMI storms; `5.89 s` median / `5.32 s` best 24 GiB TD boot on `v4`). **`v5` DRAFT — off-host Debug & Production QEMU verified** (`ALL PASS`); **awaiting live 6th-Gen hardware 0-SMI proof**. See [Results](#results) |

The guard contains any storm that still occurs. The custom kernel removes the direct-map path that was corrupting guest memory and eliminates the hot-path TDX virtualization bottlenecks that come with strict direct-map shielding. They are meant to run together.

## The fault

Intel TDX runs a virtual machine whose memory the host cannot read. Such a guest is called a TD here.

1. **A line of TD memory gets damaged.** Something on the host writes (or writes back a dirty cache line) into a TD's private memory using the host key instead of the TD's private key. That clears the TD-owner bit and marks the 64-byte line poisoned. The damage consistently lands at offset `0x000` (the first 64-byte line of a 4 KiB page) during busy disk, network, or guest-lifecycle activity. → the [custom TDX host kernel](kernel/)
2. **The guest reads the line and the host stalls.** The read should end in a machine check that stops one guest. On this CPU and firmware it becomes a system-management interrupt (SMI) instead, the guest is sent straight back to retry the read, and the loop runs about 2,000 times a second. Every round stops every CPU. → the [guard](guard/)
3. **The guest cannot be cleaned up.** Stopping or killing a guest that has entered the storm loop — or tearing down guests rapidly after suspected line poisoning — has reset the whole machine. A guest caught in an SMI storm stays paused until the host is power-cycled.

**What the CPU is missing.** Intel's condition for turning machine checks into SMIs on a TDX host is a CPU capability called `SEAM_NR`, bit 12 of `IA32_MCG_CAP`. Our 6th-Gen TDX E-core CPU does not report it: `rdmsr -p 0 0x179` prints `f000c20`, and bit 12 (`0x1000`) is clear. The firmware turns the SMI mode on anyway. So a machine check inside a guest arrives as a plain SMI with no failure flag, the TDX module reports success, and the kernel sends the guest back in to read the same line again.

The whole chain in step 2 is written out in the [guard's README](guard/README.md#the-problem).

## Modular custom TDX host kernel (`v5` — `kernel/patches/0001..0006`)

`storm-research` has grown from a single SMI-storm containment patch into a **modular custom Linux `7.0` TDX host kernel**. Every change is isolated into an independently reviewable patch under [`kernel/patches/`](kernel/patches/) (and combined byte-for-byte in [`kernel/tdx-direct-map.patch`](kernel/tdx-direct-map.patch)):

1. **`0001` — `v4` direct-map shield + pre-shielded 4 KiB pool + WC async scrub:** Keeps all TDX-owned memory unmapped (`P=0`) in the host direct map, serves 4 KiB pages from a background-filled `P=0` pool (64 MiB batches, one `flush_tlb_all()` per 16,384 pages, per-CPU 512-page magazines), diverts teardown frees locklessly in `__free_pages_prepare()` before `kernel_poison_pages()` / `init_on_free` / `arch_free_page()`, scrubs asynchronously in per-worker non-global WC `use_temporary_mm()` `MOVDIR64B` + `CLFLUSHOPT` workers, and pins/quarantines any failed reclaim (`tdx_leak_private_page()`).
2. **`0002` — pool refill & trim hysteresis:** Tracks `effective = free + scrub_pending` against `low = target - max(target/10, 262144)` (floored at `target/2`) and `high = target + max(target/20, 131072)` with a 2 s (`2 * HZ`) idle debounce (`tdx_pool_last_alloc_jiffies`) synced identically between loop and wait predicate, plus mandatory warmup/selftest/pressure/shrink bypasses so background refill never thrashes during burst TD launches.
3. **`0003` — zero-IPI pre-shielded S-EPT & TD control pages:** Allocates Secure EPT tables and TD control pages (`TDR`, `TDCS`, `TDVPR`, `TDCX`) directly from the pre-shielded 4 KiB pool — driving steady-state hot-path `hide_ok` to `0` while preserving post-`tdh_phymem_page_wbinvd_tdr()` `clear_in_seam` ordering and `GFP_KERNEL_ACCOUNT` / `v3` fallback.
4. **`0004` — range-native `maple_tree` GPA memory attributes:** Replaces the per-GFN `kvm->mem_attr_array` `xarray` with a range-native `struct maple_tree` (`MT_FLAGS_USE_RCU | MT_FLAGS_LOCK_EXTERN` bound to `kvm->slots_lock`, locked `__mt_destroy()`, `mas_walk()` range queries handling empty trees and leading/middle/trailing gaps).
5. **`0005` — `2 MiB` TDX S-EPT + bimodal `2 MiB / 4 KiB` pre-shielded pool:**
   - **`__pmd(0)` `_PAGE_PSE` safety:** `set_direct_map_2m_invalid_noflush()` captures `can_sleep = preemptible()` before taking `cpa_lock` (returning `-EAGAIN` if a covering 1 GiB PUD split is needed in a non-sleepable context) and clears the 2 MiB PMD leaf to `__pmd(0)` (clearing `_PAGE_PRESENT | _PAGE_PSE | _PAGE_PROTNONE`) in 64 MiB batches (`32 × 2 MiB`). `set_direct_map_2m_default_global_noflush()` restores `pfn_pmd(pfn, PAGE_KERNEL_LARGE)` from the saved folio PFN on shrink/trim. Splitting an unmapped 2 MiB leaf (`set_direct_map_2m_split_np()`) calls `might_sleep()`, allocates a 4 KiB PTE table via `pte_alloc_one_kernel(&init_mm)` before `cpa_lock`, and populates 512 PFN-retaining `P=0` PTEs (`pfn_pte(pfn + i, np_prot)`) so no sub-page is ever momentarily exposed as `P=1`.
   - **`512 × TDH.PHYMEM.PAGE.WBINVD` loop:** On `PG_LEVEL_2M` private page reclaim, KVM executes `TDH.PHYMEM.PAGE.WBINVD` on all 512 sub-pages before clearing `in_seam` and quarantines the full folio (`tdx_leak_private_pages()`) on any error.
   - **Fault/conversion `DEMOTE` vs. `guest_memfd` partial-punch `split_folio`:** Enforces `[0, 10 MiB)` and TDVF 4 KiB boundaries and fail-closed 2 MiB `TDH.MEM.PAGE.AUG`. Fault/conversion splits run `TDH.MEM.RANGE.BLOCK(1)` → `TDH.MEM.TRACK` → `TDH.MEM.PAGE.DEMOTE` (leaf 15) under the MMU write lock (recovering via `TDH.MEM.RANGE.UNBLOCK` leaf 39 on error), leaving the backing order-9 folio `__pmd(0)` until punched; partial `guest_memfd` hole punches (and `split2m` selftest) run locked `tdx_split_2m_folio()` (`set_direct_map_2m_split_np()` + `split_folio()`) with full error propagation.
   - **Housekeeping affinity & observability:** Adds separate 2 MiB hysteresis tracking (`tdx_pool_2m_last_alloc_jiffies`), `tdx_scrub_cpus=` / `/sys/kernel/mm/tdx_pool/scrub_cpus`, exports **31 live counters** in `/proc/tdx_direct_map`, and extends the boot-gated `tdx_pool_selftest=1` verification harness (`burnin`, `burnin2m`, `memcg`, `memcg2m`, `split2m`, `shrink`, `shrink2m`, `maple`, `quarantine`).
6. **`0006` — batched `KVM_TDX_INIT_MEM_REGION`:** Populates initial TD memory in 64-page batches instead of 1 page per iteration.

Full technical breakdown, boot parameters, sysfs interface, 31-counter table, and exact file list are in [`kernel/README.md`](kernel/README.md).

## Is a host affected?

Everything here was found and tested on this class of platform:

| | |
|---|---|
| CPU | 6th-Gen TDX E-core server, single socket, 112 cores |
| Host OS | Ubuntu 26.04 LTS, kernel `7.0.0-44.44` (patched `v4`: `7.0.0-38-generic`; `v5` DRAFT: `7.0.0-37-generic`) |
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

### The modular custom kernel (`v5` — DRAFT)

For Ubuntu 26.04 on amd64. Build the two packages from Ubuntu's `7.0.0-44.44` kernel source (set `USE_PATCH_SERIES=1` to verify and apply `patches/0001..0006` sequentially):

```
cd kernel
./build.sh
```

Then install them beside Ubuntu's kernel (modules first):

```
sudo dpkg -i linux-modules-7.0.0-37-generic_7.0.0-37.44_amd64.deb
sudo dpkg -i linux-image-unsigned-7.0.0-37-generic_7.0.0-37.44_amd64.deb
```

Nothing is replaced, and the host keeps starting Ubuntu's stock `7.0.0-44-generic` kernel until `7.0.0-37-generic` is chosen at boot. How to boot it, tune the bimodal pool and `scrub_cpus`, check all 31 counters, run the off-host selftest, and remove it are in [`kernel/README.md`](kernel/README.md).

## Results

### 1. Direct-map shielding eliminated runtime SMI storms (`v1` / `v2`, 2026-11-24 – 2026-12-03)

On the six boots before direct-map shielding, the first runtime SMI storm arrived between **4 minutes and 22.5 hours** after boot. After booting the first direct-map patch (`v1`) on **2026-11-24** and upgrading to `v2` on **2026-12-02** (which added safe leak-on-failure, `_PAGE_GLOBAL` restore, and a fast-path 4 KiB check on `7.0.0-44.44`):

- **9 consecutive days** of continuous multi-TD production workload across dozens of guest starts and stops.
- **0 runtime SMI storms.**
- **0 host kernel page-fault oopses** and **0 hide/unshield failures.**

### 2. Teardown machine check on `v2` that motivated `v3` (2026-12-03)

During four rapid back-to-back TD teardowns on `v2` (2026-12-03), the host hit a single unrecoverable machine check (`CATERR`) and reset. The processor crash log recorded `MC3_STATUS=0xbd80000000070135` (`VAL=1, UC=1, EN=1, MISCV=1, ADDRV=1, S=1, AR=1`, `MSCOD=0x0007` poisoned data consumed, `MCACOD=0x0135` L1 data write) with `MC3_ADDR` carrying the tearing-down TD's private KeyID at page offset `0x000`, and zero memory-channel/DIMM errors.

`v2` intentionally left two areas uncovered:

1. Secure EPT (`TDH.MEM.SEPT.ADD`) and TD control pages (`TDR`, `TDCS`, `TDVPR`, `TDCX`) remained writable on the host direct map.
2. Linux 7.0 skips `tdx_quirk_reset_paddr()` (`MOVDIR64B` wipe on reclaim) on 6th-Gen E-core TDX platforms because `X86_BUG_TDX_PW_MCE` is gated to 4th/5th-Gen TDX platforms.

`v3` hides Secure EPT and TD control pages from the host direct map (closing the exposed direct-map window during guest lifetime and teardown) and enables `MOVDIR64B` wipe on reclaim as defense in depth.

### 3. Live `v3` verification (`7.0.0-39-generic`, 2026-12-03)

Booted cleanly on the 112-core 6th-Gen TDX host with 8 concurrent TDX guests running live workload, followed by **8 consecutive live TD teardowns and recreations** with zero CATERR resets, zero SMI storms, and zero counter failures:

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
- **5×** `drop_caches` passes, **5×** CPU hotplug offline/online magazine drains, shrinker buddy-restore trim (`pool_shrink_restored`), and quarantine fault injection — **`0` `#PF`, `0` kernel splats, `0` unexpected leaks**.

### 5. Live `v4` hardware verification & benchmarks (`7.0.0-38-generic`, 2027-01-01)

Booted live on the 112-core 6th-Gen TDX host with a 96 GiB pre-shielded pool (`tdx_pool_mb=98304`) and benchmarked across sequential full-recycle runs (`n=3` each) of a full **24 GiB / 4 vCPU** ephemeral confidential build TD (QEMU + OVMF, dm-verity rootfs, in-RAM `zram0` scratch, DCAP quote + RA-TLS readiness), compared against `v3` (`7.0.0-39-generic`) on the same host:

| Configuration (24 GiB / 4 vCPU TD, `n=3` medians) | `QEMU → kernel` | `Kernel → init` | `Init + Quote` | `QEMU → ready` | Teardown | Full replace | KVM mapped | `pool_fallback_v3` / SMIs |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| `v3` (`7.0.0-39-generic`, per-4 KiB shootdowns) — standard guest | 4.49 s | 2.60 s | 3.90 s | **10.94 s** | 3.05 s | 17.47 s | 380.0 MiB | n/a / 0 |
| `v4` (`7.0.0-38-generic`, 96 GiB pool) — same guest profile | 3.63 s | 1.39 s | 1.52 s | **6.53 s** | 2.82 s | **12.90 s** | 336.0 MiB | **0 / 0** |
| `v4` (`7.0.0-38-generic`, 96 GiB pool) — lean guest profile | 3.87 s | 1.16 s | 0.85 s | **5.89 s** *(5.32 s best)* | 2.59 s | **11.85 s** | 231.9 MiB | **0 / 0** |

*Per-column values are independent medians across the `n=3` runs, so stage medians may differ from the total median by a few hundredths of a second.*

Observed `/proc/tdx_direct_map` deltas and SMI counts across the two `v4` live benchmark series:

- **Standard guest series (`n=3`):** `295,478` `pool_hit`, `294,454` `pool_scrub_pages`, `pool_fallback_v3 = 0`, `hide_fail = 0`, `unshield_fail = 0`, `in_seam_quarantined = 0`, `0` SMIs (idle RSS `85.6 MiB`).
- **Lean guest series (`n=3`):** `212,534` `pool_hit`, `213,046` `pool_scrub_pages`, `pool_fallback_v3 = 0`, `hide_fail = 0`, `unshield_fail = 0`, `in_seam_quarantined = 0`, `0` SMIs (idle RSS `91.2 MiB`, best `QEMU → ready` `5.32 s`, best full replace `11.35 s`).

### 6. Off-host `v5` Debug & Production QEMU burn-in (`7.0.0-37-generic`, verified)

Before staging `v5` onto bare-metal TDX hardware, `7.0.0-37-generic` passed both Debug-Hardened and Production `.deb` off-host QEMU/KVM burn-in suites with `tdx_pool_selftest=1` and `init_on_alloc=1 init_on_free=1`:

| Off-Host Burn-In Suite (`7.0.0-37-generic`) | Build / Assertions | Result | Key Verified Counters |
|---|---|---|---|
| **Debug-Hardened QEMU Burn-In** | `CONFIG_DEBUG_VM=y`, `CONFIG_PROVE_LOCKING=y`, `CONFIG_DEBUG_ATOMIC_SLEEP=y`, `init_on_alloc=1 init_on_free=1` | **`ALL PASS`** (`0` splats, `0` `#PF`, `0` unexpected leaks) | `burnin 10000000 PASS (0)`, `burnin2m 20000 PASS (0)`, `memcg 10000 PASS (0)`, `memcg2m 512 PASS (0)`, `split2m PASS (0)`, `shrink 2048/2048 PASS`, `shrink2m 8/8 PASS`, `maple 2000 PASS (0)` (leading/middle/trailing gaps), `quarantine PASS (0)` |
| **Production `.deb` Build & QEMU Burn-In** | Production `7.0.0-37-generic` `.deb`s (`55/55` `System.map` symbols, `CONFIG_DEBUG_PAGEALLOC=n`, `CONFIG_TRANSPARENT_HUGEPAGE=y`) | **`ALL PASS`** (`0` splats, `0` `#PF`, `0` unexpected leaks) | `pool_hit 10010002`, `pool_2m_hit 20514`, `pool_fallback_v3 0`, `pool_2m_fallback_4k 0`, `pool_2m_split_np_ok 1`, `pool_2m_split_np_fail 0`, `pool_2m_demote_fail 0`, `pool_shrink_restored 2048`, `pool_2m_shrink_restored 8` |

### 7. Live `v5` 6th-Gen TDX hardware verification & benchmarks (`DRAFT — Awaiting Live Hardware Proof`)

> **Placeholder — do not promote `v5` to confirmed production status until filled with real bare-metal 6th-Gen TDX silicon measurements.**

Required live hardware verification gates before finalizing `v5`:

| Live 6th-Gen TDX Hardware Gate | Required Target | Observed (`v5`) |
|---|---|---|
| Back-to-back 24 GiB ephemeral TD recycles (`n >= 5` + soak) | `SMI_DELTA == 0` | *TBD — pending live hardware run* |
| Direct-map & bimodal pool failure counters | `hide_fail=0`, `unshield_fail=0`, `leak_pinned=0`, `in_seam_quarantined=0`, `pool_2m_demote_fail=0`, `pool_2m_split_np_fail=0`, `pool_fallback_v3=0` | *TBD — pending live hardware run* |
| Steady-state S-EPT / control-page `hide_ok` | `hide_ok == 0` after warmup | *TBD — pending live hardware run* |
| 24 GiB TD cold boot, dirty teardown, and live compile deltas (`v4` vs `v5`) | Measured medians on same 112-core 6th-Gen TDX host | *TBD — pending live hardware run* |

## What is still open

- **Live 6th-Gen TDX hardware proof for `v5`.** Off-host Debug and Production QEMU burn-in suites passed with zero splats and zero `#PF`; live bare-metal 0-SMI verification and `2 MiB` S-EPT boot/teardown/compile benchmarks are pending before `v5` is promoted to confirmed production status.
- **Exact source of the direct-map write.** Removing direct-map mappings stopped the runtime SMI storms without producing a host kernel oops. What originally issued the host-key write or dirty cache-line write-back through the direct map remains unknown.
- **The firmware SMI loop itself.** If a line is ever damaged outside the direct map (for example by DMA or firmware), a CPU without `SEAM_NR` still turns a guest poison read into an SMI storm. Keep the [guard](guard/) running alongside the custom kernel.

## License

MIT, see [LICENSE](LICENSE). The kernel patches are changes to Linux and carry the kernel's license, GPL-2.0-only.
