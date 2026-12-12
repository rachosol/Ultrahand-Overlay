<div align="center">

<img src="../logo.png" alt="Ultrahand Overlay のロゴ" width="96">

# Ultrahand Overlay — rachosol fork

**NS Parental Control が全画面のロック画面を表示できるようにする、ペアレンタルロック要求を追加した Ultrahand 2.6.4。**

[![Platform](https://img.shields.io/badge/Platform-Nintendo%20Switch-E60012?style=for-the-badge&logo=nintendoswitch&logoColor=white)](https://www.nintendo.com/switch/)
[![Upstream](https://img.shields.io/badge/Upstream-ppkantorski%2FUltrahand--Overlay-181717?style=for-the-badge&logo=github)](https://github.com/ppkantorski/Ultrahand-Overlay)
[![Based on](https://img.shields.io/badge/Based%20on-v2.6.4-blue?style=for-the-badge)](https://github.com/ppkantorski/Ultrahand-Overlay/releases/tag/v2.6.4)
[![Firmware](https://img.shields.io/badge/Firmware-21.1.0-brightgreen?style=for-the-badge)](#動作確認環境)
[![License](https://img.shields.io/badge/License-GPL--2.0-189c11?style=for-the-badge)](../../LICENSE)
[![Build](https://img.shields.io/github/actions/workflow/status/rachosol/Ultrahand-Overlay/build-parental-lock.yml?branch=rachosol%2Fparental-lock&style=for-the-badge&label=Build)](https://github.com/rachosol/Ultrahand-Overlay/actions/workflows/build-parental-lock.yml)

<p><a href="../README.md">English</a> · <a href="README.es.md">Español</a> · <a href="README.pt.md">Português</a> · <a href="README.fr.md">Français</a> · <a href="README.de.md">Deutsch</a> · <a href="README.it.md">Italiano</a> · <a href="README.zh-CN.md">简体中文</a> · <strong>日本語</strong> · <a href="README.ko.md">한국어</a> · <a href="README.ru.md">Русский</a></p>

</div>

---

## このフォークについて

このフォークの目的はひとつだけです。プレイ時間が終了したときに、[NS Parental Control](https://github.com/rachosol/NSParentalControl)（NSPC）が Ultrahand メニューを通じて全画面のロック画面を表示できるようにすることです。

- フォークの作業はすべてブランチ [`rachosol/parental-lock`](https://github.com/rachosol/Ultrahand-Overlay/tree/rachosol/parental-lock) にあります。
- `main` は upstream をそのままミラーし、GitHub の **Sync fork** で同期しています。
- Ultrahand のバージョンは変わりません。メニューは引き続き Ultrahand 2.6.4 と表示されます。

Ultrahand のその他の情報（機能、パッケージ、設定、テーマ）については [upstream の README](https://github.com/ppkantorski/Ultrahand-Overlay#readme) を参照してください。

---

## upstream からの変更点

ベース：upstream のタグ `v2.6.4`（commit `06b2ca3e`）。ブランチ `rachosol/parental-lock` は 5 つのコミットを追加しています。

| Commit | 変更内容 |
|---|---|
| `c6ed19ec` | サブモジュール `lib/libultrahand` の参照先を [rachosol/libultrahand](https://github.com/rachosol/libultrahand) に変更し、CI ワークフローを追加 |
| `519bc701` | CI で `devkitpro/devkita64` イメージの portlibs を使用（`pkg.devkitpro.org` は GitHub Actions に 403 を返す） |
| `5acd12de` | CI で libnx をビルド（最初の試み。`7a46bca9` で置き換え） |
| `6ac5fc63` | サブモジュールを libultrahand `ca294e0` に固定 |
| `7a46bca9` | CI で Ultrahand 作者の libnx フォーク（`ppkantorski/libnx` `b5e84ea`）をビルド |

変更されたファイル（`git diff v2.6.4..rachosol/parental-lock`）：

- `.gitmodules` — サブモジュールの URL `https://github.com/ppkantorski/libultrahand` → `https://github.com/rachosol/libultrahand`。
- `lib/libultrahand` — サブモジュールのコミット `f407bac`（Ultrahand 2.6.4 の libultrahand）→ `ca294e0`（同じベース + ペアレンタルロック要求）。
- `.github/workflows/build-parental-lock.yml` — `ovlmenu.ovl` をビルドする新しいワークフロー。

`source/` 以下のファイルは一切変更していません。動作はすべて libultrahand フォーク（`libtesla/include/tesla.hpp`）によるものです。メニューは 500 ms ごとに `sdmc:/config/parental_control/lock.request` の有無を確認します。NSPC の sysmodule がこのファイルを作成すると、メニューはそれを削除し、新たに起動コンボを押したときと同じように、引数 `--lock --direct` で `sdmc:/switch/.overlays/parental_control.ovl` を開きます。詳細は [libultrahand フォーク](https://github.com/rachosol/libultrahand/tree/rachosol/parental-lock) を参照してください。

---

## ダウンロードとインストール

このフォークには独自のリリースはありません。ビルド済みの `ovlmenu.ovl` は、NS Parental Control のリリース [**v2.6.1-rs3**](https://github.com/rachosol/NSParentalControl/releases/tag/v2.6.1-rs3) のアセットとして配布しています。

1. そのリリースから `ovlmenu.ovl` をダウンロードし、リリースの `SHA256SUMS` で検証します。
2. SD カードの `/switch/.overlays/ovlmenu.ovl` にコピーし、元の Ultrahand メニューを置き換えます。
3. NS Parental Control v2.6.1-rs3 を、その README の手順どおりにインストールします。

> [!WARNING]
> Ultrahand に組み込まれている **Update Ultrahand** は使用**しないで**ください。元のメニューが再インストールされます。他の機能はすべて動作しますが、NSPC のロック画面が表示されなくなります。復旧するには、この `ovlmenu.ovl` を再度コピーしてください。

> [!IMPORTANT]
> Ultrahand で **sys-clk** と **sys-patch** のオーバーレイを非表示にしてください（`config/ultrahand/overlays.ini` でそれぞれ `hide=true`）。どちらかが開いている間は、ロック要求は処理されません。

---

## 動作確認環境

| コンポーネント | バージョン |
|---|---|
| Atmosphère | 1.10.1 |
| Firmware | 21.1.0 (emuMMC) |
| NS Parental Control | 2.6.1-rs3 |
| Ultrahand（このフォーク） | 2.6.4 + libultrahand `ca294e0` |

---

## ソースからのビルド

ブランチ `rachosol/parental-lock` をサブモジュールごとビルドします。

```sh
git clone --recurse-submodules -b rachosol/parental-lock https://github.com/rachosol/Ultrahand-Overlay.git
cd Ultrahand-Overlay
```

Ultrahand 2.6.4 は **Ultrahand 作者の libnx フォーク**、[`ppkantorski/libnx`](https://github.com/ppkantorski/libnx) のコミット `b5e84ea076bd9388c2b21624ac5126c6f99b2d48` でビルドする必要があります。

- `devkitpro/devkita64:latest` の libnx は古すぎます（`ommInitialize` がありません）。
- switchbrew libnx の `master` では `BtmConnectedDeviceV13` の名前が変更されており、v4.12.0 には旧来の `NacpStruct.lang_data` がありません。

```sh
git clone --filter=blob:none https://github.com/ppkantorski/libnx.git /tmp/libnx
git -C /tmp/libnx checkout b5e84ea076bd9388c2b21624ac5126c6f99b2d48
make -C /tmp/libnx/nx -j"$(nproc)"
make -C /tmp/libnx/nx install
make -j"$(nproc)"
```

成果物はリポジトリのルートにある `ovlmenu.ovl` です。メニューには portlibs の `switch-curl`、`switch-zlib`、`switch-mbedtls`、minizip も必要ですが、これらは devkita64 イメージにすでに含まれています。

**CI：** [`.github/workflows/build-parental-lock.yml`](https://github.com/rachosol/Ultrahand-Overlay/blob/rachosol/parental-lock/.github/workflows/build-parental-lock.yml) は `rachosol/**` ブランチへの push のたびに、また手動実行時に動作します。`devkitpro/devkita64:latest` 内でビルドし、上記の libnx フォークをインストールして `make` を実行し、`sha256sum ovlmenu.ovl` を出力して、アーティファクト `ovlmenu-parental-lock` をアップロードします。

---

## upstream との同期

- `main` は upstream のミラーです。GitHub の **Sync fork** で更新してください。`main` には決してコミットしないでください。
- upstream が新しいタグを公開したら、`rachosol/parental-lock` をそのタグ上に rebase するか作り直し、libultrahand フォークにも対応する `rachosol/parental-lock` ブランチを用意して、サブモジュールを新しいコミットに固定します。
- 実機でテストした後、NS Parental Control 側の参照（リリースのアセット、`SHA256SUMS`、README の "Tested with"）を更新します。

詳しい手順は [MAINTAINING.md](../MAINTAINING.md) にあります。

---

## 作者とライセンス

フォークのメンテナー：**Ramiro Choperena** — [github.com/rachosol](https://github.com/rachosol)

オリジナルプロジェクト：[ppkantorski](https://github.com/ppkantorski) — [Ultrahand-Overlay](https://github.com/ppkantorski/Ultrahand-Overlay)。

upstream と同じく [GPLv2](../../LICENSE) でライセンスされています。libultrahand 内の `libultra` ライブラリは [CC-BY-4.0](../../SUB_LICENSE) です。
