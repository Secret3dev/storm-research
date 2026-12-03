<p align="center">
  <img src="assets/storm-research.png" alt="storm research" width="440">
</p>

# storm research

We bought a Xeon 6746E to run confidential VMs. 112 cores, TDX, the works.

Turns out one VM reading one bad 64-byte line of memory makes the whole box eat 2,000 SMIs a second, on every core, until something stops it. And killing that VM to make it stop resets the server. We know because it did that to us four times.

We went looking for the fix. Nothing from Intel, nothing in the kernel, and the internet has apparently never heard of this. So we wrote our own: a guard that freezes the VM before it drags the host down with it, and a kernel patch that stops the host kernel from ever touching TDX private memory.

**Update (2026-12-03): Confirmed working.** The direct-map kernel patch stopped the runtime SMI storms completely — 9+ consecutive days of production TDX load with **zero storms**, where stock kernels hit a storm between 4 minutes and 22.5 hours after every boot. **v3** (built on Ubuntu `linux` `7.0.0-44.44`) now closes the remaining teardown gaps as well, hiding Secure EPT and TD control pages alongside guest RAM and enabling full-line `MOVDIR64B` cache-line resets on reclaim.

## What is here

| | What it does | State |
|---|---|---|
| [`guard/`](guard/) | A small service. It notices the storm, finds the guest that drives it and pauses that one guest. The host and the other guests keep running | Confirmed working. It has ended every storm it has met, each by pausing one guest |
| [`kernel/`](kernel/) | A host kernel patch (`v3`) and build script for Ubuntu 26.04 (`7.0.0-44.44`). While a TDX guest owns a page — guest RAM, Secure EPT, or TD control pages (`TDR`, `TDCS`, `TDVPR`, `TDCX`) — the host kernel has no direct-map entry for it, and every reclaimed page is reset with `MOVDIR64B` before reuse | **Confirmed working.** 9+ days of zero SMI storms on v2; v3 closes the Secure EPT, TD control-page, and `MOVDIR64B` teardown gaps. See [Results](#results-confirmed-working) |

The guard contains any fault that still occurs. The kernel patch removes the direct-map path that was poisoning guest memory. They are meant to run together.

## The fault

Intel TDX runs a virtual machine whose memory the host cannot read. Such a guest is called a TD here.

1. **A line of TD memory gets damaged.** Something on the host writes into a TD's private memory through the host kernel's direct map. The write uses the host key instead of the TD's private key, so the 64-byte line is marked poisoned. The damage always lands at offset `0x000` (the first 64-byte line of a 4 KiB page) during heavy disk, network, or guest-lifecycle activity. → the [kernel patch](kernel/)
2. **The guest reads the line and the host stalls.** The read should end in a machine check that stops one guest. On this CPU and firmware it becomes a system-management interrupt (SMI) instead, the guest is sent straight back to retry the read, and the loop runs about 2,000 times a second. Every round stops every CPU. → the [guard](guard/)
3. **The guest cannot be cleaned up.** Stopping or killing a guest with a poisoned private or control page causes the TDX module in SEAM mode to hit that poisoned line during teardown, triggering a fatal host machine check (`CATERR`) that resets the entire machine.

**What the CPU is missing.** Intel's condition for turning machine checks into SMIs on a TDX host is a CPU capability called `SEAM_NR`, bit 12 of `IA32_MCG_CAP`. The Xeon 6746E does not report it: `rdmsr -p 0 0x179` prints `f000c20`, and bit 12 (`0x1000`) is clear. The firmware turns the SMI mode on anyway. So a machine check inside a guest arrives as a plain SMI with no failure flag, the TDX module reports success, and the kernel sends the guest back in to read the same line again.

The whole chain in step 2 is written out in the [guard's README](guard/README.md#the-problem).

## Exactly what the v3 kernel patch does

While a TDX guest or the TDX module owns a page, the host kernel has **no present mapping** for it in the direct map:

1. **Splits direct-map pages to 4 KiB on sleepable paths** (before any spinlock or `mmu_lock` is taken):
   - Guest private RAM in `guest_memfd` (`kvm_gmem_get_pfn`, `__kvm_gmem_populate`), with a fast-path check so already-4 KiB pages skip the global page-attribute lock.
   - Secure EPT (`S-EPT`) page-table pages in `mmu_topup_memory_caches()` (`mmu_external_spt_cache`).
   - TD control pages (`TDR`, `TDCS`, `TDVPR`, `TDCX`) immediately after `alloc_page()` in KVM's TD and vCPU init paths.
2. **Hides every owned page immediately after the TDX SEAMCALL succeeds** (`TDH.MEM.PAGE.ADD`, `TDH.MEM.PAGE.AUG`, `TDH.MEM.SEPT.ADD`, `TDH.MNG.CREATE`, `TDH.MNG.ADDCX`, `TDH.VP.CREATE`, `TDH.VP.ADDCX`): flushes cache lines while still mapped (`CLFLUSHOPT`), clears the 4 KiB direct-map PTE (`P=0`), and flushes the kernel TLB across all CPUs (falling back to `flush_tlb_all()` if `_PAGE_GLOBAL` is absent so PCID-tagged entries are never left behind). Failed SEAMCALLs leave the page mapped.
3. **Restores cleanly on reclaim, or leaks safely on error:** When a guest private page, Secure EPT page, or TD control page (including `TDR` after `TDH.PHYMEM.PAGE.WBINVD`) is reclaimed, the patch restores its 4 KiB direct-map PTE with `_PAGE_PRESENT | _PAGE_RW | _PAGE_GLOBAL` in a single CPA call before resetting or freeing it. If reclaim or restore fails, the page is pinned with an extra reference and intentionally leaked — it is **never** wiped or returned to the buddy allocator while unmapped.
4. **Runs `MOVDIR64B` wipe on every CPU with `X86_FEATURE_MOVDIR64B`:** Upstream Linux 7.0 only runs `tdx_quirk_reset_paddr()` on CPUs carrying `X86_BUG_TDX_PW_MCE` (Sapphire Rapids / Emerald Rapids), skipping Xeon 6746E (Sierra Forest). v3 enables the full 64-byte `MOVDIR64B` write-conversion on reclaim for every CPU with `MOVDIR64B`, clearing TD ownership/poison without reading the old cache line before host reuse.
5. **Exposes 14 live health counters** in `/proc/tdx_direct_map` (`hide_ok`, `hide_fail`, `hide_full_flush`, `unshield_ok`, `unshield_fail`, `leak_pinned`, `leak_pin_fail`, `sept_hide_ok`, `sept_hide_fail`, `ctrl_hide_ok`, `ctrl_hide_fail`, `reclaim_unshield_ok`, `reclaim_unshield_fail`, `reset_movdir64b_ok`).

Full technical breakdown and exact file list are in [`kernel/README.md`](kernel/README.md).

## Is a host affected?

Everything here was found and confirmed on this platform:

| | |
|---|---|
| CPU | Intel Xeon 6746E (Sierra Forest), one socket, 112 cores |
| Host OS | Ubuntu 26.04 LTS, kernel `7.0.0-44.44` (v3) |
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

### The patched kernel (`v3`)

For Ubuntu 26.04 on amd64. Build the two packages from Ubuntu's `7.0.0-44.44` kernel source:

```
cd kernel
./build.sh
```

Then install them beside Ubuntu's kernel (modules first):

```
sudo dpkg -i linux-modules-7.0.0-39-generic_7.0.0-39.44_amd64.deb
sudo dpkg -i linux-image-unsigned-7.0.0-39-generic_7.0.0-39.44_amd64.deb
```

Nothing is replaced, and the host keeps starting Ubuntu's stock `7.0.0-44-generic` kernel until `7.0.0-39-generic` is chosen at boot. How to boot it, check it, and remove it, plus what it costs, are in [`kernel/README.md`](kernel/README.md).

## Results (confirmed working)

### 1. Direct-map shielding eliminated runtime SMI storms (`v2`, 2026-11-24 – 2026-12-03)

On the six boots before the direct-map patch, the first SMI storm hit between **4 minutes and 22.5 hours** after boot. After deploying direct-map shielding (`v2`, which hid guest private RAM and fixed v1's leak/PCID gaps):

- **9 consecutive days** under continuous multi-TD production workload across dozens of guest starts and stops.
- **0 runtime SMI storms.**
- **0 host page-fault oopses** and **0 hide/unshield failures.**

### 2. Why `v3` closes the remaining teardown path (2026-12-03)

During rapid back-to-back TD teardowns on `v2`, a single host machine check (`MC3_STATUS=0xbd80000000070135`: uncorrectable poisoned data write in SEAM mode under the tearing-down TD's private KeyID at page offset `0x000`) exposed the two paths `v2` intentionally left uncovered:

1. Secure EPT (`TDH.MEM.SEPT.ADD`) and TD control pages (`TDR`, `TDCS`, `TDVPR`, `TDCX`) were still writable on the host direct map.
2. Linux 7.0 skips `tdx_quirk_reset_paddr()` (`MOVDIR64B` wipe on reclaim) on Xeon 6746E (Sierra Forest) because `X86_BUG_TDX_PW_MCE` is gated to Sapphire Rapids / Emerald Rapids.

### 3. Live `v3` verification (`7.0.0-39-generic`, 2026-12-03)

Booted cleanly on the Xeon 6746E host with 8 concurrent TDX guests running live traffic:

| Counter / Check | Observed (`v3`) |
|---|---|
| Running kernel | `7.0.0-39-generic` (patched from Ubuntu `7.0.0-44.44`) |
| Concurrent TDX guests booted | 8 / 8 healthy |
| Guest private pages hidden (`hide_ok` / `hide_fail`) | 7,637,750 / 0 |
| Guest private pages restored (`unshield_ok` / `unshield_fail`) | 2,254,968 / 0 |
| Secure EPT pages hidden (`sept_hide_ok` / `sept_hide_fail`) | 14,929 / 0 |
| TD control pages hidden (`ctrl_hide_ok` / `ctrl_hide_fail`) | 267 / 0 |
| `MOVDIR64B` full-line resets (`reset_movdir64b_ok`) | 2,254,968 |
| Leaked / failed reclaim unshields (`leak_pinned` / `reclaim_unshield_fail`) | 0 / 0 |
| SMI storms / host errors | 0 / 0 |

## What is still open

- **Exact microarchitectural source of the direct-map line corruption.** Removing direct-map mappings stopped the storms without producing a host kernel oops — consistent with speculative / hardware prefetcher or silent direct-map side effects rather than an explicit software store.
- **The firmware SMI loop itself.** If a line is ever damaged outside the direct map (for example by DMA or firmware), a CPU without `SEAM_NR` still turns a guest poison read into an SMI storm. Keep the [guard](guard/) running alongside the patched kernel.

## License

MIT, see [LICENSE](LICENSE). The kernel patch is a change to Linux and carries the kernel's license, GPL-2.0-only.
