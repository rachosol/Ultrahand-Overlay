<div align="center">

<img src="../logo.png" alt="Logo di Ultrahand Overlay" width="96">

# Ultrahand Overlay — rachosol fork

**Ultrahand 2.6.4 con la richiesta di blocco parentale che permette a NS Parental Control di mostrare la sua schermata di blocco a schermo intero.**

[![Platform](https://img.shields.io/badge/Platform-Nintendo%20Switch-E60012?style=for-the-badge&logo=nintendoswitch&logoColor=white)](https://www.nintendo.com/switch/)
[![Upstream](https://img.shields.io/badge/Upstream-ppkantorski%2FUltrahand--Overlay-181717?style=for-the-badge&logo=github)](https://github.com/ppkantorski/Ultrahand-Overlay)
[![Based on](https://img.shields.io/badge/Based%20on-v2.6.4-blue?style=for-the-badge)](https://github.com/ppkantorski/Ultrahand-Overlay/releases/tag/v2.6.4)
[![Firmware](https://img.shields.io/badge/Firmware-21.1.0-brightgreen?style=for-the-badge)](#testato-con)
[![License](https://img.shields.io/badge/License-GPL--2.0-189c11?style=for-the-badge)](../../LICENSE)
[![Build](https://img.shields.io/github/actions/workflow/status/rachosol/Ultrahand-Overlay/build-parental-lock.yml?branch=rachosol%2Fparental-lock&style=for-the-badge&label=Build)](https://github.com/rachosol/Ultrahand-Overlay/actions/workflows/build-parental-lock.yml)

<p><a href="../README.md">English</a> · <a href="README.es.md">Español</a> · <a href="README.pt.md">Português</a> · <a href="README.fr.md">Français</a> · <a href="README.de.md">Deutsch</a> · <strong>Italiano</strong> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.ru.md">Русский</a></p>

</div>

---

## Informazioni su questo fork

Questo fork esiste per un solo scopo: permettere a [NS Parental Control](https://github.com/rachosol/NSParentalControl) (NSPC) di mostrare una schermata di blocco a schermo intero tramite il menu di Ultrahand quando il tempo di gioco è finito.

- Tutto il lavoro del fork si trova nel branch [`rachosol/parental-lock`](https://github.com/rachosol/Ultrahand-Overlay/tree/rachosol/parental-lock).
- `main` rispecchia upstream senza modifiche e viene mantenuto aggiornato con **Sync fork** di GitHub.
- La versione di Ultrahand non cambia: il menu continua a identificarsi come Ultrahand 2.6.4.

Per tutto il resto su Ultrahand (funzionalità, pacchetti, configurazione, temi), consulta il [README di upstream](https://github.com/ppkantorski/Ultrahand-Overlay#readme).

---

## Modifiche rispetto a upstream

Base: tag upstream `v2.6.4` (commit `06b2ca3e`). Il branch `rachosol/parental-lock` aggiunge cinque commit:

| Commit | Modifica |
|---|---|
| `c6ed19ec` | Fa puntare il sottomodulo `lib/libultrahand` a [rachosol/libultrahand](https://github.com/rachosol/libultrahand) e aggiunge il workflow di CI |
| `519bc701` | La CI usa le portlibs dell'immagine `devkitpro/devkita64` (`pkg.devkitpro.org` risponde 403 a GitHub Actions) |
| `5acd12de` | La CI compila libnx (primo tentativo, sostituito da `7a46bca9`) |
| `6ac5fc63` | Sottomodulo fissato a libultrahand `ca294e0` |
| `7a46bca9` | La CI compila il fork di libnx dell'autore di Ultrahand (`ppkantorski/libnx` `b5e84ea`) |

File modificati (`git diff v2.6.4..rachosol/parental-lock`):

- `.gitmodules` — URL del sottomodulo `https://github.com/ppkantorski/libultrahand` → `https://github.com/rachosol/libultrahand`.
- `lib/libultrahand` — commit del sottomodulo `f407bac` (libultrahand di Ultrahand 2.6.4) → `ca294e0` (stessa base + la richiesta di blocco parentale).
- `.github/workflows/build-parental-lock.yml` — nuovo workflow che compila `ovlmenu.ovl`.

Nessun file sotto `source/` viene modificato. Il comportamento deriva interamente dal fork di libultrahand (`libtesla/include/tesla.hpp`): ogni 500 ms il menu controlla se esiste `sdmc:/config/parental_control/lock.request`. Quando il sysmodule di NSPC lo crea, il menu lo elimina e apre `sdmc:/switch/.overlays/parental_control.ovl` con gli argomenti `--lock --direct`, come una nuova combinazione di avvio. I dettagli sono nel [fork di libultrahand](https://github.com/rachosol/libultrahand/tree/rachosol/parental-lock).

---

## Download e installazione

Questo fork non ha release proprie. Il `ovlmenu.ovl` compilato è distribuito come asset della release di NS Parental Control [**v2.6.1-rs3**](https://github.com/rachosol/NSParentalControl/releases/tag/v2.6.1-rs3).

1. Scarica `ovlmenu.ovl` da quella release e verificalo con il `SHA256SUMS` della release.
2. Copialo in `/switch/.overlays/ovlmenu.ovl` sulla scheda SD, sostituendo il menu originale di Ultrahand.
3. Installa NS Parental Control v2.6.1-rs3 come descritto nel suo README.

> [!WARNING]
> **Non** usare l'opzione integrata **Update Ultrahand**. Reinstalla il menu originale: tutto il resto continua a funzionare, ma la schermata di blocco di NSPC scompare. Per ripristinarla, copia di nuovo questo `ovlmenu.ovl`.

> [!IMPORTANT]
> Nascondi gli overlay **sys-clk** e **sys-patch** in Ultrahand (`hide=true` per ciascuno in `config/ultrahand/overlays.ini`). Finché uno di essi è aperto, la richiesta di blocco non viene gestita.

---

## Testato con

| Componente | Versione |
|---|---|
| Atmosphère | 1.10.1 |
| Firmware | 21.1.0 (emuMMC) |
| NS Parental Control | 2.6.1-rs3 |
| Ultrahand (questo fork) | 2.6.4 + libultrahand `ca294e0` |

---

## Compilare dai sorgenti

Compila il branch `rachosol/parental-lock` con il suo sottomodulo:

```sh
git clone --recurse-submodules -b rachosol/parental-lock https://github.com/rachosol/Ultrahand-Overlay.git
cd Ultrahand-Overlay
```

Ultrahand 2.6.4 deve essere compilato con il **fork di libnx dell'autore di Ultrahand**, [`ppkantorski/libnx`](https://github.com/ppkantorski/libnx) al commit `b5e84ea076bd9388c2b21624ac5126c6f99b2d48`:

- la libnx di `devkitpro/devkita64:latest` è troppo vecchia (manca `ommInitialize`);
- il `master` di switchbrew libnx ha rinominato `BtmConnectedDeviceV13`, e la v4.12.0 non ha il vecchio `NacpStruct.lang_data`.

```sh
git clone --filter=blob:none https://github.com/ppkantorski/libnx.git /tmp/libnx
git -C /tmp/libnx checkout b5e84ea076bd9388c2b21624ac5126c6f99b2d48
make -C /tmp/libnx/nx -j"$(nproc)"
make -C /tmp/libnx/nx install
make -j"$(nproc)"
```

Il risultato è `ovlmenu.ovl` nella radice del repository. Il menu richiede anche le portlibs `switch-curl`, `switch-zlib`, `switch-mbedtls` e minizip, già incluse nell'immagine devkita64.

**CI:** [`.github/workflows/build-parental-lock.yml`](https://github.com/rachosol/Ultrahand-Overlay/blob/rachosol/parental-lock/.github/workflows/build-parental-lock.yml) viene eseguito a ogni push sui branch `rachosol/**` e su avvio manuale. Compila dentro `devkitpro/devkita64:latest`, installa il fork di libnx indicato sopra, esegue `make`, stampa `sha256sum ovlmenu.ovl` e carica l'artefatto `ovlmenu-parental-lock`.

---

## Mantenere la sincronizzazione con upstream

- `main` rispecchia upstream: aggiornalo con **Sync fork** su GitHub. Non fare mai commit su `main`.
- Quando upstream pubblica un nuovo tag, fai il rebase di `rachosol/parental-lock` su di esso o ricrealo, insieme a un branch `rachosol/parental-lock` corrispondente nel fork di libultrahand, e fissa il sottomodulo al nuovo commit.
- Dopo il test su una console, aggiorna i riferimenti in NS Parental Control (asset della release, `SHA256SUMS`, "Tested with" nel suo README).

La procedura completa è in [MAINTAINING.md](../MAINTAINING.md).

---

## Autore e licenza

Fork mantenuto da **Ramiro Choperena** — [github.com/rachosol](https://github.com/rachosol)

Progetto originale di [ppkantorski](https://github.com/ppkantorski) — [Ultrahand-Overlay](https://github.com/ppkantorski/Ultrahand-Overlay).

Distribuito con licenza [GPLv2](../../LICENSE), come upstream; la libreria `libultra` all'interno di libultrahand è sotto [CC-BY-4.0](../../SUB_LICENSE).
