<div align="center">

<img src="../logo.png" alt="Ultrahand Overlay logo" width="96">

# Ultrahand Overlay — rachosol fork

**Ultrahand 2.6.4 com a solicitação de bloqueio parental que permite ao NS Parental Control exibir sua tela de bloqueio em tela cheia.**

[![Platform](https://img.shields.io/badge/Platform-Nintendo%20Switch-E60012?style=for-the-badge&logo=nintendoswitch&logoColor=white)](https://www.nintendo.com/switch/)
[![Upstream](https://img.shields.io/badge/Upstream-ppkantorski%2FUltrahand--Overlay-181717?style=for-the-badge&logo=github)](https://github.com/ppkantorski/Ultrahand-Overlay)
[![Based on](https://img.shields.io/badge/Based%20on-v2.6.4-blue?style=for-the-badge)](https://github.com/ppkantorski/Ultrahand-Overlay/releases/tag/v2.6.4)
[![Firmware](https://img.shields.io/badge/Firmware-21.1.0-brightgreen?style=for-the-badge)](#testado-com)
[![License](https://img.shields.io/badge/License-GPL--2.0-189c11?style=for-the-badge)](../../LICENSE)
[![Build](https://img.shields.io/github/actions/workflow/status/rachosol/Ultrahand-Overlay/build-parental-lock.yml?branch=rachosol%2Fparental-lock&style=for-the-badge&label=Build)](https://github.com/rachosol/Ultrahand-Overlay/actions/workflows/build-parental-lock.yml)

<p><a href="../README.md">English</a> · <a href="README.es.md">Español</a> · <strong>Português</strong> · <a href="README.fr.md">Français</a> · <a href="README.de.md">Deutsch</a> · <a href="README.it.md">Italiano</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.ru.md">Русский</a></p>

</div>

---

## Sobre este fork

Este fork existe com um único objetivo: permitir que o [NS Parental Control](https://github.com/rachosol/NSParentalControl) (NSPC) exiba uma tela de bloqueio em tela cheia por meio do menu do Ultrahand quando o tempo de jogo acaba.

- Todo o trabalho do fork fica no branch [`rachosol/parental-lock`](https://github.com/rachosol/Ultrahand-Overlay/tree/rachosol/parental-lock).
- `main` espelha o upstream sem alterações e é mantido em dia com o **Sync fork** do GitHub.
- A versão do Ultrahand não muda: o menu continua se identificando como Ultrahand 2.6.4.

Para todo o resto sobre o Ultrahand (recursos, pacotes, configuração, temas), consulte o [README do upstream](https://github.com/ppkantorski/Ultrahand-Overlay#readme).

---

## Alterações em relação ao upstream

Base: tag do upstream `v2.6.4` (commit `06b2ca3e`). O branch `rachosol/parental-lock` adiciona cinco commits:

| Commit | Alteração |
|---|---|
| `c6ed19ec` | Aponta o submódulo `lib/libultrahand` para [rachosol/libultrahand](https://github.com/rachosol/libultrahand) e adiciona o workflow de CI |
| `519bc701` | A CI usa as portlibs da imagem `devkitpro/devkita64` (`pkg.devkitpro.org` responde 403 ao GitHub Actions) |
| `5acd12de` | A CI compila a libnx (primeira tentativa, substituída por `7a46bca9`) |
| `6ac5fc63` | Submódulo fixado na libultrahand `ca294e0` |
| `7a46bca9` | A CI compila o fork da libnx do autor do Ultrahand (`ppkantorski/libnx` `b5e84ea`) |

Arquivos alterados (`git diff v2.6.4..rachosol/parental-lock`):

- `.gitmodules` — URL do submódulo `https://github.com/ppkantorski/libultrahand` → `https://github.com/rachosol/libultrahand`.
- `lib/libultrahand` — commit do submódulo `f407bac` (libultrahand do Ultrahand 2.6.4) → `ca294e0` (mesma base + a solicitação de bloqueio parental).
- `.github/workflows/build-parental-lock.yml` — workflow novo que compila o `ovlmenu.ovl`.

Nenhum arquivo em `source/` é alterado. O comportamento vem inteiramente do fork da libultrahand (`libtesla/include/tesla.hpp`): a cada 500 ms o menu verifica se existe `sdmc:/config/parental_control/lock.request`. Quando o sysmodule do NSPC o cria, o menu o apaga e abre `sdmc:/switch/.overlays/parental_control.ovl` com os argumentos `--lock --direct`, como um novo combo de abertura. Os detalhes estão no [fork da libultrahand](https://github.com/rachosol/libultrahand/tree/rachosol/parental-lock).

---

## Download e instalação

Este fork não tem releases próprias. O `ovlmenu.ovl` compilado é distribuído como asset da release do NS Parental Control [**v2.6.1-rs3**](https://github.com/rachosol/NSParentalControl/releases/tag/v2.6.1-rs3).

1. Baixe o `ovlmenu.ovl` dessa release e confira-o com o `SHA256SUMS` da release.
2. Copie-o para `/switch/.overlays/ovlmenu.ovl` no cartão SD, substituindo o menu original do Ultrahand.
3. Instale o NS Parental Control v2.6.1-rs3 conforme o README dele.

> [!WARNING]
> **Não** use a opção integrada **Update Ultrahand**. Ela reinstala o menu original: todo o resto continua funcionando, mas a tela de bloqueio do NSPC desaparece. Para recuperá-la, copie este `ovlmenu.ovl` novamente.

> [!IMPORTANT]
> Oculte os overlays **sys-clk** e **sys-patch** no Ultrahand (`hide=true` para cada um em `config/ultrahand/overlays.ini`). Enquanto um deles estiver aberto, a solicitação de bloqueio não é atendida.

---

## Testado com

| Componente | Versão |
|---|---|
| Atmosphère | 1.10.1 |
| Firmware | 21.1.0 (emuMMC) |
| NS Parental Control | 2.6.1-rs3 |
| Ultrahand (este fork) | 2.6.4 + libultrahand `ca294e0` |

---

## Compilar a partir do código-fonte

Compile o branch `rachosol/parental-lock` com seu submódulo:

```sh
git clone --recurse-submodules -b rachosol/parental-lock https://github.com/rachosol/Ultrahand-Overlay.git
cd Ultrahand-Overlay
```

O Ultrahand 2.6.4 precisa ser compilado com o **fork da libnx do autor do Ultrahand**, [`ppkantorski/libnx`](https://github.com/ppkantorski/libnx) no commit `b5e84ea076bd9388c2b21624ac5126c6f99b2d48`:

- a libnx de `devkitpro/devkita64:latest` é antiga demais (falta `ommInitialize`);
- o `master` da switchbrew libnx renomeou `BtmConnectedDeviceV13`, e a v4.12.0 não tem o antigo `NacpStruct.lang_data`.

```sh
git clone --filter=blob:none https://github.com/ppkantorski/libnx.git /tmp/libnx
git -C /tmp/libnx checkout b5e84ea076bd9388c2b21624ac5126c6f99b2d48
make -C /tmp/libnx/nx -j"$(nproc)"
make -C /tmp/libnx/nx install
make -j"$(nproc)"
```

O resultado é o `ovlmenu.ovl` na raiz do repositório. O menu também precisa das portlibs `switch-curl`, `switch-zlib`, `switch-mbedtls` e minizip, que a imagem devkita64 já inclui.

**CI:** [`.github/workflows/build-parental-lock.yml`](https://github.com/rachosol/Ultrahand-Overlay/blob/rachosol/parental-lock/.github/workflows/build-parental-lock.yml) roda a cada push em branches `rachosol/**` e manualmente. Compila dentro de `devkitpro/devkita64:latest`, instala o fork da libnx acima, executa `make`, imprime `sha256sum ovlmenu.ovl` e envia o artefato `ovlmenu-parental-lock`.

---

## Mantendo-se em dia com o upstream

- `main` espelha o upstream: atualize-o com o **Sync fork** no GitHub. Nunca faça commits em `main`.
- Quando o upstream publicar uma nova tag, faça rebase de `rachosol/parental-lock` sobre ela ou recrie-o, junto com um branch `rachosol/parental-lock` equivalente no fork da libultrahand, e fixe o submódulo no novo commit.
- Depois de testar em um console, atualize as referências no NS Parental Control (asset da release, `SHA256SUMS`, "Tested with" no README dele).

O procedimento completo está em [MAINTAINING.md](../MAINTAINING.md).

---

## Autor e licença

Fork mantido por **Ramiro Choperena** — [github.com/rachosol](https://github.com/rachosol)

Projeto original de [ppkantorski](https://github.com/ppkantorski) — [Ultrahand-Overlay](https://github.com/ppkantorski/Ultrahand-Overlay).

Licenciado sob a [GPLv2](../../LICENSE), como o upstream; a biblioteca `libultra` dentro da libultrahand está sob [CC-BY-4.0](../../SUB_LICENSE).
