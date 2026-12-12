<div align="center">

<img src="logo.png" alt="Ultrahand Overlay logo" width="96">

# Ultrahand Overlay — rachosol fork

**Ultrahand 2.6.4 with the parental lock request that lets NS Parental Control show its full-screen lock screen.**

[![Platform](https://img.shields.io/badge/Platform-Nintendo%20Switch-E60012?style=for-the-badge&logo=nintendoswitch&logoColor=white)](https://www.nintendo.com/switch/)
[![Upstream](https://img.shields.io/badge/Upstream-ppkantorski%2FUltrahand--Overlay-181717?style=for-the-badge&logo=github)](https://github.com/ppkantorski/Ultrahand-Overlay)
[![Based on](https://img.shields.io/badge/Based%20on-v2.6.4-blue?style=for-the-badge)](https://github.com/ppkantorski/Ultrahand-Overlay/releases/tag/v2.6.4)
[![Firmware](https://img.shields.io/badge/Firmware-21.1.0-brightgreen?style=for-the-badge)](#tested-with)
[![License](https://img.shields.io/badge/License-GPL--2.0-189c11?style=for-the-badge)](../LICENSE)
[![Build](https://img.shields.io/github/actions/workflow/status/rachosol/Ultrahand-Overlay/build-parental-lock.yml?branch=rachosol%2Fparental-lock&style=for-the-badge&label=Build)](https://github.com/rachosol/Ultrahand-Overlay/actions/workflows/build-parental-lock.yml)

<p><strong>English</strong> · <a href="i18n/README.es.md">Español</a> · <a href="i18n/README.pt.md">Português</a> · <a href="i18n/README.fr.md">Français</a> · <a href="i18n/README.de.md">Deutsch</a> · <a href="i18n/README.it.md">Italiano</a> · <a href="i18n/README.zh-CN.md">简体中文</a> · <a href="i18n/README.ja.md">日本語</a> · <a href="i18n/README.ko.md">한국어</a> · <a href="i18n/README.ru.md">Русский</a></p>

</div>

---

## About this fork

This fork exists for one purpose: to let [NS Parental Control](https://github.com/rachosol/NSParentalControl) (NSPC) show a full-screen lock screen through the Ultrahand menu when the play time is over.

- All of the fork's work lives on the branch [`rachosol/parental-lock`](https://github.com/rachosol/Ultrahand-Overlay/tree/rachosol/parental-lock).
- `main` mirrors upstream unchanged and is kept in sync with GitHub's **Sync fork**.
- The Ultrahand version is not changed: the menu still reports itself as Ultrahand 2.6.4.

For everything else about Ultrahand (features, packages, configuration, themes), read the [upstream README](https://github.com/ppkantorski/Ultrahand-Overlay#readme).

---

## Changes from upstream

Base: upstream tag `v2.6.4` (commit `06b2ca3e`). The branch `rachosol/parental-lock` adds five commits:

| Commit | Change |
|---|---|
| `c6ed19ec` | Points the `lib/libultrahand` submodule to [rachosol/libultrahand](https://github.com/rachosol/libultrahand) and adds the CI workflow |
| `519bc701` | CI uses the portlibs of the `devkitpro/devkita64` image (`pkg.devkitpro.org` answers 403 to GitHub Actions) |
| `5acd12de` | CI builds libnx (first attempt, superseded by `7a46bca9`) |
| `6ac5fc63` | Submodule pinned to libultrahand `ca294e0` |
| `7a46bca9` | CI builds the libnx fork of the Ultrahand author (`ppkantorski/libnx` `b5e84ea`) |

Files changed (`git diff v2.6.4..rachosol/parental-lock`):

- `.gitmodules` — submodule URL `https://github.com/ppkantorski/libultrahand` → `https://github.com/rachosol/libultrahand`.
- `lib/libultrahand` — submodule commit `f407bac` (libultrahand of Ultrahand 2.6.4) → `ca294e0` (same base + the parental lock request).
- `.github/workflows/build-parental-lock.yml` — new workflow that builds `ovlmenu.ovl`.

No file under `source/` is changed. The behaviour comes entirely from the libultrahand fork (`libtesla/include/tesla.hpp`): every 500 ms the menu checks for `sdmc:/config/parental_control/lock.request`. When the NSPC sysmodule creates it, the menu deletes it and opens `sdmc:/switch/.overlays/parental_control.ovl` with the arguments `--lock --direct`, like a fresh launch combo. See the [libultrahand fork](https://github.com/rachosol/libultrahand/tree/rachosol/parental-lock) for details.

---

## Download & Install

This fork has no releases of its own. The built `ovlmenu.ovl` is distributed as an asset of the NS Parental Control release [**v2.6.1-rs3**](https://github.com/rachosol/NSParentalControl/releases/tag/v2.6.1-rs3).

1. Download `ovlmenu.ovl` from that release and check it against the release's `SHA256SUMS`.
2. Copy it to `/switch/.overlays/ovlmenu.ovl` on the SD card, replacing the original Ultrahand menu.
3. Install NS Parental Control v2.6.1-rs3 as described in its README.

> [!WARNING]
> Do **not** use Ultrahand's built-in **Update Ultrahand**. It reinstalls the original menu: everything else keeps working, but the NSPC lock screen disappears. To recover, copy this `ovlmenu.ovl` again.

> [!IMPORTANT]
> Hide the **sys-clk** and **sys-patch** overlays in Ultrahand (`hide=true` for each in `config/ultrahand/overlays.ini`). While one of them is open, the lock request is not served.

---

## Tested With

| Component | Version |
|---|---|
| Atmosphère | 1.10.1 |
| Firmware | 21.1.0 (emuMMC) |
| NS Parental Control | 2.6.1-rs3 |
| Ultrahand (this fork) | 2.6.4 + libultrahand `ca294e0` |

---

## Build from Source

Build the branch `rachosol/parental-lock` with its submodule:

```sh
git clone --recurse-submodules -b rachosol/parental-lock https://github.com/rachosol/Ultrahand-Overlay.git
cd Ultrahand-Overlay
```

Ultrahand 2.6.4 must be built with the **libnx fork of the Ultrahand author**, [`ppkantorski/libnx`](https://github.com/ppkantorski/libnx) at commit `b5e84ea076bd9388c2b21624ac5126c6f99b2d48`:

- the libnx of `devkitpro/devkita64:latest` is too old (it lacks `ommInitialize`);
- switchbrew libnx `master` renamed `BtmConnectedDeviceV13`, and v4.12.0 lacks the old `NacpStruct.lang_data`.

```sh
git clone --filter=blob:none https://github.com/ppkantorski/libnx.git /tmp/libnx
git -C /tmp/libnx checkout b5e84ea076bd9388c2b21624ac5126c6f99b2d48
make -C /tmp/libnx/nx -j"$(nproc)"
make -C /tmp/libnx/nx install
make -j"$(nproc)"
```

The result is `ovlmenu.ovl` in the repository root. The menu also needs the portlibs `switch-curl`, `switch-zlib`, `switch-mbedtls` and minizip, which the devkita64 image already provides.

**CI:** [`.github/workflows/build-parental-lock.yml`](https://github.com/rachosol/Ultrahand-Overlay/blob/rachosol/parental-lock/.github/workflows/build-parental-lock.yml) runs on every push to `rachosol/**` branches and on manual dispatch. It builds inside `devkitpro/devkita64:latest`, installs the libnx fork above, runs `make`, prints `sha256sum ovlmenu.ovl` and uploads the artifact `ovlmenu-parental-lock`.

---

## Keeping in Sync with Upstream

- `main` mirrors upstream: update it with **Sync fork** on GitHub. Never commit to `main`.
- When upstream publishes a new tag, rebase or recreate `rachosol/parental-lock` on it, together with a matching `rachosol/parental-lock` branch in the libultrahand fork, and pin the submodule to the new commit.
- After testing on a console, update the references in NS Parental Control (release asset, `SHA256SUMS`, "Tested with" in its README).

The full procedure is in [MAINTAINING.md](MAINTAINING.md).

---

## Author & License

Fork maintained by **Ramiro Choperena** — [github.com/rachosol](https://github.com/rachosol)

Original project by [ppkantorski](https://github.com/ppkantorski) — [Ultrahand-Overlay](https://github.com/ppkantorski/Ultrahand-Overlay).

Licensed under [GPLv2](../LICENSE), like upstream; the `libultra` library inside libultrahand is under [CC-BY-4.0](../SUB_LICENSE).
