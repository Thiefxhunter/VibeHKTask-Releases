<p align="center">
  <img src="docs/banner.jpg" alt="VibeHKTask Banner" width="100%" />
</p>

<h1 align="center">VibeHKTask</h1>

<p align="center">
  <strong>Companion App & Cliente Nativo Apple (iOS • iPadOS • macOS • watchOS) com Liquid Glass e Streaming Vibepollo + MoonlightCore</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Version-0.0.2-00d4ff?style=flat-square" alt="Version 0.0.2" />
  <img src="https://img.shields.io/badge/Platforms-iOS%2026%20%7C%20iPadOS%2026%20%7C%20macOS%2026%20%7C%20watchOS-blue?style=flat-square" alt="Platforms" />
  <img src="https://img.shields.io/badge/UI-SwiftUI%20Liquid%20Glass-7c3aed?style=flat-square" alt="SwiftUI Liquid Glass" />
  <img src="https://img.shields.io/badge/Streaming-Vibepollo%20%2B%20MoonlightCore-10b981?style=flat-square" alt="Vibepollo + MoonlightCore" />
  <a href="https://github.com/Thiefxhunter/VibeHKTask-Host"><img src="https://img.shields.io/badge/Host-VibeHKTask--Host-f59e0b?style=flat-square" alt="VibeHKTask Host" /></a>
  <img src="https://img.shields.io/badge/License-BSD%203--Clause-lightgrey?style=flat-square" alt="License" />
</p>

---

## O que diferencia o VibeHKTask do Vibepollo / Moonlight padrão?

Enquanto um cliente Moonlight tradicional serve apenas para abrir uma tela de vídeo quando o host já está pronto, o **VibeHKTask** transforma seu iPhone, iPad, Mac e Apple Watch em um **Companion App completo do PC** integrado ao **[VibeHKTask Host](https://github.com/Thiefxhunter/VibeHKTask-Host)** — unindo controle total da máquina, automação de display/rede e uma interface **Liquid Glass** feita sob medida para cada tela Apple.

### 1. Muito além do vídeo: Companion App completo do PC
- **Telemetria em Tempo Real (Hub & In-Game)**: acompanhe FPS, frametime, CPU, GPU, VRAM, temperatura, consumo (W / clock) e espaço livre de cada disco do Windows — tanto no dashboard quanto no pill discreto sobre o jogo.
- **Controle de Mídia + Dynamic Island / Central de Controle**: controle Spotify e reprodutores do Windows (play/pause, faixas, progresso, volume e capa do álbum) diretamente pela **Central de Controle, Tela de Bloqueio e Dynamic Island do iOS**.
- **Trackpad Remoto & Teclado 123 (120 Hz ProMotion)**: use o iPhone ou iPad como mouse e teclado do PC mesmo **fora** de uma sessão de stream, com gestos completos (arrastar janelas com 2 toques ou segurar curto, segurar parado para clique direito, rolagem com 2 dedos e atalhos como `Esc` e `Ctrl+Alt+Del`).
- **Companion no Apple Watch (`VibeHTaskWatch`)**: monitore o status do PC e acione comandos rápidos direto do pulso.
- **Energia, Rede & Alertas**: Wake-on-LAN integrado, Bloquear Tela do Windows, Reiniciar/Desligar com confirmação e alertas automáticos de picos de CPU/RAM e atualizações do Host.

### 2. Automação inteligente do Vibepollo (zero fricção)
- **Troca Suave Entre Dispositivos (Handoff)**: saia do Mac para o iPad ou iPhone sem fechar o jogo — o Host desconecta apenas o cliente anterior, ajusta o display virtual exclusivo para a resolução/FPS/HDR do novo aparelho e retoma a mesma partida.
- **Display Virtual Automático + Restauração Segura**: envio automático de `width`, `height`, `fps` e `hdr` do perfil selecionado (incluindo presets 16:10 `2560×1600`, `2880×1800` e `Nativa da Tela`), com botão **Restaurar Monitores** (protegido por confirmação) para devolver os monitores físicos do PC quando precisar.
- **RTX HDR ao Vivo & Controle do Daemon**: ative/desative o RTX HDR sem reiniciar o jogo, e inicie, pare, reinicie ou monitore o serviço do Vibepollo e clientes pareados (PIN de 4 dígitos) direto pelo app.
- **Autenticação Única & Rota Híbrida (`LAN → Tailscale`)**: descoberta automática via UDP (`8764`) por `instanceId` (imune a mudanças de IP DHCP), alternância transparente entre Wi-Fi local e Tailscale fora de casa sobre HTTPS/TLS, e retomar stream em 1 toque apontando sempre para o jogo ativo no Host.

### 3. Experiência Nativa Apple Liquid Glass (120 Hz)
- **HUD Ocultável em 3 Estados + Botão Flutuante Reposicionável**: oculte a barra superior mantendo o controle Xbox ativo, arraste o botão translúcido para qualquer canto da tela ou oculte tudo 100% (revelando por arraste lateral, gesto de 3 dedos no iOS/iPadOS ou `Option+H` / borda superior no Mac).
- **Controle Xbox Virtual Multitouch**: botões translúcidos com resposta instantânea UIKit para segurar e combinar múltiplos comandos ao mesmo tempo, com layout ergonômico em 3 linhas no iPhone Portrait e respeito automático à *safe area* / notch no Landscape.
- **Modo Fullscreen Travado no macOS**: abre o stream em tela cheia ocultando a barra do Hub, bloqueia arrastes acidentais da janela, alinha o cursor 1:1 ocultando o ponteiro duplicado do Mac e renderiza na escala Retina nativa (`3600×2338`) sem fila de frames.
- **Entrada Privilegiada (UAC & Tela de Bloqueio)**: toque direto, trackpad, rolagem e teclado dentro do stream funcionam inclusive na tela de logon (`Winlogon`) e avisos de administrador do Windows.

---

## Arquitetura do Projeto

```text
VibeHKTask/
├── VibeHTask/                  # App principal iOS / iPadOS / macOS (SwiftUI + Liquid Glass)
│   ├── Models/                 # HostModels, StreamClientConfig, AppReleaseNotes
│   ├── Services/               # TrainerClient, TrainerHubStore, HostDiscoveryService, NowPlayingSystemBridge
│   └── Views/                  # TrainerHubView, StreamSessionView, StreamGamesCatalogView, TrackpadView, etc.
├── VibeHTaskWatch/             # Companion app watchOS
├── Packages/MoonlightCore/     # Pacote Swift + CMoonlightCommon (moonlight-common-c, VideoToolbox, Opus)
├── docs/                       # Banner e documentação
├── CHANGELOG.md                # Histórico completo de mudanças
└── VibeHTask.xcodeproj         # Projeto Xcode
```

---

## Requisitos

- **iOS / iPadOS**: `26.0+`
- **macOS**: `26.0+`
- **Xcode**: `26.0+`
- **Host**: [VibeHKTask Host](https://github.com/Thiefxhunter/VibeHKTask-Host) rodando no Windows com Vibepollo configurado.

---

## Executáveis & Releases

Os binários pré-compilados da versão **v0.0.2** estão disponíveis na aba **[Releases](https://github.com/Thiefxhunter/VibeHKTask-Releases/releases/tag/v0.0.2)**:
- `VibeHKTask-macOS-v0.0.2.zip` — Aplicativo macOS
- `VibeHKTask-iOS-v0.0.2.ipa` — Pacote iOS / iPadOS

---

## Como Instalar

1. **macOS (`VibeHKTask-macOS-v0.0.2.zip`)**:
   - Baixe o `.zip` na aba **[Releases](https://github.com/Thiefxhunter/VibeHKTask-Releases/releases/tag/v0.0.2)**, extraia e mova `VibeHKTask.app` para `/Applications`.
2. **iOS / iPadOS (`VibeHKTask-iOS-v0.0.2.ipa`)**:
   - Baixe o `.ipa` na aba **[Releases](https://github.com/Thiefxhunter/VibeHKTask-Releases/releases/tag/v0.0.2)** e instale via AltStore / SideStore / TrollStore / Sideloadly ou Apple Configurator.

---

## Créditos & Agradecimentos

O **VibeHKTask** só é possível graças ao trabalho incrível da comunidade open-source. Nosso agradecimento especial aos criadores e mantenedores dos projetos que tornam este ecossistema realidade:

- **[Moonlight](https://github.com/moonlight-stream)** (`moonlight-common-c` & `moonlight-ios`) — pelo protocolo cliente open-source, transporte RTSP/ENet, entrada remota e base técnica de streaming de baixa latência (`Packages/MoonlightCore`).
- **[Sunshine](https://github.com/LizardByte/Sunshine)** (LizardByte) — pelo servidor open-source de game streaming que serve de fundação para todo o ecossistema moderno de streaming local/remoto.
- **[Apollo](https://github.com/ClassicOldSong/Apollo)** (ClassicOldSong) — pelas inovações de display virtual integrado, gerenciamento de permissões por cliente e base direta para forks modernos.
- **[Vibepollo](https://github.com/Nonary/Vibepollo)** (Nonary & contribuidores) — pela evolução do host com display virtual sob demanda, automação de RTX HDR, otimizações de baixa latência e recursos avançados de streaming no Windows.
- **[Opus](https://opus-codec.org/)** (Xiph.Org Foundation) — pelo codec de áudio de ultrabaixa latência (`libopus`).
- **[ENet](http://enet.bespin.org/)** (Lee Salzman) — pela camada de rede UDP confiável utilizada no canal de controle do streaming.
- **[OpenSSL](https://www.openssl.org/)** — pela infraestrutura de criptografia TLS/DTLS utilizada nas conexões seguras.

---

## Autor & Licença

Desenvolvido por **Reinaldo Lopes** ([@Thiefxhunter](https://github.com/Thiefxhunter)).  
Distribuído sob a licença **BSD 3-Clause**.
