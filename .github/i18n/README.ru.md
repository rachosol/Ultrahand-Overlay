<div align="center">

<img src="../logo.png" alt="Логотип Ultrahand Overlay" width="96">

# Ultrahand Overlay — rachosol fork

**Ultrahand 2.6.4 с запросом родительской блокировки, который позволяет NS Parental Control показывать полноэкранный экран блокировки.**

[![Platform](https://img.shields.io/badge/Platform-Nintendo%20Switch-E60012?style=for-the-badge&logo=nintendoswitch&logoColor=white)](https://www.nintendo.com/switch/)
[![Upstream](https://img.shields.io/badge/Upstream-ppkantorski%2FUltrahand--Overlay-181717?style=for-the-badge&logo=github)](https://github.com/ppkantorski/Ultrahand-Overlay)
[![Based on](https://img.shields.io/badge/Based%20on-v2.6.4-blue?style=for-the-badge)](https://github.com/ppkantorski/Ultrahand-Overlay/releases/tag/v2.6.4)
[![Firmware](https://img.shields.io/badge/Firmware-21.1.0-brightgreen?style=for-the-badge)](#протестировано-с)
[![License](https://img.shields.io/badge/License-GPL--2.0-189c11?style=for-the-badge)](../../LICENSE)
[![Build](https://img.shields.io/github/actions/workflow/status/rachosol/Ultrahand-Overlay/build-parental-lock.yml?branch=rachosol%2Fparental-lock&style=for-the-badge&label=Build)](https://github.com/rachosol/Ultrahand-Overlay/actions/workflows/build-parental-lock.yml)

<p><a href="../README.md">English</a> · <a href="README.es.md">Español</a> · <a href="README.pt.md">Português</a> · <a href="README.fr.md">Français</a> · <a href="README.de.md">Deutsch</a> · <a href="README.it.md">Italiano</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <strong>Русский</strong></p>

</div>

---

## Об этом форке

У этого форка одна задача: позволить [NS Parental Control](https://github.com/rachosol/NSParentalControl) (NSPC) показывать полноэкранный экран блокировки через меню Ultrahand, когда время игры закончилось.

- Вся работа форка находится в ветке [`rachosol/parental-lock`](https://github.com/rachosol/Ultrahand-Overlay/tree/rachosol/parental-lock).
- `main` зеркалирует upstream без изменений и синхронизируется через **Sync fork** на GitHub.
- Версия Ultrahand не меняется: меню по-прежнему представляется как Ultrahand 2.6.4.

Всё остальное об Ultrahand (возможности, пакеты, настройка, темы) описано в [README upstream](https://github.com/ppkantorski/Ultrahand-Overlay#readme).

---

## Изменения относительно upstream

База: тег upstream `v2.6.4` (коммит `06b2ca3e`). Ветка `rachosol/parental-lock` добавляет пять коммитов:

| Commit | Изменение |
|---|---|
| `c6ed19ec` | Направляет подмодуль `lib/libultrahand` на [rachosol/libultrahand](https://github.com/rachosol/libultrahand) и добавляет workflow CI |
| `519bc701` | CI использует portlibs из образа `devkitpro/devkita64` (`pkg.devkitpro.org` отвечает 403 для GitHub Actions) |
| `5acd12de` | CI собирает libnx (первая попытка, заменена коммитом `7a46bca9`) |
| `6ac5fc63` | Подмодуль закреплён на libultrahand `ca294e0` |
| `7a46bca9` | CI собирает форк libnx автора Ultrahand (`ppkantorski/libnx` `b5e84ea`) |

Изменённые файлы (`git diff v2.6.4..rachosol/parental-lock`):

- `.gitmodules` — URL подмодуля `https://github.com/ppkantorski/libultrahand` → `https://github.com/rachosol/libultrahand`.
- `lib/libultrahand` — коммит подмодуля `f407bac` (libultrahand из Ultrahand 2.6.4) → `ca294e0` (та же база + запрос родительской блокировки).
- `.github/workflows/build-parental-lock.yml` — новый workflow, собирающий `ovlmenu.ovl`.

Ни один файл в `source/` не изменён. Поведение целиком обеспечивает форк libultrahand (`libtesla/include/tesla.hpp`): каждые 500 мс меню проверяет наличие `sdmc:/config/parental_control/lock.request`. Когда sysmodule NSPC создаёт этот файл, меню удаляет его и открывает `sdmc:/switch/.overlays/parental_control.ovl` с аргументами `--lock --direct`, как при новом нажатии комбинации запуска. Подробности — в [форке libultrahand](https://github.com/rachosol/libultrahand/tree/rachosol/parental-lock).

---

## Загрузка и установка

У этого форка нет собственных релизов. Собранный `ovlmenu.ovl` распространяется как asset релиза NS Parental Control [**v2.6.1-rs3**](https://github.com/rachosol/NSParentalControl/releases/tag/v2.6.1-rs3).

1. Скачайте `ovlmenu.ovl` из этого релиза и проверьте его по `SHA256SUMS` релиза.
2. Скопируйте его в `/switch/.overlays/ovlmenu.ovl` на SD-карте, заменив исходное меню Ultrahand.
3. Установите NS Parental Control v2.6.1-rs3, как описано в его README.

> [!WARNING]
> **Не** используйте встроенную функцию **Update Ultrahand**. Она переустанавливает исходное меню: всё остальное продолжает работать, но экран блокировки NSPC пропадает. Чтобы вернуть его, снова скопируйте этот `ovlmenu.ovl`.

> [!IMPORTANT]
> Скройте оверлеи **sys-clk** и **sys-patch** в Ultrahand (`hide=true` для каждого в `config/ultrahand/overlays.ini`). Пока один из них открыт, запрос блокировки не обрабатывается.

---

## Протестировано с

| Компонент | Версия |
|---|---|
| Atmosphère | 1.10.1 |
| Firmware | 21.1.0 (emuMMC) |
| NS Parental Control | 2.6.1-rs3 |
| Ultrahand (этот форк) | 2.6.4 + libultrahand `ca294e0` |

---

## Сборка из исходников

Соберите ветку `rachosol/parental-lock` вместе с подмодулем:

```sh
git clone --recurse-submodules -b rachosol/parental-lock https://github.com/rachosol/Ultrahand-Overlay.git
cd Ultrahand-Overlay
```

Ultrahand 2.6.4 нужно собирать с **форком libnx автора Ultrahand**, [`ppkantorski/libnx`](https://github.com/ppkantorski/libnx) на коммите `b5e84ea076bd9388c2b21624ac5126c6f99b2d48`:

- libnx из `devkitpro/devkita64:latest` слишком старая (в ней нет `ommInitialize`);
- в `master` switchbrew libnx переименован `BtmConnectedDeviceV13`, а в v4.12.0 нет старого `NacpStruct.lang_data`.

```sh
git clone --filter=blob:none https://github.com/ppkantorski/libnx.git /tmp/libnx
git -C /tmp/libnx checkout b5e84ea076bd9388c2b21624ac5126c6f99b2d48
make -C /tmp/libnx/nx -j"$(nproc)"
make -C /tmp/libnx/nx install
make -j"$(nproc)"
```

Результат — `ovlmenu.ovl` в корне репозитория. Меню также нужны portlibs `switch-curl`, `switch-zlib`, `switch-mbedtls` и minizip, которые уже есть в образе devkita64.

**CI:** [`.github/workflows/build-parental-lock.yml`](https://github.com/rachosol/Ultrahand-Overlay/blob/rachosol/parental-lock/.github/workflows/build-parental-lock.yml) запускается при каждом push в ветки `rachosol/**` и вручную. Он собирает проект внутри `devkitpro/devkita64:latest`, устанавливает указанный выше форк libnx, выполняет `make`, выводит `sha256sum ovlmenu.ovl` и загружает артефакт `ovlmenu-parental-lock`.

---

## Синхронизация с upstream

- `main` зеркалирует upstream: обновляйте её через **Sync fork** на GitHub. Никогда не коммитьте в `main`.
- Когда upstream публикует новый тег, сделайте rebase `rachosol/parental-lock` на него или создайте ветку заново, вместе с соответствующей веткой `rachosol/parental-lock` в форке libultrahand, и закрепите подмодуль на новом коммите.
- После проверки на консоли обновите ссылки в NS Parental Control (asset релиза, `SHA256SUMS`, «Tested with» в его README).

Полная процедура описана в [MAINTAINING.md](../MAINTAINING.md).

---

## Автор и лицензия

Форк поддерживает **Ramiro Choperena** — [github.com/rachosol](https://github.com/rachosol)

Оригинальный проект — [ppkantorski](https://github.com/ppkantorski) — [Ultrahand-Overlay](https://github.com/ppkantorski/Ultrahand-Overlay).

Распространяется по лицензии [GPLv2](../../LICENSE), как и upstream; библиотека `libultra` внутри libultrahand — под [CC-BY-4.0](../../SUB_LICENSE).
