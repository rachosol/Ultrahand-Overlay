# Maintaining the rachosol fork of Ultrahand Overlay

## Where the fork's work lives

| Repository | Branch | Content |
|---|---|---|
| [rachosol/Ultrahand-Overlay](https://github.com/rachosol/Ultrahand-Overlay) | `main` | Mirror of upstream. Updated only with **Sync fork**; never commit here. |
| [rachosol/Ultrahand-Overlay](https://github.com/rachosol/Ultrahand-Overlay) | `rachosol/parental-lock` | Upstream tag `v2.6.4` + submodule pointed at the libultrahand fork + CI workflow `build-parental-lock.yml`. |
| [rachosol/libultrahand](https://github.com/rachosol/libultrahand) | `rachosol/parental-lock` | Upstream `f407bac` (libultrahand of Ultrahand 2.6.4) + the parental lock request in `libtesla/include/tesla.hpp` (`f3fd7bf`, `ca294e0`). |
| [rachosol/NSParentalControl](https://github.com/rachosol/NSParentalControl) | release `v2.6.1-rs3` | Distributes the built `ovlmenu.ovl` (with `SHA256SUMS`). The forks have no releases of their own. |

The fork-specific files are `.gitmodules`, the `lib/libultrahand` submodule pin and `.github/workflows/build-parental-lock.yml`, plus this documentation under `.github/`. Nothing under `source/` is changed.

## Updating to a new upstream version

1. **Sync `main`** in both forks with GitHub's **Sync fork** (Ultrahand-Overlay and libultrahand).
2. **Find the base commits.** Note the new Ultrahand tag (for example `vX.Y.Z`) and the libultrahand commit its `lib/libultrahand` submodule points to (`git ls-tree vX.Y.Z lib/libultrahand`).
3. **libultrahand first.** Create a new branch from that libultrahand commit, or rebase `rachosol/parental-lock` onto it, and re-apply `f3fd7bf` and `ca294e0` (`git cherry-pick`). Resolve conflicts in `libtesla/include/tesla.hpp` by keeping the upstream code and re-inserting the `rachosol:` blocks: the `PARENTAL_LOCK_*` constants, `parentalLockActive` and `forceFullscreenLayer`; the full-screen layer block; the 500 ms check of `lock.request` in the background loop; `#include <utility>`. Push the branch.
4. **Ultrahand-Overlay.** Rebase or recreate `rachosol/parental-lock` on the new tag: keep the submodule URL `https://github.com/rachosol/libultrahand` in `.gitmodules`, pin `lib/libultrahand` to the new libultrahand commit from step 3, and keep `.github/workflows/build-parental-lock.yml`.
5. **Check the libnx requirement.** Upstream builds against the author's libnx fork. Look up which libnx the new Ultrahand version needs and update the `ppkantorski/libnx` commit in the workflow if it changed (2.6.4: `b5e84ea076bd9388c2b21624ac5126c6f99b2d48`). Known traps: the libnx of `devkitpro/devkita64:latest` is too old (no `ommInitialize`); switchbrew libnx `master` renamed `BtmConnectedDeviceV13`; v4.12.0 lacks the old `NacpStruct.lang_data`; `pkg.devkitpro.org` answers 403 to GitHub Actions, so use the portlibs of the image.
6. **CI.** Push the branch; the workflow runs on `rachosol/**`. Download the `ovlmenu-parental-lock` artifact and note the `sha256sum` printed by the job.
7. **Verify on a console.** Copy `ovlmenu.ovl` to `/switch/.overlays/ovlmenu.ovl` and confirm: the menu opens normally; when the NSPC play time is over, the full-screen lock screen appears (with sys-clk and sys-patch hidden in `config/ultrahand/overlays.ini`); no regressions in normal use. A green build proves nothing about the lock screen.
8. **Publish through NSPC.** Attach `ovlmenu.ovl` to the corresponding NS Parental Control release and add its hash to the release's `SHA256SUMS`.
9. **Update NSPC's README**: the "Tested with" table (Atmosphère, firmware, Ultrahand version) and the "Linked with" references to the libultrahand commit and this fork.
10. Update this fork's READMEs (see below): changes table, "Based on" badge, Tested With.

## Updating the README

- The English `.github/README.md` is the source. Ten languages, like [HyperShield](https://github.com/rachosol/HyperShield): English, Spanish (`es`), Portuguese (`pt`), French (`fr`), German (`de`), Italian (`it`), Simplified Chinese (`zh-CN`), Japanese (`ja`), Korean (`ko`) and Russian (`ru`). The translations `.github/i18n/README.<code>.md` keep an identical structure (same sections, tables, code blocks, badges and warnings) and are updated **in the same commit** as the English text.
- Never translate identifiers, paths, commit ids, branch names, workflow names or menu labels such as **Update Ultrahand**.
- **Adding a language**: create `.github/i18n/README.<lang>.md` from the English file and add its entry to the language switcher of **every** README (English and all translations), with the current language in `<strong>`.
- **Badges** (in this order): Platform · Upstream · Based on · Firmware · License · Build. The static ones (base version, firmware) change only after the build has been tested on a console. The Build badge points at `build-parental-lock.yml` on the branch `rachosol%2Fparental-lock`.
- Never edit upstream's root `README.md`: GitHub shows `.github/README.md` instead, and leaving the root untouched keeps **Sync fork** free of conflicts.
- No credentials, tokens or private hostnames in any README.
- Check every relative link after editing: from `.github/` repository files are `../LICENSE`, `../SUB_LICENSE`, `workflows/…`; from `.github/i18n/` they are `../../LICENSE`, `../../SUB_LICENSE`, `../workflows/…`, `../MAINTAINING.md`, `../README.md`. In-page anchors differ per language (`#tested-with`, `#probado-con`, `#testado-com`, …).
- **Icon:** every README (English and all translations) starts with `.github/logo.png` (cropped from upstream's `.pics/` logo) centred above the title: `logo.png` from `.github/`, `../logo.png` from `.github/i18n/`.
- Release notes, if any, are written in the same ten languages: English first, then `## Español`, `## Português`, `## Français`, `## Deutsch`, `## Italiano`, `## 简体中文`, `## 日本語`, `## 한국어` and `## Русский`, separated by `---`.
