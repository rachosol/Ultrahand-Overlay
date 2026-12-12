<div align="center">

<img src="../logo.png" alt="Logo d'Ultrahand Overlay" width="96">

# Ultrahand Overlay — rachosol fork

**Ultrahand 2.6.4 avec la demande de verrouillage parental qui permet à NS Parental Control d'afficher son écran de verrouillage en plein écran.**

[![Platform](https://img.shields.io/badge/Platform-Nintendo%20Switch-E60012?style=for-the-badge&logo=nintendoswitch&logoColor=white)](https://www.nintendo.com/switch/)
[![Upstream](https://img.shields.io/badge/Upstream-ppkantorski%2FUltrahand--Overlay-181717?style=for-the-badge&logo=github)](https://github.com/ppkantorski/Ultrahand-Overlay)
[![Based on](https://img.shields.io/badge/Based%20on-v2.6.4-blue?style=for-the-badge)](https://github.com/ppkantorski/Ultrahand-Overlay/releases/tag/v2.6.4)
[![Firmware](https://img.shields.io/badge/Firmware-21.1.0-brightgreen?style=for-the-badge)](#testé-avec)
[![License](https://img.shields.io/badge/License-GPL--2.0-189c11?style=for-the-badge)](../../LICENSE)
[![Build](https://img.shields.io/github/actions/workflow/status/rachosol/Ultrahand-Overlay/build-parental-lock.yml?branch=rachosol%2Fparental-lock&style=for-the-badge&label=Build)](https://github.com/rachosol/Ultrahand-Overlay/actions/workflows/build-parental-lock.yml)

<p><a href="../README.md">English</a> · <a href="README.es.md">Español</a> · <a href="README.pt.md">Português</a> · <strong>Français</strong> · <a href="README.de.md">Deutsch</a> · <a href="README.it.md">Italiano</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.ru.md">Русский</a></p>

</div>

---

## À propos de ce fork

Ce fork n'a qu'un seul but : permettre à [NS Parental Control](https://github.com/rachosol/NSParentalControl) (NSPC) d'afficher un écran de verrouillage en plein écran via le menu d'Ultrahand lorsque le temps de jeu est écoulé.

- Tout le travail du fork se trouve sur la branche [`rachosol/parental-lock`](https://github.com/rachosol/Ultrahand-Overlay/tree/rachosol/parental-lock).
- `main` reflète upstream sans modification et est tenue à jour avec **Sync fork** de GitHub.
- La version d'Ultrahand ne change pas : le menu s'identifie toujours comme Ultrahand 2.6.4.

Pour tout le reste concernant Ultrahand (fonctionnalités, paquets, configuration, thèmes), consultez le [README d'upstream](https://github.com/ppkantorski/Ultrahand-Overlay#readme).

---

## Changements par rapport à upstream

Base : tag upstream `v2.6.4` (commit `06b2ca3e`). La branche `rachosol/parental-lock` ajoute cinq commits :

| Commit | Changement |
|---|---|
| `c6ed19ec` | Fait pointer le sous-module `lib/libultrahand` vers [rachosol/libultrahand](https://github.com/rachosol/libultrahand) et ajoute le workflow de CI |
| `519bc701` | La CI utilise les portlibs de l'image `devkitpro/devkita64` (`pkg.devkitpro.org` répond 403 à GitHub Actions) |
| `5acd12de` | La CI compile libnx (première tentative, remplacée par `7a46bca9`) |
| `6ac5fc63` | Sous-module fixé sur libultrahand `ca294e0` |
| `7a46bca9` | La CI compile le fork de libnx de l'auteur d'Ultrahand (`ppkantorski/libnx` `b5e84ea`) |

Fichiers modifiés (`git diff v2.6.4..rachosol/parental-lock`) :

- `.gitmodules` — URL du sous-module `https://github.com/ppkantorski/libultrahand` → `https://github.com/rachosol/libultrahand`.
- `lib/libultrahand` — commit du sous-module `f407bac` (libultrahand d'Ultrahand 2.6.4) → `ca294e0` (même base + la demande de verrouillage parental).
- `.github/workflows/build-parental-lock.yml` — nouveau workflow qui compile `ovlmenu.ovl`.

Aucun fichier sous `source/` n'est modifié. Le comportement provient entièrement du fork de libultrahand (`libtesla/include/tesla.hpp`) : toutes les 500 ms, le menu vérifie la présence de `sdmc:/config/parental_control/lock.request`. Lorsque le sysmodule de NSPC le crée, le menu le supprime et ouvre `sdmc:/switch/.overlays/parental_control.ovl` avec les arguments `--lock --direct`, comme un nouveau combo de lancement. Les détails se trouvent dans le [fork de libultrahand](https://github.com/rachosol/libultrahand/tree/rachosol/parental-lock).

---

## Téléchargement et installation

Ce fork n'a pas de releases propres. Le `ovlmenu.ovl` compilé est distribué comme asset de la release de NS Parental Control [**v2.6.1-rs3**](https://github.com/rachosol/NSParentalControl/releases/tag/v2.6.1-rs3).

1. Téléchargez `ovlmenu.ovl` depuis cette release et vérifiez-le avec le `SHA256SUMS` de la release.
2. Copiez-le dans `/switch/.overlays/ovlmenu.ovl` sur la carte SD, en remplaçant le menu d'origine d'Ultrahand.
3. Installez NS Parental Control v2.6.1-rs3 comme indiqué dans son README.

> [!WARNING]
> N'utilisez **pas** l'option intégrée **Update Ultrahand**. Elle réinstalle le menu d'origine : tout le reste continue de fonctionner, mais l'écran de verrouillage de NSPC disparaît. Pour le récupérer, copiez à nouveau ce `ovlmenu.ovl`.

> [!IMPORTANT]
> Masquez les overlays **sys-clk** et **sys-patch** dans Ultrahand (`hide=true` pour chacun dans `config/ultrahand/overlays.ini`). Tant que l'un d'eux est ouvert, la demande de verrouillage n'est pas traitée.

---

## Testé avec

| Composant | Version |
|---|---|
| Atmosphère | 1.10.1 |
| Firmware | 21.1.0 (emuMMC) |
| NS Parental Control | 2.6.1-rs3 |
| Ultrahand (ce fork) | 2.6.4 + libultrahand `ca294e0` |

---

## Compiler depuis les sources

Compilez la branche `rachosol/parental-lock` avec son sous-module :

```sh
git clone --recurse-submodules -b rachosol/parental-lock https://github.com/rachosol/Ultrahand-Overlay.git
cd Ultrahand-Overlay
```

Ultrahand 2.6.4 doit être compilé avec le **fork de libnx de l'auteur d'Ultrahand**, [`ppkantorski/libnx`](https://github.com/ppkantorski/libnx) au commit `b5e84ea076bd9388c2b21624ac5126c6f99b2d48` :

- la libnx de `devkitpro/devkita64:latest` est trop ancienne (il lui manque `ommInitialize`) ;
- la branche `master` de switchbrew libnx a renommé `BtmConnectedDeviceV13`, et la v4.12.0 n'a pas l'ancien `NacpStruct.lang_data`.

```sh
git clone --filter=blob:none https://github.com/ppkantorski/libnx.git /tmp/libnx
git -C /tmp/libnx checkout b5e84ea076bd9388c2b21624ac5126c6f99b2d48
make -C /tmp/libnx/nx -j"$(nproc)"
make -C /tmp/libnx/nx install
make -j"$(nproc)"
```

Le résultat est `ovlmenu.ovl` à la racine du dépôt. Le menu a aussi besoin des portlibs `switch-curl`, `switch-zlib`, `switch-mbedtls` et minizip, que l'image devkita64 fournit déjà.

**CI :** [`.github/workflows/build-parental-lock.yml`](https://github.com/rachosol/Ultrahand-Overlay/blob/rachosol/parental-lock/.github/workflows/build-parental-lock.yml) s'exécute à chaque push sur les branches `rachosol/**` et sur déclenchement manuel. Il compile dans `devkitpro/devkita64:latest`, installe le fork de libnx ci-dessus, lance `make`, affiche `sha256sum ovlmenu.ovl` et publie l'artefact `ovlmenu-parental-lock`.

---

## Rester synchronisé avec upstream

- `main` reflète upstream : mettez-la à jour avec **Sync fork** sur GitHub. Ne commitez jamais sur `main`.
- Quand upstream publie un nouveau tag, rebasez ou recréez `rachosol/parental-lock` dessus, avec une branche `rachosol/parental-lock` correspondante dans le fork de libultrahand, et fixez le sous-module sur le nouveau commit.
- Après un test sur console, mettez à jour les références dans NS Parental Control (asset de la release, `SHA256SUMS`, « Tested with » dans son README).

La procédure complète se trouve dans [MAINTAINING.md](../MAINTAINING.md).

---

## Auteur et licence

Fork maintenu par **Ramiro Choperena** — [github.com/rachosol](https://github.com/rachosol)

Projet original de [ppkantorski](https://github.com/ppkantorski) — [Ultrahand-Overlay](https://github.com/ppkantorski/Ultrahand-Overlay).

Sous licence [GPLv2](../../LICENSE), comme upstream ; la bibliothèque `libultra` incluse dans libultrahand est sous [CC-BY-4.0](../../SUB_LICENSE).
