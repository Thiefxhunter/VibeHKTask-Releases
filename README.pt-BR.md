<p align="center">
  <strong>🌐 Idioma:</strong>
  <a href="./README.md">English</a> •
  <strong>Português (Brasil)</strong> •
  <a href="./README.es.md">Español</a>
</p>

<p align="center">
  <img src="screenshots/banner-showcase.png" alt="VibeHKTask — Multi-Device Liquid Glass Showcase" width="100%" />
</p>

<h1 align="center">VibeHKTask</h1>

<p align="center">
  <strong>Cliente nativo Apple (iOS • iPadOS • macOS • watchOS) e Companion App para PC Windows com Vibepollo + MoonlightCore</strong>
</p>

<p align="center">
  <a href="https://github.com/Thiefxhunter/VibeHKTask-Releases/releases/tag/v0.0.12"><img src="https://img.shields.io/badge/Version-0.0.12-00d4ff?style=flat-square" alt="Version 0.0.12" /></a>
  <img src="https://img.shields.io/badge/Platforms-iOS%2026%20%7C%20iPadOS%2026%20%7C%20macOS%2026%20%7C%20watchOS-blue?style=flat-square" alt="Platforms" />
  <img src="https://img.shields.io/badge/UI-SwiftUI%20Liquid%20Glass-7c3aed?style=flat-square" alt="SwiftUI Liquid Glass" />
  <img src="https://img.shields.io/badge/Streaming-Vibepollo%20%2B%20MoonlightCore-10b981?style=flat-square" alt="Vibepollo + MoonlightCore" />
  <a href="https://github.com/Thiefxhunter/VibeHKTask-Host"><img src="https://img.shields.io/badge/Host-VibeHKTask--Host-f59e0b?style=flat-square" alt="VibeHKTask Host" /></a>
  <img src="https://img.shields.io/badge/License-BSD%203--Clause-lightgrey?style=flat-square" alt="License" />
</p>

<p align="center">
  <a href="https://github.com/Thiefxhunter/VibeHKTask-Releases/releases/tag/v0.0.12"><strong>⬇️ Download v0.0.12</strong></a> •
  <a href="#-instalação"><strong>📲 Guia de Instalação</strong></a> •
  <a href="#-em-ação"><strong>🎬 Em Ação</strong></a> •
  <a href="./CHANGELOG.md"><strong>📋 Changelog</strong></a>
</p>

---

O **VibeHKTask** não é apenas mais um cliente Moonlight. Ele trabalha em conjunto com o **[VibeHKTask-Host](https://github.com/Thiefxhunter/VibeHKTask-Host)** no Windows para transformar seu iPhone, iPad, Mac e Apple Watch em um controle completo do PC: você liga a máquina via Wake-on-LAN, abre jogos direto no perfil certo de resolução/FPS/HDR, controla Spotify e volume pela Dynamic Island, usa o iPhone como trackpad 120 Hz fora da stream e troca de dispositivo sem fechar o jogo.

---

## ⚡ O que o VibeHKTask faz que nenhum outro fork de Sunshine/Vibepollo faz

| Recurso | Moonlight / Forks Padrão | VibeHKTask + Host |
| :--- | :--- | :--- |
| **📊 Telemetria no Hub & In-Game** | Só estatísticas básicas de rede/decodificação dentro da stream | CPU, GPU, VRAM, temperatura, watts, FPS, frametime e espaço em disco no Hub e em pill discreto no jogo |
| **🎵 Mídia na Dynamic Island / Central de Controle** | Não existe | Spotify e players do Windows integrados nativamente à Tela de Bloqueio, Central de Controle e Dynamic Island |
| **🖱️ Trackpad 120 Hz + Teclado fora da stream** | Só funciona com sessão de vídeo aberta | Trackpad ProMotion 120 Hz (com arraste, clique direito e rolagem 2 dedos) e teclado completos sem abrir vídeo |
| **🔄 Handoff suave + Display Virtual + Restauração** | Fechar e reabrir manualmente; risco de ficar preso no monitor virtual | Troca de Mac → iPad → iPhone sem fechar o jogo, ajustando resolução/FPS/HDR sob demanda e com botão seguro **Restaurar Monitores** |
| **✨ RTX HDR ao vivo** | Precisa configurar antes ou reiniciar | Liga e desliga o RTX HDR em tempo real durante a sessão |
| **🔐 Controle do Daemon & PIN no app** | Exige abrir o navegador na porta web do host | Inicia, para, reinicia o Vibepollo, pareia clientes com PIN de 4 dígitos e desconecta sessões direto do app |
| **🎮 HUD 3 estados + Xbox multitouch** | Barra fixa ou botões simples | HUD ocultável (completo, botão flutuante reposicionável ou 100% oculto) + controle Xbox UIKit multitouch respeitando safe area/notch |
| **🖥️ macOS Fullscreen travado Retina 1:1** | Janela comum com barra e escala aproximada | Fullscreen travado sem arraste acidental, cursor local oculto alinhado 1:1 e vídeo em escala Retina nativa sem fila de frames |
| **🛡️ Entrada UAC / Winlogon** | Trava na tela de administrador ou bloqueio | Toque, trackpad, rolagem e teclado continuam funcionando no UAC e na tela de logon do Windows |
| **📡 Descoberta UDP `instanceId` + Rota Híbrida** | Quebra quando o IP muda ou exige trocar host manual | Descoberta UDP (`8764`) imune a DHCP e troca transparente entre LAN e Tailscale (`Auto → LAN → Tailscale`) sobre HTTPS/TLS |
| **⌚ Apple Watch Companion** | Não existe | App nativo no Apple Watch (`VibeHTask Watch`) para status do PC, mídia, energia e atalhos rápidos no pulso |
| **📱 Aba Dedicada Dispositivos & Barra Liquid Glass de 6 Abas** | Configurações espalhadas ou menu `More` padrão de 5 abas | Barra flutuante Liquid Glass unificada com 6 abas (`Início`, `Stream`, `Controle`, `Mídia`, `Dispositivos`, `Sistema`), rolagem 120 Hz ProMotion, pareamento PIN e permissões completas de clientes Vibepollo/Host |

---

## 🎬 Em Ação

<p align="center">
  <img src="screenshots/gifs/iphone-hub-tour.gif" alt="Tour Liquid Glass no iPhone" width="24%" />
  &nbsp;&nbsp;
  <img src="screenshots/gifs/ipad-multitask.gif" alt="iPad Landscape Liquid Glass" width="38%" />
  &nbsp;&nbsp;
  <img src="screenshots/gifs/ingame-hud.gif" alt="HUD 3 estados e Controle Xbox (Mockscreen)" width="34%" />
</p>

<p align="center">
  <sub><i>Esquerda: rolagem e refração Liquid Glass no iPhone • Centro: iPad em Landscape (Início, Mídia 50/50, Controle, Sistema) • Direita: HUD de 3 estados e Controle Xbox multitouch</i></sub>
</p>

---

## 📸 Screenshots

> Todas as capturas abaixo refletem a interface **Liquid Glass** da versão **v0.0.12** em cada dispositivo.

### iPhone
| Início | Stream & Catálogo | In-Game (HUD & Xbox) | Mídia | Sistema & Rede |
| :---: | :---: | :---: | :---: | :---: |
| <img src="screenshots/iphone-home.png" alt="iPhone Início" width="175" /> | <img src="screenshots/iphone-stream.png" alt="iPhone Stream e Catálogo" width="175" /> | <img src="screenshots/iphone-ingame.png" alt="iPhone In-Game" width="175" /> | <img src="screenshots/iphone-media.png" alt="iPhone Mídia" width="175" /> | <img src="screenshots/iphone-network.png" alt="iPhone Sistema e Rede" width="175" /> |

### iPad
| Início | Mídia (50% / 50%) | Controle (Largura Total) |
| :---: | :---: | :---: |
| <img src="screenshots/ipad-home.png" alt="iPad Início" width="280" /> | <img src="screenshots/ipad-media.png" alt="iPad Mídia" width="280" /> | <img src="screenshots/ipad-control.png" alt="iPad Controle" width="280" /> |

### macOS & Apple Watch
| macOS Hub | watchOS Companion |
| :---: | :---: |
| <img src="screenshots/macos-home.png" alt="macOS Hub Liquid Glass" width="540" /> | <img src="screenshots/watchos-home.png" alt="watchOS Companion" width="190" /> |

---

## 📋 Requisitos

- **iPhone / iPad**: iOS / iPadOS `26.0+`
- **Mac**: macOS `26.0+` (Apple Silicon ou Intel)
- **Apple Watch** *(opcional)*: watchOS `26.0+` (instalado automaticamente junto com o app de iPhone)
- **PC Windows**: **[VibeHKTask-Host](https://github.com/Thiefxhunter/VibeHKTask-Host)** rodando no Windows com o **Vibepollo** configurado

---

## 📲 Instalação

Baixe os arquivos oficiais da versão atual na página de releases:
👉 **[VibeHKTask Releases — v0.0.12](https://github.com/Thiefxhunter/VibeHKTask-Releases/releases/tag/v0.0.12)**

---

### 🖥️ macOS (`VibeHKTask-macOS-v0.0.14.zip`)

1. Baixe o arquivo **`VibeHKTask-macOS-v0.0.12.zip`** na [página da release v0.0.12](https://github.com/Thiefxhunter/VibeHKTask-Releases/releases/tag/v0.0.12).
2. Dê dois cliques no `.zip` para extrair e arraste o **`VibeHTask.app`** para a pasta **`/Applications`** (Aplicativos).
3. Como o app é distribuído fora da Mac App Store e sem notarização da Apple, o Gatekeeper pode bloquear na primeira abertura. Para liberar:
   - **Pelo Finder**: clique com o **botão direito** (ou `Control + clique`) em `/Applications/VibeHTask.app` → **Abrir** → confirme em **Abrir**. *(No macOS Sequoia/Tahoe, se aparecer apenas "Mover para o Lixo", vá em **Ajustes do Sistema → Privacidade e Segurança**, role até o aviso do `VibeHTask` e clique em **Abrir Mesmo Assim**).*
   - **Ou pelo Terminal** *(mais rápido)*:
     ```bash
     xattr -cr /Applications/VibeHTask.app
     ```
4. Na primeira abertura, autorize a permissão de **Rede Local** quando o macOS solicitar.

---

### 📱 iOS / iPadOS (`VibeHKTask-iOS-v0.0.14.ipa`)

O arquivo **`VibeHKTask-iOS-v0.0.12.ipa`** já vem com o app do **Apple Watch (`VibeHTask Watch`) embarcado**. Escolha qualquer um dos métodos de sideload abaixo:

#### Opção 1: Sideloadly (Windows ou Mac — mais simples para começar)
1. Instale o [Sideloadly](https://sideloadly.io/) no Windows ou Mac e conecte o iPhone/iPad via cabo USB (ou Wi-Fi se já pareado).
2. Baixe o **`VibeHKTask-iOS-v0.0.12.ipa`** e arraste-o para a janela do Sideloadly.
3. Digite seu **Apple ID** (conta gratuita expira a cada **7 dias**; conta Apple Developer paga vale por **1 ano**).
4. Clique em **Start** e aguarde concluir a instalação no aparelho.
5. No iPhone/iPad, vá em **Ajustes → Geral → Gestão de VPN e Dispositivos**, toque no seu Apple ID em *App de Desenvolvedor* e toque em **Confiar**.

#### Opção 2: SideStore / AltStore (renovação automática sem PC)
1. Configure o [SideStore](https://sidestore.io/) (recomendado — funciona direto no iPhone sem precisar de PC após o setup inicial) ou o [AltStore](https://altstore.io/) no seu aparelho.
2. Baixe o **`VibeHKTask-iOS-v0.0.12.ipa`** no Safari / app Arquivos do iPhone ou iPad.
3. Abra o **SideStore** (com a VPN WireGuard/StosVPN ativa) ou **AltStore**, vá na aba **My Apps**, toque no **`+`** e selecione o `.ipa` baixado.
4. O app será assinado e instalado direto no dispositivo, com renovação automática antes dos 7 dias.

#### Opção 3: Feather (assinatura on-device com certificado próprio)
1. Se você usa um certificado de desenvolvedor `.p12` + `.mobileprovision` próprio no [Feather](https://github.com/khcrysalis/Feather), importe o **`VibeHKTask-iOS-v0.0.12.ipa`** na biblioteca do Feather.
2. Toque para assinar usando seu certificado e selecione **Install** para instalar direto no iOS/iPadOS.

#### Opção 4: iLoader (Windows ou Mac)
1. Baixe e abra o **iLoader** no seu computador com o iPhone/iPad conectado.
2. Carregue o arquivo **`VibeHKTask-iOS-v0.0.12.ipa`**, informe as credenciais de assinatura solicitadas e inicie a instalação.
3. Caso seja sua primeira assinatura com conta gratuita, ative a confiança do perfil em **Ajustes → Geral → Gestão de VPN e Dispositivos**.

> ⚠️ **Permissão obrigatória na primeira abertura:** ao abrir o **VibeHKTask** pela primeira vez no iOS ou iPadOS, **toque em Permitir para "Rede Local"**. Sem essa permissão, o app não consegue encontrar o PC via UDP (`8764`) nem conectar pela rede LAN ou Tailscale.

---

## 🙏 Créditos & Agradecimentos

O **VibeHKTask** só existe graças à comunidade open-source que construiu a base do streaming moderno:

- **[Moonlight](https://github.com/moonlight-stream)** (`moonlight-common-c` & `moonlight-ios`) — protocolo cliente, transporte RTSP/ENet, entrada remota e decodificação de baixa latência (`MoonlightCore`).
- **[Sunshine](https://github.com/LizardByte/Sunshine)** (LizardByte) — o servidor open-source que deu origem a todo esse ecossistema.
- **[Apollo](https://github.com/ClassicOldSong/Apollo)** (ClassicOldSong) — display virtual integrado, controle de permissões por cliente e base dos forks modernos.
- **[Vibepollo](https://github.com/Nonary/Vibepollo)** (Nonary & contribuidores) — evolução do host no Windows com display virtual sob demanda, RTX HDR e otimizações de baixa latência.
- **[Opus](https://opus-codec.org/)** (Xiph.Org Foundation), **[ENet](http://enet.bespin.org/)** (Lee Salzman) e **[OpenSSL](https://www.openssl.org/)**.

---

## 👤 Autor & Licença

Desenvolvido por **Reinaldo Lopes** ([@Thiefxhunter](https://github.com/Thiefxhunter)).  
Distribuído sob a licença **BSD 3-Clause**.
