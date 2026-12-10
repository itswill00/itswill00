<!--
  Profile README — itswill00
  Kept intentionally lean: flat-square badges, centered, plain language.
-->

<p align="center">
  <img src="https://img.shields.io/badge/will-android%20tinkerer-3DDC84?style=flat-square&logo=android&logoColor=white" />
  <img src="https://img.shields.io/badge/Surabaya-Indonesia-ff6b35?style=flat-square" />
  <img src="https://img.shields.io/badge/focus-MediaTek%20boot%20%26%20ports-8E44AD?style=flat-square" />
</p>

<h3 align="center"><em>tinker, break, rebuild.</em></h3>

<p align="center">
  <sub>It's not about having, but about maintaining.</sub>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Fusers%2Fitswill00&query=%24.public_repos&label=repos&color=24292f&style=flat-square" />
  <img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Fusers%2Fitswill00&query=%24.followers&label=followers&color=24292f&style=flat-square" />
  <img src="https://img.shields.io/github/stars/itswill00?affiliations=OWNER&label=stars&color=24292f&style=flat-square" />
</p>

---

Android at the edge of what ships. Most of what I build is bringing software to devices
the vendor never intended it for — an Ubuntu Touch port for the Redmi Note 14 4G
(`tanzanite`, MediaTek MT6789) where Xiaomi never released the kernel source, the stock
HyperOS camera rescued onto AOSP, and a rooted-device downloader that runs entirely on the
phone with no cloud behind it.

I care more about *why* something broke than that it now works. The write-ups below exist
because the reasoning is the part worth keeping.

## Selected work

<table>
<tr>
<td width="50%" valign="top">

### [tanzanite-ubuntu-touch](https://github.com/itswill00/tanzanite-ubuntu-touch)
Ubuntu Touch 20.04 / Halium 12 for the Redmi Note 14 4G. GKI 5.10 kernel with AppArmor and
385 vendor modules recovered from the `vendor_dlkm` partition, plus a recovery installer
that handles AVB.

<img src="https://img.shields.io/github/v/release/itswill00/tanzanite-ubuntu-touch?style=flat-square&label=release&color=77216F" />
<img src="https://img.shields.io/github/actions/workflow/status/itswill00/tanzanite-ubuntu-touch/validate.yml?branch=main&style=flat-square&label=validate" />
<img src="https://img.shields.io/badge/Halium-12-4E9A06?style=flat-square" />

</td>
<td width="50%" valign="top">

### [miuicamera-tanzanite](https://github.com/itswill00/miuicamera-tanzanite)
The stock HyperOS MiuiCamera (v6.1) ported to AOSP-based ROMs on the same device, shipped
as a KernelSU / Magisk module. Uses the device's real MediaTek camera HAL as-is and supplies
only the missing system pieces.

<img src="https://img.shields.io/github/v/release/itswill00/miuicamera-tanzanite?style=flat-square&label=release&color=3DDC84" />
<img src="https://img.shields.io/badge/KernelSU%20%7C%20Magisk-module-3DDC84?style=flat-square" />

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [HyperDL](https://github.com/itswill00/HyperDL)
On-device media downloader for rooted Android. No cloud, no accounts, no Termux needed at
runtime. A monochrome Material 3 WebUI over a Python engine.

<img src="https://img.shields.io/github/v/release/itswill00/HyperDL?style=flat-square&label=release&color=24292f" />
<img src="https://img.shields.io/github/license/itswill00/HyperDL?style=flat-square&color=blue" />
<img src="https://img.shields.io/badge/root-KernelSU%20%7C%20APatch%20%7C%20Magisk-24292f?style=flat-square" />

</td>
<td width="50%" valign="top">

### [xfi-directory](https://github.com/itswill00/xfi-directory)
Xiaomi Federation Indonesia — a directory of 110 Xiaomi Telegram communities across
Indonesia. Real profile photos, codename search, category filter, no framework and no build
step.

<img src="https://img.shields.io/badge/live-xiaomifederationindonesia.vercel.app-FF6900?style=flat-square" />
<img src="https://img.shields.io/badge/communities-110-FF6900?style=flat-square" />

</td>
</tr>
</table>

---

## Field notes

From the tanzanite port. Written as cause and effect, because the reasoning matters more
than the result:

- **[Module audit](https://github.com/itswill00/tanzanite-ubuntu-touch/blob/main/docs/MODULE_AUDIT.md)** —
  audio, torch and camera were all broken by the same cause: 178 vendor modules that live on
  `vendor_dlkm` inside `super.img`, not in `vendor_boot` where the port was looking.
- **[Bootloader and AVB](https://github.com/itswill00/tanzanite-ubuntu-touch/blob/main/docs/BOOTLOADER.md)** —
  why "you must flash fenrir/lkpatcher first" does not apply here, and why lkpatcher cannot
  patch this device at all.
- **[Build notes](https://github.com/itswill00/tanzanite-ubuntu-touch/blob/main/docs/BUILD_NOTES.md)** —
  the build traps worth remembering, including the ARM32 compat vDSO assembled by the wrong
  toolchain.
- **[Flashing guide](https://github.com/itswill00/tanzanite-ubuntu-touch/blob/main/docs/FLASHING_GUIDE.md)** —
  the exact recovery and AVB flow, in Indonesian and English.

---

## Toolbox

<p>
  <img src="https://img.shields.io/badge/python-3776AB?style=flat-square&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/c-A8B9CC?style=flat-square&logo=c&logoColor=white" />
  <img src="https://img.shields.io/badge/shell-4EAA25?style=flat-square&logo=gnubash&logoColor=white" />
  <img src="https://img.shields.io/badge/java-007396?style=flat-square&logo=openjdk&logoColor=white" />
  <img src="https://img.shields.io/badge/kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white" />
  <img src="https://img.shields.io/badge/sqlite-003B57?style=flat-square&logo=sqlite&logoColor=white" />
</p>

---

## Signals

<p align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=itswill00&theme=github_dark" />
</p>

<p align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=itswill00&theme=github_dark" />
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=itswill00&theme=github_dark" />
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com/?user=itswill00&theme=github-dark&hide_border=true" />
</p>

---

<p align="center">
  <sub>Recovery trees, internal tooling and a couple of Telegram bots live in private repos.</sub>
</p>
