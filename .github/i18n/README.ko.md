<div align="center">

<img src="../logo.png" alt="Ultrahand Overlay 로고" width="96">

# Ultrahand Overlay — rachosol fork

**NS Parental Control가 전체 화면 잠금 화면을 표시할 수 있도록 하는 자녀 보호 잠금 요청이 추가된 Ultrahand 2.6.4.**

[![Platform](https://img.shields.io/badge/Platform-Nintendo%20Switch-E60012?style=for-the-badge&logo=nintendoswitch&logoColor=white)](https://www.nintendo.com/switch/)
[![Upstream](https://img.shields.io/badge/Upstream-ppkantorski%2FUltrahand--Overlay-181717?style=for-the-badge&logo=github)](https://github.com/ppkantorski/Ultrahand-Overlay)
[![Based on](https://img.shields.io/badge/Based%20on-v2.6.4-blue?style=for-the-badge)](https://github.com/ppkantorski/Ultrahand-Overlay/releases/tag/v2.6.4)
[![Firmware](https://img.shields.io/badge/Firmware-21.1.0-brightgreen?style=for-the-badge)](#테스트-환경)
[![License](https://img.shields.io/badge/License-GPL--2.0-189c11?style=for-the-badge)](../../LICENSE)
[![Build](https://img.shields.io/github/actions/workflow/status/rachosol/Ultrahand-Overlay/build-parental-lock.yml?branch=rachosol%2Fparental-lock&style=for-the-badge&label=Build)](https://github.com/rachosol/Ultrahand-Overlay/actions/workflows/build-parental-lock.yml)

<p><a href="../README.md">English</a> · <a href="README.es.md">Español</a> · <a href="README.pt.md">Português</a> · <a href="README.fr.md">Français</a> · <a href="README.de.md">Deutsch</a> · <a href="README.it.md">Italiano</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.ja.md">日本語</a> · <strong>한국어</strong> · <a href="README.ru.md">Русский</a></p>

</div>

---

## 이 포크에 대하여

이 포크의 목적은 단 하나입니다. 플레이 시간이 끝났을 때 [NS Parental Control](https://github.com/rachosol/NSParentalControl)(NSPC)이 Ultrahand 메뉴를 통해 전체 화면 잠금 화면을 표시할 수 있게 하는 것입니다.

- 포크의 모든 작업은 브랜치 [`rachosol/parental-lock`](https://github.com/rachosol/Ultrahand-Overlay/tree/rachosol/parental-lock)에 있습니다.
- `main`은 업스트림을 변경 없이 그대로 미러링하며, GitHub의 **Sync fork**로 동기화합니다.
- Ultrahand 버전은 바뀌지 않습니다. 메뉴는 여전히 Ultrahand 2.6.4로 표시됩니다.

Ultrahand의 그 밖의 내용(기능, 패키지, 설정, 테마)은 [업스트림 README](https://github.com/ppkantorski/Ultrahand-Overlay#readme)를 참고하세요.

---

## 업스트림 대비 변경 사항

기준: 업스트림 태그 `v2.6.4`(commit `06b2ca3e`). 브랜치 `rachosol/parental-lock`은 커밋 다섯 개를 추가합니다.

| Commit | 변경 내용 |
|---|---|
| `c6ed19ec` | 서브모듈 `lib/libultrahand`가 [rachosol/libultrahand](https://github.com/rachosol/libultrahand)를 가리키도록 하고 CI 워크플로를 추가 |
| `519bc701` | CI가 `devkitpro/devkita64` 이미지의 portlibs를 사용(`pkg.devkitpro.org`가 GitHub Actions에 403을 반환) |
| `5acd12de` | CI가 libnx를 빌드(첫 시도, `7a46bca9`로 대체됨) |
| `6ac5fc63` | 서브모듈을 libultrahand `ca294e0`에 고정 |
| `7a46bca9` | CI가 Ultrahand 작성자의 libnx 포크(`ppkantorski/libnx` `b5e84ea`)를 빌드 |

변경된 파일(`git diff v2.6.4..rachosol/parental-lock`):

- `.gitmodules` — 서브모듈 URL `https://github.com/ppkantorski/libultrahand` → `https://github.com/rachosol/libultrahand`.
- `lib/libultrahand` — 서브모듈 커밋 `f407bac`(Ultrahand 2.6.4의 libultrahand) → `ca294e0`(같은 기준 + 자녀 보호 잠금 요청).
- `.github/workflows/build-parental-lock.yml` — `ovlmenu.ovl`을 빌드하는 새 워크플로.

`source/` 아래의 파일은 하나도 변경되지 않았습니다. 동작은 전적으로 libultrahand 포크(`libtesla/include/tesla.hpp`)에서 나옵니다. 메뉴는 500 ms마다 `sdmc:/config/parental_control/lock.request`가 있는지 확인합니다. NSPC sysmodule이 이 파일을 만들면 메뉴는 파일을 삭제하고, 새로 실행 콤보를 누른 것처럼 인수 `--lock --direct`로 `sdmc:/switch/.overlays/parental_control.ovl`을 엽니다. 자세한 내용은 [libultrahand 포크](https://github.com/rachosol/libultrahand/tree/rachosol/parental-lock)를 참고하세요.

---

## 다운로드 및 설치

이 포크에는 자체 릴리스가 없습니다. 빌드된 `ovlmenu.ovl`은 NS Parental Control 릴리스 [**v2.6.1-rs3**](https://github.com/rachosol/NSParentalControl/releases/tag/v2.6.1-rs3)의 에셋으로 배포됩니다.

1. 해당 릴리스에서 `ovlmenu.ovl`을 내려받고 릴리스의 `SHA256SUMS`로 검증합니다.
2. SD 카드의 `/switch/.overlays/ovlmenu.ovl`에 복사해 원래 Ultrahand 메뉴를 교체합니다.
3. NS Parental Control v2.6.1-rs3를 해당 README의 안내대로 설치합니다.

> [!WARNING]
> Ultrahand에 내장된 **Update Ultrahand**를 사용하지 **마세요**. 원래 메뉴가 다시 설치됩니다. 다른 기능은 모두 계속 작동하지만 NSPC 잠금 화면이 사라집니다. 복구하려면 이 `ovlmenu.ovl`을 다시 복사하세요.

> [!IMPORTANT]
> Ultrahand에서 **sys-clk**와 **sys-patch** 오버레이를 숨기세요(`config/ultrahand/overlays.ini`에서 각각 `hide=true`). 둘 중 하나라도 열려 있는 동안에는 잠금 요청이 처리되지 않습니다.

---

## 테스트 환경

| 구성 요소 | 버전 |
|---|---|
| Atmosphère | 1.10.1 |
| Firmware | 21.1.0 (emuMMC) |
| NS Parental Control | 2.6.1-rs3 |
| Ultrahand(이 포크) | 2.6.4 + libultrahand `ca294e0` |

---

## 소스에서 빌드

브랜치 `rachosol/parental-lock`을 서브모듈과 함께 빌드합니다.

```sh
git clone --recurse-submodules -b rachosol/parental-lock https://github.com/rachosol/Ultrahand-Overlay.git
cd Ultrahand-Overlay
```

Ultrahand 2.6.4는 **Ultrahand 작성자의 libnx 포크**인 [`ppkantorski/libnx`](https://github.com/ppkantorski/libnx)의 커밋 `b5e84ea076bd9388c2b21624ac5126c6f99b2d48`로 빌드해야 합니다.

- `devkitpro/devkita64:latest`의 libnx는 너무 오래되었습니다(`ommInitialize`가 없음).
- switchbrew libnx `master`는 `BtmConnectedDeviceV13`의 이름을 바꿨고, v4.12.0에는 예전 `NacpStruct.lang_data`가 없습니다.

```sh
git clone --filter=blob:none https://github.com/ppkantorski/libnx.git /tmp/libnx
git -C /tmp/libnx checkout b5e84ea076bd9388c2b21624ac5126c6f99b2d48
make -C /tmp/libnx/nx -j"$(nproc)"
make -C /tmp/libnx/nx install
make -j"$(nproc)"
```

결과물은 저장소 루트의 `ovlmenu.ovl`입니다. 메뉴에는 portlibs `switch-curl`, `switch-zlib`, `switch-mbedtls`와 minizip도 필요하며, devkita64 이미지에 이미 포함되어 있습니다.

**CI:** [`.github/workflows/build-parental-lock.yml`](https://github.com/rachosol/Ultrahand-Overlay/blob/rachosol/parental-lock/.github/workflows/build-parental-lock.yml)은 `rachosol/**` 브랜치에 push할 때마다, 그리고 수동 실행 시 동작합니다. `devkitpro/devkita64:latest` 안에서 빌드하고, 위의 libnx 포크를 설치한 뒤 `make`를 실행하고, `sha256sum ovlmenu.ovl`을 출력하며 아티팩트 `ovlmenu-parental-lock`을 업로드합니다.

---

## 업스트림과 동기화 유지

- `main`은 업스트림의 미러입니다. GitHub의 **Sync fork**로 업데이트하세요. `main`에는 절대 커밋하지 마세요.
- 업스트림이 새 태그를 게시하면 `rachosol/parental-lock`을 그 위로 rebase하거나 다시 만들고, libultrahand 포크에도 대응하는 `rachosol/parental-lock` 브랜치를 함께 준비한 뒤 서브모듈을 새 커밋에 고정합니다.
- 실제 콘솔에서 테스트한 후 NS Parental Control의 참조(릴리스 에셋, `SHA256SUMS`, README의 "Tested with")를 업데이트합니다.

전체 절차는 [MAINTAINING.md](../MAINTAINING.md)에 있습니다.

---

## 작성자 및 라이선스

포크 관리자: **Ramiro Choperena** — [github.com/rachosol](https://github.com/rachosol)

원본 프로젝트: [ppkantorski](https://github.com/ppkantorski) — [Ultrahand-Overlay](https://github.com/ppkantorski/Ultrahand-Overlay).

업스트림과 마찬가지로 [GPLv2](../../LICENSE) 라이선스를 따릅니다. libultrahand에 포함된 `libultra` 라이브러리는 [CC-BY-4.0](../../SUB_LICENSE) 라이선스입니다.
