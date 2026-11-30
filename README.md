# Sesame — broad kernel support, with a measured success rate

> 中文: [README_ZH.md](README_ZH.md)

Temporary root for Android kernels that have not yet patched CVE-2026-43499. **Samsung phones must
also be unpatched for CVE-2026-43284.** The app was released as GhostLock through r11; the exploit
and route names are unchanged.

Sesame runs on **two routes** — GhostLock (CVE-2026-43499) and the timer (CVE-2026-98260) — and does
two things well. It covers a wide range of kernels, because it derives a profile from your own kernel
image instead of a hand-maintained build list. And its success rate is measured on real devices, per
route, not estimated.

## Why Sesame

- **Two routes, not one.** GhostLock covers kernels whose futex priority-inheritance bug is still
  unpatched. The timer covers kernels where GhostLock has been patched but CVE-2026-98260 is open.
- **Broad kernel coverage.** A profile generator reads the kernel image, so an unlisted kernel can
  still generate its own profile. Five kernel families, several syscall carriers, and profiles for
  kernels where the default route does not fit.
- **Measured reliability.** Completion rates are measured on real devices, one fresh boot per run,
  and reported per route.
- **Vendor hardening handled.** OPPO/OnePlus SecureGuard and MediaTek MKP are neutralised where they
  are present (see [Vendor security workaround](#vendor-security-workaround)).

## Routes

### GhostLock (CVE-2026-43499)

The native route family: a syscall carrier places the waiter stamp, and the GhostLock step turns it
into the root transition.

| Route | Carrier | Page model | Notes |
|---|---|---|---|
| `select_stack` | 64-bit native | page-free | from upstream, made page-free |
| `tcp_zerocopy` | 64-bit native | page-based | from upstream |
| `multicast_waiter` | 64-bit native | page-free | from upstream, made page-free |
| `sigreturn` | 64-bit native | page-free | added by this fork |
| `select_stack` | 32-bit compat | page-free | added by this fork |
| `multicast_waiter` | 32-bit compat | page-free | added by this fork |

**DirtyFrag (CVE-2026-43284) is a post-W1 pipeline inside GhostLock, not a third route.** It depends
on a GhostLock route to deliver W1, then roots through the page cache (an init / libc++ hook). Where
it is available the pipeline order prefers it as a different post-W1 step; on KDP devices (Samsung)
it is the only viable one, because the forged credential is refused at the next LSM hook.

### Timer (CVE-2026-98260)

A separate engine: a standalone timer tool, delivered over Shizuku. It is used when the GhostLock
route is patched (for example the diting `5.10.246` and myron OS4 `6.12.69` kernels) and is offered
as an alternative on most profiles that carry a timer block.

## Kernel coverage

Support is organized by **kernel family**, not by phone model or by a list of individual builds:

**5.10 · 5.15 · 6.1 · 6.6 · 6.12**

If your kernel is in one of those families and is not patched for CVE-2026-43499, the app can
generate a profile from your own image and run it.

- **The generator is the coverage.** Tested against 40+ kernels; every one produces an accurate
  profile, identical to the result on the real device or in the emulator (see
  [`docs/DESIGN.md`](docs/DESIGN.md)).
- **77 built-in profiles.** The bundled profiles are the ones that passed independent verification;
  the exact list is in
  [`docs/kernel_profiles/BUNDLED_PROFILES.md`](docs/kernel_profiles/BUNDLED_PROFILES.md).
- **An unlisted kernel is still covered.** Generate a profile from your own image. The built-in list
  does not define the support boundary, and an upstream profile the maintainer has not personally
  tested is not removed for that reason.
- **A patched native route is not the end.** Those kernels fall back to the timer route where
  CVE-2026-98260 is open.
- 5.4 kernels appear only as bundled module-chain (DirtyFrag) examples; they are not a supported
  generator family.

Kernels outside these families have no derivation template and are currently out of scope.

## Measured success rate

One fresh boot per run; a correct profile runs at the full rate its route is capable of.

### GhostLock (CVE-2026-43499)

**Fully page-free**

| Phone | Kernel | Route | Completed | Typical time | Measured |
|---|---|---|---|---|---|
| Redmi K50 Ultra (`diting`) | 5.10.236 | `select_stack` | 10/10 | 8.0–8.7 s | 2026-11-14 |
| Redmi K50 Ultra (`diting`) | 5.10.236 | `sigreturn` | 4/10<br>(6 runs rebooted mid-run) | 6.8 s | 2026-11-14 |
| Redmi K50 Ultra (`diting`) | 5.10.236<br>(custom build) | `multicast_waiter` | 9/10 | 38.7–39.9 s | 2026-11-14 |
| Redmi K50 Ultra (`diting`) | 5.10.81 | `select_stack`<br>(32-bit compat) | 10/10 | 7.9 s | 2026-11-14 |
| POCO X6 Pro 5G (`duchamp`) | 6.1.138 | `select_stack` | 10/10 | 16.2–18.2 s | 2026-11-14 |
| POCO X6 Pro 5G (`duchamp`) | 6.1.138 | `select_stack`<br>(32-bit compat) | 10/10 | 16.9 s | 2026-11-14 |
| POCO X6 Pro 5G (`duchamp`) | 6.1.138 | `multicast_waiter`<br>(32-bit compat) | 8/10 | 16.3 s | 2026-11-14 |
| OnePlus 13T | 6.6.66 | `select_stack` | 10/10 | 16.5–17.1 s | 2026-11-14 |
| Xiaomi K90 Pro Max (`myron`) | 6.12.23 | `select_stack` | 10/10 | 34.9–35.2 s | 2026-11-14 |

**Fully page-based**

| Phone | Kernel | Route | Completed | Typical time | Measured |
|---|---|---|---|---|---|
| POCO X6 Pro 5G (`duchamp`) | 6.1.138 | `tcp_zerocopy` | 8/10 | 30–36 s | 2026-11-14 |

*All numbers are from the r11 release-candidate build (2026-11-14 series, versionCode 745).*

**DirtyFrag on KDP devices.** On the Samsung Galaxy A16 5G the GhostLock credential path is refused
(KDP), so the profile runs DirtyFrag after the same W1. The run is device-verified; its rate is not
part of the tables above.

### Timer (CVE-2026-98260)

The standalone timer tool (`KernelSnitch`), delivered over Shizuku.

| Phone | Kernel | Trigger | Completed | Typical chain | Plant `go`→zombie | Measured |
|---|---|---|---|---|---|---|
| Redmi K50 Ultra (`diting`) | 5.10.236 | `core_state` | 10/10 | 1 s (median; one 16 s) | 34–68 ms | 2026-11-29 |
| POCO X6 Pro 5G (`duchamp`) | 6.1.138 | `killable` | 10/10 | 18.5 s median (4–35 s) | 72–734 ms | 2026-11-29 |
| OnePlus 13T | 6.6.66 | `killable` | 10/10 | 1 s (1–2 s) | 47–177 ms | 2026-11-29 |

*Timer numbers: the standalone tool at `4a6123aa` (2,000-VMA locker range), one fresh boot per
run, the diting with the CPU-active hold; plant time is the tool's `go`→zombie line. The
50,000-VMA range read 10/10 / 10/10 / 7/10 on the same rigs with the plant at 0.15–10 s.*

## Vendor security workaround

Some OEM kernels add protection around the exploit's final steps. Sesame handles the two that are
measured on our devices:

- **OPPO / OnePlus SecureGuard** (`oplus_secure_guard`). The vendor module checks task credentials
  on every syscall and kills a process whose credentials drop. Before the handoff writes, Sesame
  loads a per-KMI `sgpatch` module that neutralises the guard's credential check; the handoff keeps
  the root transition out of the guarded victim by running it in a forked worker. The patch module
  is chosen by KMI and loaded only on a matching kernel.
- **MediaTek MKP** (`mkp`). MKP makes kernel and module text read-only below EL1, so an in-place
  text patch faults. Sesame finds the protection handle that covers the target page through MKP's
  own interface, destroys it with the kernel's own `DESTROY_HANDLE` operation, and only then writes;
  it fails closed if the destroy does not succeed. Validated on the POCO X6 Pro (6.1.138) and
  confirmed on the Realme Neo7 (6.1.134).

Both are vendor-specific and only act where the vendor module is present. If a kernel has patched
the GhostLock route outright, Sesame does not patch text at all and uses the timer route instead.

## Prerequisites

> [!WARNING]
> **Do not try this on vivo/iQOO phones, or on any phone with built-in anti-root protection. The
> maintainer does not own such a phone, the attack flow has not been tuned for it, and there is a
> risk of bricking the device.**  
> **You use this app entirely at your own risk.**

- Android 12 or newer.
- The kernel and its security patch level are not yet patched for CVE-2026-43499. **Samsung phones
  must also be unpatched for CVE-2026-43284.**
- A KernelSU-family root manager is installed first: KernelSU, KernelSU-Next, BakaSU (formerly
  ReSukiSU), KowSU, or SukiSU Ultra. Each manager gained temporary-root support in a different
  version; use the newest one you can. **Samsung phones must use
  [this manager](https://github.com/diabl0w/KernelSU).**

## Quick start

1. Install the APK and open the app.
2. The home screen checks your kernel.
3. If it reads **Supported / Profile ready**, keep the app in the foreground and tap **Run**.
4. Wait for `KernelSU ready`. `su` works until the next reboot. If the app shows **Reboot
   recommended**, reboot the phone: the run changed SELinux policy capabilities that the post-root
   repair could not restore, and the network may not work until the reboot.

## Generating a profile

> [!WARNING]
> Some fields in a profile are measured on the phone itself. Do not generate a profile for any
> kernel other than the one the phone is running.

1. Note the exact OS build.
2. For a Qualcomm phone, get `boot.img`, `xbl_config.img` and `uefi.img` from the same OS build;
   for a MediaTek phone, get `boot.img`, `vendor_boot.img` and `dtbo.img`. Extract them from the
   full OTA's `payload.bin`, or from the fastboot package, and copy them to the phone's storage.
3. Open the app and tap **Generate profile** on the home screen:

   <img src="docs/images/profile-generation/en/01-home.png" width="520" alt="The generate-profile entry on the home screen">

4. Choose **Parse local image**, then pick `boot.img` (or `payload.bin`):

   | Source | Image type |
   |---|---|
   | <img src="docs/images/profile-generation/en/02-source.png" width="360" alt="Source selection"> | <img src="docs/images/profile-generation/en/03-image-type.png" width="360" alt="Image-type selection"> |

5. Attach the platform image the app asks for (skipping is not recommended — the physical address
   may be wrong):
   - Qualcomm: `xbl_config.img`; if the physical load is still missing, `uefi.img`.
   - MediaTek: `vendor_boot.img`; if the offset is still missing, `dtbo.img`.

   <img src="docs/images/profile-generation/en/04-physical.png" width="420" alt="The xbl_config prompt on a Qualcomm phone">

6. If the app asks **Multiple routes are available — choose one**, pick from the rows. Each option
   is two fields — the route and its carrier. A route that also has a 32-bit layout appears twice,
   tagged `64-bit native` and `32-bit compat`. The grade on the right is the route's mechanism
   hint, not a prediction for your kernel or carrier; it reads **not measured** when there is no
   evidence:

   <img src="docs/images/profile-generation/en/05-route.png" width="420" alt="Route selection">

7. If the app asks for a page-free plan, choose from the row descriptions. Each row states where
   the lock and the value come from; the dangerous Samsung serial-port area is labelled separately:

   <img src="docs/images/profile-generation/en/06-plan.png" width="420" alt="Page-free anchor space selection">

8. If **Slab stride** appears, pick a value marked **Confirmed** or **Consistent**, or skip it and
   merge the measurement from the home screen later.

9. **Export** the profile, then select it. A generated profile that is not exported is lost when
   you leave the screen.

## If a run fails

- **Reboot and retry.** A fresh boot is the strongest single lever; one attempt per boot.
- **If the app says Reboot recommended, reboot.** The run changed the SELinux policy capabilities
  and the post-root repair did not restore them; the network may be blocked until the reboot.
- **Check the plan, route and 64/32-bit choice** if the app offered one; each option can produce a
  different success rate.
- **Export the log** and attach it to the issue, together with the profile-generation log and the
  attack-run log.

## How we improve the success rate

An exploit has many steps, and a mistake in any one of them lowers the success rate of the whole
chain. This branch optimizes the following steps:

1. **The main routes no longer depend on a sprayed page.** The old route leaked a page, freed it,
   reclaimed it with controlled contents, and hoped the allocator returned the same page; a page
   reclaimed elsewhere could take the phone down. The lock used for the write now sits in a fixed,
   all-zero region of the kernel. (`tcp_zerocopy` is the exception: its lock is a crafted object
   and stays page-based by construction.)
2. **Profiles are generated from measurable facts.** The app fills a profile from facts where it
   has them and falls back to heuristics only where it has none. A profile that was a few bytes off
   used to fail in the middle of the chain; that class of failure is gone.
3. **Older 5.10 kernels get a route that fits.** Two extra routes cover kernels the default route
   cannot reach: one for older 5.10 layouts, and a 32-bit helper for 5.10.43 / 5.10.81 / 5.10.101,
   whose stack layouts are outside the 64-bit route's reach. The same helper is now also offered
   where both layouts fit (for example a second `select_stack` choice on 6.1.138); the shipped
   profile follows the measured route order.
4. **A failed attempt cleans up after itself.** Kernel state left behind by one attempt used to
   spoil the next. The app disarms after every attempt and retries the early stages, so one miss
   does not end the run.
5. **A stage that cannot finish stops.** A walk that would never end used to leave the app waiting
   indefinitely. A stage that cannot complete now stops and reports where it stopped.
6. **The log says what happened.** The app logs with as little delay as it can and can export the
   log.

## Acknowledgements

This repository is a fork of [YuKongA/ghostlock-app](https://github.com/YuKongA/ghostlock-app),
with the optional DirtyFrag route adapted from
[diabl0w/DFRoot](https://github.com/diabl0w/DFRoot), Apache License 2.0. Upstream in turn credits:

- [NebuSec/CyberMeowfia](https://github.com/NebuSec/CyberMeowfia)
- [JoinChang/ghostlock-oneplus](https://github.com/JoinChang/ghostlock-oneplus)
- [x-spy/CVE-2026-43499-popsicle](https://github.com/x-spy/CVE-2026-43499-popsicle)
- [lsposed/lspromise](https://github.com/lsposed/lspromise)
- [combeng6th/DirtyInit](https://github.com/combeng6th/DirtyInit)

The app also uses [miuix](https://github.com/compose-miuix-ui/miuix),
[Shizuku](https://github.com/RikkaApps/Shizuku),
[Typesafe Config](https://github.com/lightbend/config) and Apache Commons Compress. The diting 5.10
offsets were initially based on the OPPO Reno10 Pro+ (CPH2521).

## License

Apache License 2.0 — see [LICENSE](LICENSE). Root is temporary and probabilistic. The built-in
profiles are based on real-device or emulator verification; the actual run result is what counts.
You use this software entirely at your own risk.
