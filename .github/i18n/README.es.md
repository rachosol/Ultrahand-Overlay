<div align="center">

<img src="../logo.png" alt="Ultrahand Overlay logo" width="96">

# Ultrahand Overlay — rachosol fork

**Ultrahand 2.6.4 con la solicitud de bloqueo parental que permite a NS Parental Control mostrar su pantalla de bloqueo a pantalla completa.**

[![Platform](https://img.shields.io/badge/Platform-Nintendo%20Switch-E60012?style=for-the-badge&logo=nintendoswitch&logoColor=white)](https://www.nintendo.com/switch/)
[![Upstream](https://img.shields.io/badge/Upstream-ppkantorski%2FUltrahand--Overlay-181717?style=for-the-badge&logo=github)](https://github.com/ppkantorski/Ultrahand-Overlay)
[![Based on](https://img.shields.io/badge/Based%20on-v2.6.4-blue?style=for-the-badge)](https://github.com/ppkantorski/Ultrahand-Overlay/releases/tag/v2.6.4)
[![Firmware](https://img.shields.io/badge/Firmware-21.1.0-brightgreen?style=for-the-badge)](#probado-con)
[![License](https://img.shields.io/badge/License-GPL--2.0-189c11?style=for-the-badge)](../../LICENSE)
[![Build](https://img.shields.io/github/actions/workflow/status/rachosol/Ultrahand-Overlay/build-parental-lock.yml?branch=rachosol%2Fparental-lock&style=for-the-badge&label=Build)](https://github.com/rachosol/Ultrahand-Overlay/actions/workflows/build-parental-lock.yml)

<p><a href="../README.md">English</a> · <strong>Español</strong> · <a href="README.pt.md">Português</a> · <a href="README.fr.md">Français</a> · <a href="README.de.md">Deutsch</a> · <a href="README.it.md">Italiano</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.ru.md">Русский</a></p>

</div>

---

## Acerca de este fork

Este fork existe con un solo propósito: permitir que [NS Parental Control](https://github.com/rachosol/NSParentalControl) (NSPC) muestre una pantalla de bloqueo a pantalla completa a través del menú de Ultrahand cuando se acaba el tiempo de juego.

- Todo el trabajo del fork vive en la rama [`rachosol/parental-lock`](https://github.com/rachosol/Ultrahand-Overlay/tree/rachosol/parental-lock).
- `main` refleja upstream sin cambios y se mantiene al día con **Sync fork** de GitHub.
- La versión de Ultrahand no cambia: el menú sigue identificándose como Ultrahand 2.6.4.

Para todo lo demás sobre Ultrahand (funciones, paquetes, configuración, temas), consulta el [README de upstream](https://github.com/ppkantorski/Ultrahand-Overlay#readme).

---

## Cambios respecto a upstream

Base: etiqueta de upstream `v2.6.4` (commit `06b2ca3e`). La rama `rachosol/parental-lock` añade cinco commits:

| Commit | Cambio |
|---|---|
| `c6ed19ec` | Apunta el submódulo `lib/libultrahand` a [rachosol/libultrahand](https://github.com/rachosol/libultrahand) y añade el workflow de CI |
| `519bc701` | La CI usa las portlibs de la imagen `devkitpro/devkita64` (`pkg.devkitpro.org` responde 403 a GitHub Actions) |
| `5acd12de` | La CI compila libnx (primer intento, reemplazado por `7a46bca9`) |
| `6ac5fc63` | Submódulo fijado a libultrahand `ca294e0` |
| `7a46bca9` | La CI compila el fork de libnx del autor de Ultrahand (`ppkantorski/libnx` `b5e84ea`) |

Archivos modificados (`git diff v2.6.4..rachosol/parental-lock`):

- `.gitmodules` — URL del submódulo `https://github.com/ppkantorski/libultrahand` → `https://github.com/rachosol/libultrahand`.
- `lib/libultrahand` — commit del submódulo `f407bac` (libultrahand de Ultrahand 2.6.4) → `ca294e0` (misma base + la solicitud de bloqueo parental).
- `.github/workflows/build-parental-lock.yml` — workflow nuevo que compila `ovlmenu.ovl`.

No cambia ningún archivo de `source/`. El comportamiento viene por completo del fork de libultrahand (`libtesla/include/tesla.hpp`): cada 500 ms el menú comprueba si existe `sdmc:/config/parental_control/lock.request`. Cuando el sysmodule de NSPC lo crea, el menú lo borra y abre `sdmc:/switch/.overlays/parental_control.ovl` con los argumentos `--lock --direct`, como si fuera un combo de lanzamiento nuevo. Los detalles están en el [fork de libultrahand](https://github.com/rachosol/libultrahand/tree/rachosol/parental-lock).

---

## Descarga e instalación

Este fork no tiene releases propias. El `ovlmenu.ovl` compilado se distribuye como asset de la release de NS Parental Control [**v2.6.1-rs3**](https://github.com/rachosol/NSParentalControl/releases/tag/v2.6.1-rs3).

1. Descarga `ovlmenu.ovl` de esa release y compruébalo contra el `SHA256SUMS` de la release.
2. Cópialo a `/switch/.overlays/ovlmenu.ovl` en la tarjeta SD, reemplazando el menú original de Ultrahand.
3. Instala NS Parental Control v2.6.1-rs3 como indica su README.

> [!WARNING]
> **No** uses la opción integrada **Update Ultrahand**. Reinstala el menú original: todo lo demás sigue funcionando, pero la pantalla de bloqueo de NSPC desaparece. Para recuperarla, vuelve a copiar este `ovlmenu.ovl`.

> [!IMPORTANT]
> Oculta los overlays **sys-clk** y **sys-patch** en Ultrahand (`hide=true` para cada uno en `config/ultrahand/overlays.ini`). Mientras uno de ellos está abierto, la solicitud de bloqueo no se atiende.

---

## Probado con

| Componente | Versión |
|---|---|
| Atmosphère | 1.10.1 |
| Firmware | 21.1.0 (emuMMC) |
| NS Parental Control | 2.6.1-rs3 |
| Ultrahand (este fork) | 2.6.4 + libultrahand `ca294e0` |

---

## Compilar desde el código fuente

Compila la rama `rachosol/parental-lock` con su submódulo:

```sh
git clone --recurse-submodules -b rachosol/parental-lock https://github.com/rachosol/Ultrahand-Overlay.git
cd Ultrahand-Overlay
```

Ultrahand 2.6.4 debe compilarse con el **fork de libnx del autor de Ultrahand**, [`ppkantorski/libnx`](https://github.com/ppkantorski/libnx) en el commit `b5e84ea076bd9388c2b21624ac5126c6f99b2d48`:

- la libnx de `devkitpro/devkita64:latest` es demasiado antigua (le falta `ommInitialize`);
- la rama `master` de switchbrew libnx renombró `BtmConnectedDeviceV13`, y la v4.12.0 no tiene el antiguo `NacpStruct.lang_data`.

```sh
git clone --filter=blob:none https://github.com/ppkantorski/libnx.git /tmp/libnx
git -C /tmp/libnx checkout b5e84ea076bd9388c2b21624ac5126c6f99b2d48
make -C /tmp/libnx/nx -j"$(nproc)"
make -C /tmp/libnx/nx install
make -j"$(nproc)"
```

El resultado es `ovlmenu.ovl` en la raíz del repositorio. El menú también necesita las portlibs `switch-curl`, `switch-zlib`, `switch-mbedtls` y minizip, que la imagen devkita64 ya incluye.

**CI:** [`.github/workflows/build-parental-lock.yml`](https://github.com/rachosol/Ultrahand-Overlay/blob/rachosol/parental-lock/.github/workflows/build-parental-lock.yml) se ejecuta en cada push a ramas `rachosol/**` y de forma manual. Compila dentro de `devkitpro/devkita64:latest`, instala el fork de libnx indicado arriba, ejecuta `make`, imprime `sha256sum ovlmenu.ovl` y sube el artefacto `ovlmenu-parental-lock`.

---

## Mantenerse al día con upstream

- `main` refleja upstream: actualízala con **Sync fork** en GitHub. Nunca hagas commits en `main`.
- Cuando upstream publique una etiqueta nueva, haz rebase de `rachosol/parental-lock` sobre ella o recréala, junto con una rama `rachosol/parental-lock` equivalente en el fork de libultrahand, y fija el submódulo al commit nuevo.
- Tras probar en una consola, actualiza las referencias en NS Parental Control (asset de la release, `SHA256SUMS`, "Tested with" en su README).

El procedimiento completo está en [MAINTAINING.md](../MAINTAINING.md).

---

## Autor y licencia

Fork mantenido por **Ramiro Choperena** — [github.com/rachosol](https://github.com/rachosol)

Proyecto original de [ppkantorski](https://github.com/ppkantorski) — [Ultrahand-Overlay](https://github.com/ppkantorski/Ultrahand-Overlay).

Licenciado bajo [GPLv2](../../LICENSE), igual que upstream; la biblioteca `libultra` dentro de libultrahand está bajo [CC-BY-4.0](../../SUB_LICENSE).
