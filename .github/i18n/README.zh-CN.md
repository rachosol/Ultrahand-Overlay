<div align="center">

<img src="../logo.png" alt="Ultrahand Overlay 标志" width="96">

# Ultrahand Overlay — rachosol fork

**Ultrahand 2.6.4，加入家长锁定请求，使 NS Parental Control 能够显示其全屏锁定界面。**

[![Platform](https://img.shields.io/badge/Platform-Nintendo%20Switch-E60012?style=for-the-badge&logo=nintendoswitch&logoColor=white)](https://www.nintendo.com/switch/)
[![Upstream](https://img.shields.io/badge/Upstream-ppkantorski%2FUltrahand--Overlay-181717?style=for-the-badge&logo=github)](https://github.com/ppkantorski/Ultrahand-Overlay)
[![Based on](https://img.shields.io/badge/Based%20on-v2.6.4-blue?style=for-the-badge)](https://github.com/ppkantorski/Ultrahand-Overlay/releases/tag/v2.6.4)
[![Firmware](https://img.shields.io/badge/Firmware-21.1.0-brightgreen?style=for-the-badge)](#测试环境)
[![License](https://img.shields.io/badge/License-GPL--2.0-189c11?style=for-the-badge)](../../LICENSE)
[![Build](https://img.shields.io/github/actions/workflow/status/rachosol/Ultrahand-Overlay/build-parental-lock.yml?branch=rachosol%2Fparental-lock&style=for-the-badge&label=Build)](https://github.com/rachosol/Ultrahand-Overlay/actions/workflows/build-parental-lock.yml)

<p><a href="../README.md">English</a> · <a href="README.es.md">Español</a> · <a href="README.pt.md">Português</a> · <a href="README.fr.md">Français</a> · <a href="README.de.md">Deutsch</a> · <a href="README.it.md">Italiano</a> · <strong>简体中文</strong> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.ru.md">Русский</a></p>

</div>

---

## 关于此 fork

此 fork 只有一个目的：在游戏时间用尽时，让 [NS Parental Control](https://github.com/rachosol/NSParentalControl)（NSPC）能够通过 Ultrahand 菜单显示全屏锁定界面。

- fork 的全部工作都在分支 [`rachosol/parental-lock`](https://github.com/rachosol/Ultrahand-Overlay/tree/rachosol/parental-lock) 上。
- `main` 原样镜像上游，并通过 GitHub 的 **Sync fork** 保持同步。
- Ultrahand 的版本号不变：菜单仍显示为 Ultrahand 2.6.4。

关于 Ultrahand 的其他内容（功能、软件包、配置、主题），请阅读[上游 README](https://github.com/ppkantorski/Ultrahand-Overlay#readme)。

---

## 相对于上游的更改

基线：上游标签 `v2.6.4`（commit `06b2ca3e`）。分支 `rachosol/parental-lock` 新增五个 commit：

| Commit | 更改 |
|---|---|
| `c6ed19ec` | 将子模块 `lib/libultrahand` 指向 [rachosol/libultrahand](https://github.com/rachosol/libultrahand)，并添加 CI 工作流 |
| `519bc701` | CI 使用 `devkitpro/devkita64` 镜像中的 portlibs（`pkg.devkitpro.org` 对 GitHub Actions 返回 403） |
| `5acd12de` | CI 编译 libnx（首次尝试，已被 `7a46bca9` 取代） |
| `6ac5fc63` | 子模块固定到 libultrahand `ca294e0` |
| `7a46bca9` | CI 编译 Ultrahand 作者的 libnx fork（`ppkantorski/libnx` `b5e84ea`） |

修改的文件（`git diff v2.6.4..rachosol/parental-lock`）：

- `.gitmodules` — 子模块 URL `https://github.com/ppkantorski/libultrahand` → `https://github.com/rachosol/libultrahand`。
- `lib/libultrahand` — 子模块 commit `f407bac`（Ultrahand 2.6.4 使用的 libultrahand）→ `ca294e0`（相同基线 + 家长锁定请求）。
- `.github/workflows/build-parental-lock.yml` — 新增的工作流，用于编译 `ovlmenu.ovl`。

`source/` 下没有任何文件被修改。该行为完全来自 libultrahand fork（`libtesla/include/tesla.hpp`）：菜单每 500 ms 检查一次 `sdmc:/config/parental_control/lock.request` 是否存在。当 NSPC 的 sysmodule 创建该文件时，菜单会删除它，并以参数 `--lock --direct` 打开 `sdmc:/switch/.overlays/parental_control.ovl`，就像一次新的启动组合键操作。详情见 [libultrahand fork](https://github.com/rachosol/libultrahand/tree/rachosol/parental-lock)。

---

## 下载与安装

此 fork 没有自己的 release。编译好的 `ovlmenu.ovl` 作为 NS Parental Control release [**v2.6.1-rs3**](https://github.com/rachosol/NSParentalControl/releases/tag/v2.6.1-rs3) 的附件分发。

1. 从该 release 下载 `ovlmenu.ovl`，并用 release 中的 `SHA256SUMS` 校验。
2. 将其复制到 SD 卡上的 `/switch/.overlays/ovlmenu.ovl`，替换原版 Ultrahand 菜单。
3. 按照 NS Parental Control v2.6.1-rs3 的 README 安装它。

> [!WARNING]
> **不要**使用 Ultrahand 内置的 **Update Ultrahand**。它会重新安装原版菜单：其他功能照常工作，但 NSPC 的锁定界面会消失。要恢复，请重新复制这个 `ovlmenu.ovl`。

> [!IMPORTANT]
> 在 Ultrahand 中隐藏 **sys-clk** 和 **sys-patch** overlay（在 `config/ultrahand/overlays.ini` 中为每一项设置 `hide=true`）。只要其中任意一个处于打开状态，锁定请求就不会被处理。

---

## 测试环境

| 组件 | 版本 |
|---|---|
| Atmosphère | 1.10.1 |
| Firmware | 21.1.0 (emuMMC) |
| NS Parental Control | 2.6.1-rs3 |
| Ultrahand（此 fork） | 2.6.4 + libultrahand `ca294e0` |

---

## 从源码构建

连同子模块一起构建分支 `rachosol/parental-lock`：

```sh
git clone --recurse-submodules -b rachosol/parental-lock https://github.com/rachosol/Ultrahand-Overlay.git
cd Ultrahand-Overlay
```

Ultrahand 2.6.4 必须使用 **Ultrahand 作者的 libnx fork** 构建，即 [`ppkantorski/libnx`](https://github.com/ppkantorski/libnx) 的 commit `b5e84ea076bd9388c2b21624ac5126c6f99b2d48`：

- `devkitpro/devkita64:latest` 中的 libnx 太旧（缺少 `ommInitialize`）；
- switchbrew libnx 的 `master` 重命名了 `BtmConnectedDeviceV13`，而 v4.12.0 缺少旧的 `NacpStruct.lang_data`。

```sh
git clone --filter=blob:none https://github.com/ppkantorski/libnx.git /tmp/libnx
git -C /tmp/libnx checkout b5e84ea076bd9388c2b21624ac5126c6f99b2d48
make -C /tmp/libnx/nx -j"$(nproc)"
make -C /tmp/libnx/nx install
make -j"$(nproc)"
```

构建结果是仓库根目录下的 `ovlmenu.ovl`。菜单还需要 portlibs `switch-curl`、`switch-zlib`、`switch-mbedtls` 和 minizip，devkita64 镜像已自带这些库。

**CI：** [`.github/workflows/build-parental-lock.yml`](https://github.com/rachosol/Ultrahand-Overlay/blob/rachosol/parental-lock/.github/workflows/build-parental-lock.yml) 在每次推送到 `rachosol/**` 分支时以及手动触发时运行。它在 `devkitpro/devkita64:latest` 中构建，安装上述 libnx fork，运行 `make`，输出 `sha256sum ovlmenu.ovl`，并上传构建产物 `ovlmenu-parental-lock`。

---

## 与上游保持同步

- `main` 镜像上游：在 GitHub 上用 **Sync fork** 更新它。切勿向 `main` 提交。
- 上游发布新标签时，将 `rachosol/parental-lock` rebase 到该标签上或重新创建，同时在 libultrahand fork 中准备对应的 `rachosol/parental-lock` 分支，并将子模块固定到新的 commit。
- 在主机上测试后，更新 NS Parental Control 中的引用（release 附件、`SHA256SUMS`、其 README 中的 "Tested with"）。

完整流程见 [MAINTAINING.md](../MAINTAINING.md)。

---

## 作者与许可证

Fork 维护者：**Ramiro Choperena** — [github.com/rachosol](https://github.com/rachosol)

原项目作者：[ppkantorski](https://github.com/ppkantorski) — [Ultrahand-Overlay](https://github.com/ppkantorski/Ultrahand-Overlay)。

与上游相同，采用 [GPLv2](../../LICENSE) 许可；libultrahand 中的 `libultra` 库采用 [CC-BY-4.0](../../SUB_LICENSE) 许可。
