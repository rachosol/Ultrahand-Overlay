<div align="center">

<img src="../logo.png" alt="Ultrahand-Overlay-Logo" width="96">

# Ultrahand Overlay — rachosol fork

**Ultrahand 2.6.4 mit der Kindersicherungs-Sperranfrage, mit der NS Parental Control seinen Vollbild-Sperrbildschirm anzeigen kann.**

[![Platform](https://img.shields.io/badge/Platform-Nintendo%20Switch-E60012?style=for-the-badge&logo=nintendoswitch&logoColor=white)](https://www.nintendo.com/switch/)
[![Upstream](https://img.shields.io/badge/Upstream-ppkantorski%2FUltrahand--Overlay-181717?style=for-the-badge&logo=github)](https://github.com/ppkantorski/Ultrahand-Overlay)
[![Based on](https://img.shields.io/badge/Based%20on-v2.6.4-blue?style=for-the-badge)](https://github.com/ppkantorski/Ultrahand-Overlay/releases/tag/v2.6.4)
[![Firmware](https://img.shields.io/badge/Firmware-21.1.0-brightgreen?style=for-the-badge)](#getestet-mit)
[![License](https://img.shields.io/badge/License-GPL--2.0-189c11?style=for-the-badge)](../../LICENSE)
[![Build](https://img.shields.io/github/actions/workflow/status/rachosol/Ultrahand-Overlay/build-parental-lock.yml?branch=rachosol%2Fparental-lock&style=for-the-badge&label=Build)](https://github.com/rachosol/Ultrahand-Overlay/actions/workflows/build-parental-lock.yml)

<p><a href="../README.md">English</a> · <a href="README.es.md">Español</a> · <a href="README.pt.md">Português</a> · <a href="README.fr.md">Français</a> · <strong>Deutsch</strong> · <a href="README.it.md">Italiano</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.ru.md">Русский</a></p>

</div>

---

## Über diesen Fork

Dieser Fork hat nur einen Zweck: [NS Parental Control](https://github.com/rachosol/NSParentalControl) (NSPC) soll über das Ultrahand-Menü einen Vollbild-Sperrbildschirm anzeigen können, wenn die Spielzeit abgelaufen ist.

- Die gesamte Arbeit des Forks liegt im Branch [`rachosol/parental-lock`](https://github.com/rachosol/Ultrahand-Overlay/tree/rachosol/parental-lock).
- `main` spiegelt Upstream unverändert und wird mit GitHubs **Sync fork** aktuell gehalten.
- Die Ultrahand-Version ändert sich nicht: Das Menü meldet sich weiterhin als Ultrahand 2.6.4.

Für alles Weitere zu Ultrahand (Funktionen, Pakete, Konfiguration, Themes) siehe das [Upstream-README](https://github.com/ppkantorski/Ultrahand-Overlay#readme).

---

## Änderungen gegenüber Upstream

Basis: Upstream-Tag `v2.6.4` (Commit `06b2ca3e`). Der Branch `rachosol/parental-lock` fügt fünf Commits hinzu:

| Commit | Änderung |
|---|---|
| `c6ed19ec` | Lässt das Submodul `lib/libultrahand` auf [rachosol/libultrahand](https://github.com/rachosol/libultrahand) zeigen und fügt den CI-Workflow hinzu |
| `519bc701` | Die CI nutzt die Portlibs des Images `devkitpro/devkita64` (`pkg.devkitpro.org` antwortet GitHub Actions mit 403) |
| `5acd12de` | Die CI baut libnx (erster Versuch, ersetzt durch `7a46bca9`) |
| `6ac5fc63` | Submodul auf libultrahand `ca294e0` fixiert |
| `7a46bca9` | Die CI baut den libnx-Fork des Ultrahand-Autors (`ppkantorski/libnx` `b5e84ea`) |

Geänderte Dateien (`git diff v2.6.4..rachosol/parental-lock`):

- `.gitmodules` — Submodul-URL `https://github.com/ppkantorski/libultrahand` → `https://github.com/rachosol/libultrahand`.
- `lib/libultrahand` — Submodul-Commit `f407bac` (libultrahand von Ultrahand 2.6.4) → `ca294e0` (gleiche Basis + die Kindersicherungs-Sperranfrage).
- `.github/workflows/build-parental-lock.yml` — neuer Workflow, der `ovlmenu.ovl` baut.

Keine Datei unter `source/` wird geändert. Das Verhalten stammt vollständig aus dem libultrahand-Fork (`libtesla/include/tesla.hpp`): Alle 500 ms prüft das Menü, ob `sdmc:/config/parental_control/lock.request` existiert. Sobald das NSPC-Sysmodul die Datei anlegt, löscht das Menü sie und öffnet `sdmc:/switch/.overlays/parental_control.ovl` mit den Argumenten `--lock --direct`, wie bei einer frischen Start-Tastenkombination. Details stehen im [libultrahand-Fork](https://github.com/rachosol/libultrahand/tree/rachosol/parental-lock).

---

## Download und Installation

Dieser Fork hat keine eigenen Releases. Die gebaute `ovlmenu.ovl` wird als Asset des NS-Parental-Control-Releases [**v2.6.1-rs3**](https://github.com/rachosol/NSParentalControl/releases/tag/v2.6.1-rs3) verteilt.

1. Lade `ovlmenu.ovl` aus diesem Release herunter und prüfe sie gegen die `SHA256SUMS` des Releases.
2. Kopiere sie nach `/switch/.overlays/ovlmenu.ovl` auf der SD-Karte und ersetze damit das ursprüngliche Ultrahand-Menü.
3. Installiere NS Parental Control v2.6.1-rs3 wie in dessen README beschrieben.

> [!WARNING]
> Verwende **nicht** die eingebaute Option **Update Ultrahand**. Sie installiert das ursprüngliche Menü neu: Alles andere funktioniert weiter, aber der NSPC-Sperrbildschirm verschwindet. Zur Wiederherstellung kopiere diese `ovlmenu.ovl` erneut.

> [!IMPORTANT]
> Blende die Overlays **sys-clk** und **sys-patch** in Ultrahand aus (`hide=true` für jedes in `config/ultrahand/overlays.ini`). Solange eines davon geöffnet ist, wird die Sperranfrage nicht bearbeitet.

---

## Getestet mit

| Komponente | Version |
|---|---|
| Atmosphère | 1.10.1 |
| Firmware | 21.1.0 (emuMMC) |
| NS Parental Control | 2.6.1-rs3 |
| Ultrahand (dieser Fork) | 2.6.4 + libultrahand `ca294e0` |

---

## Aus dem Quellcode bauen

Baue den Branch `rachosol/parental-lock` mit seinem Submodul:

```sh
git clone --recurse-submodules -b rachosol/parental-lock https://github.com/rachosol/Ultrahand-Overlay.git
cd Ultrahand-Overlay
```

Ultrahand 2.6.4 muss mit dem **libnx-Fork des Ultrahand-Autors** gebaut werden, [`ppkantorski/libnx`](https://github.com/ppkantorski/libnx) im Commit `b5e84ea076bd9388c2b21624ac5126c6f99b2d48`:

- die libnx von `devkitpro/devkita64:latest` ist zu alt (ihr fehlt `ommInitialize`);
- switchbrew libnx `master` hat `BtmConnectedDeviceV13` umbenannt, und v4.12.0 fehlt das alte `NacpStruct.lang_data`.

```sh
git clone --filter=blob:none https://github.com/ppkantorski/libnx.git /tmp/libnx
git -C /tmp/libnx checkout b5e84ea076bd9388c2b21624ac5126c6f99b2d48
make -C /tmp/libnx/nx -j"$(nproc)"
make -C /tmp/libnx/nx install
make -j"$(nproc)"
```

Das Ergebnis ist `ovlmenu.ovl` im Stammverzeichnis des Repositorys. Das Menü braucht außerdem die Portlibs `switch-curl`, `switch-zlib`, `switch-mbedtls` und minizip, die das devkita64-Image bereits mitbringt.

**CI:** [`.github/workflows/build-parental-lock.yml`](https://github.com/rachosol/Ultrahand-Overlay/blob/rachosol/parental-lock/.github/workflows/build-parental-lock.yml) läuft bei jedem Push auf `rachosol/**`-Branches und bei manuellem Auslösen. Er baut in `devkitpro/devkita64:latest`, installiert den oben genannten libnx-Fork, führt `make` aus, gibt `sha256sum ovlmenu.ovl` aus und lädt das Artefakt `ovlmenu-parental-lock` hoch.

---

## Mit Upstream synchron halten

- `main` spiegelt Upstream: Aktualisiere ihn mit **Sync fork** auf GitHub. Committe nie auf `main`.
- Wenn Upstream einen neuen Tag veröffentlicht, rebase `rachosol/parental-lock` darauf oder erstelle den Branch neu, zusammen mit einem passenden `rachosol/parental-lock`-Branch im libultrahand-Fork, und fixiere das Submodul auf den neuen Commit.
- Aktualisiere nach dem Test auf einer Konsole die Verweise in NS Parental Control (Release-Asset, `SHA256SUMS`, „Tested with“ in dessen README).

Das vollständige Verfahren steht in [MAINTAINING.md](../MAINTAINING.md).

---

## Autor und Lizenz

Fork gepflegt von **Ramiro Choperena** — [github.com/rachosol](https://github.com/rachosol)

Originalprojekt von [ppkantorski](https://github.com/ppkantorski) — [Ultrahand-Overlay](https://github.com/ppkantorski/Ultrahand-Overlay).

Lizenziert unter [GPLv2](../../LICENSE), wie Upstream; die Bibliothek `libultra` in libultrahand steht unter [CC-BY-4.0](../../SUB_LICENSE).
