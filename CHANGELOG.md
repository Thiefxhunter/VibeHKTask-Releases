# Changelog — VibeHKTask

Todas as mudanças notáveis do **VibeHKTask** (iOS, iPadOS, macOS e watchOS) estão documentadas neste arquivo.

---

## [0.0.3] - 2026-12-18 (Build 3)

Redesign visual completo com **SwiftUI Liquid Glass & Bento** nativo para iOS/iPadOS/macOS 26+, navegação em 5 abas dedicadas, seletor interativo por arraste contínuo e nova tela de Mídia full-bleed.

### Adicionado
- **Arquitetura Multi-Tela com `TabView` Nativo iOS 26**:
  - Hub reorganizado em 5 abas principais: **Início**, **Stream**, **Controle**, **Mídia** e **Sistema**.
  - Minimização fluida da barra inferior ao rolar (`.tabBarMinimizeBehavior(.onScrollDown)`) e acessório inferior translúcido (`.tabViewBottomAccessory`) para retomar Stream ou controlar Mídia de qualquer aba.
  - Barra inferior flutuante Liquid Glass dedicada para macOS (`LiquidGlassBottomBar`).
- **Seletor Interativo `LiquidGlassCategoryPill`**:
  - Lente translúcida neutra com expansão uniforme centralizada (`anchor: .center`) ao pressionar e segurar, permitindo arrastar o dedo continuamente entre todas as categorias.
- **Nova Tela Bento `Sistema → Rede` (`HubNetworkGlassView`)**:
  - Substitui o formulário opaco anterior por cards Bento translúcidos cobrindo Diagnóstico (`/api/health`), Seletor de Rota (`Auto / LAN / Tailscale / Manual`) com URLs completas, Descoberta UDP (`8764`), Wake-on-LAN & Scan de Rede, grade `2×2` de Energia Remota e Segurança HTTPS/Bearer.
- **Base Visual Unificada (`.vibeGlassCard` & `HubScreenHeader`)**:
  - Cards translúcidos com brilho diagonal, borda especular e cabeçalhos padronizados em todas as abas (`Início`, `Stream`, `Controle`, `Mídia` e `Sistema`).

### Melhorado
- **Tela `Mídia & Volume` Full-Bleed**:
  - Capa do álbum grande de ponta a ponta com degradê suave integrado ao player translúcido e aura desfocada ao fundo.
  - Badges superiores (`Spotify` / `Tocando` / `Pausado`) e cursor da barra de progresso em Liquid Glass interativo.
  - Controles de transporte redesenhados em 3 botões simétricos e centralizados (`Anterior`, `Play/Pause`, `Próxima`) + 4 presets rápidos de volume (`25%`, `50%`, `75%`, `100%`).
- **Central de Alertas, Telemetria e Sobre**:
  - `NotificationsCenterSheet` migrado de `List` opaca para cards Liquid Glass (Atualização do Host, Limites de CPU/RAM e Histórico).
  - `TelemetryDashboardView` atualizado com cards `.vibeGlassCard` e barras visuais de uso para CPU, GPU e RAM.
  - `AboutView` uniformizado em Liquid Glass preservando o desbloqueio de Debug por 7 toques na versão.

### Corrigido
- **Navegação em `Sistema`**: removidos os pills empilhados, unificando `Telemetria`, `Rede`, `Alertas` e `Sobre` em um único seletor Liquid Glass.
- **Escala do Pill de Categorias**: corrigida a expansão assimétrica ao segurar o dedo, garantindo ampliação uniforme e fluida.

---

## [0.0.2] - 2026-12-17 (Build 2)

Atualização focada em fluidez, experiência em tela cheia no macOS, controle Xbox multitouch, HUD ocultável, troca suave entre dispositivos e integração de mídia no iOS.

### Adicionado
- **HUD Ocultável em 3 Estados (iOS, iPadOS e macOS)**:
  - Botão **Ocultar HUD** na barra superior para deixar toda a área do vídeo clicável mantendo o controle Xbox virtual ativo.
  - Botão flutuante translúcido (`44×44 pt`) reposicionável por arraste para qualquer ponto da tela.
  - Modo **100% oculto** com revelação por arraste nas bordas laterais, gesto de 3 dedos (iOS/iPadOS) ou borda superior / `Option+H` (macOS).
- **Resoluções 16:10 Escaladas**: adicionados os presets `2560×1600` e `2880×1800` para máximo conforto em 120 Hz HDR no Mac e iPad.
- **Gestos Avançados de Trackpad**: suporte a dois toques seguidos + arrastar e segurar curto (`0.18s`) + arrastar para mover janelas, além de segurar parado (`0.50s`) para menu de contexto (clique direito) tanto no stream quanto no Trackpad Remoto.

### Melhorado
- **Experiência Nativa no macOS**:
  - Abertura automática do stream em **Fullscreen** com trava de movimento e minimização da janela, além da ocultação automática da barra/título do Hub durante a sessão.
  - Cursor local ocultado sobre a área de vídeo com rastreamento absoluto 1:1 no `VideoLayerHostNSView` (sem cursor duplicado nem rastros).
  - Dimensionamento Retina nativo usando `AVSampleBufferDisplayLayer` como *backing layer* (`makeBackingLayer()`), eliminando bordas reduzidas em `3600×2338`.
  - Apresentação de vídeo sem acúmulo de fila (`drawsAsynchronously = false` e remoção de `flush` indevido em rajadas de frames a 120 Hz).
- **Controle Xbox Virtual Multitouch**: botões migrados para `MultiTouchButtonUIView` (UIKit nativo), permitindo múltiplos cliques simultâneos, resposta instantânea e segurar contínuo sem atrasos.
- **Troca Suave Entre Dispositivos & Card Fixo**:
  - Encerramento limpo da sessão local antes de iniciar/retomar outro stream (`stopActiveSessionAndWait`), envio contínuo de resolução/FPS/HDR do dispositivo atual e desconexão graciosa quando outro aparelho assume o stream.
  - Card de Streaming mantido sempre visível na Home (mesmo com jogo ativo) e botão de Retomar atualizado ao vivo com o app em execução no Host.

### Corrigido
- **Mídia no iOS**: reabilitada a exibição de mídia em tempo real na Central de Controle, Tela de Bloqueio e Dynamic Island (`UIBackgroundModes: audio` e keep-alive silencioso).
- **Teclado no Stream**: corrigido o bug em que o teclado virtual reabria sozinho após tocar no botão de ocultar do iOS.
- **Drag do Botão Flutuante no macOS**: corrigido o conflito de `hitTest` e gestos ao arrastar o botão de ocultar HUD no Mac.

---

## [0.0.1] - 2026-12-17 (Build 1)

Lançamento inicial do **VibeHKTask** com interface **Liquid Glass** responsiva para iPhone, iPad, Mac e Apple Watch e integração nativa de streaming **Vibepollo + MoonlightCore**.

### Adicionado
- **Streaming Vibepollo + MoonlightCore**: catálogo visual de jogos, pareamento PIN/clientes, controle do daemon, RTX HDR ao vivo, restauração de monitores com confirmação, decodificação VideoToolbox (`H.264`, `HEVC`, `HEVC Main10 HDR`, `AV1`) e áudio Opus 48 kHz (5 ms).
- **Controle Xbox Liquid Glass & Input 120 Hz**: controle virtual translúcido responsivo, toque direto no vídeo, rolagem com 2 dedos, teclado com 3 dedos e captura ProMotion 120 Hz.
- **Descoberta Automática & Conectividade**: descoberta UDP (`8764`), rotas inteligentes `LAN → Tailscale` sobre HTTPS/TLS, Keychain e Wake-on-LAN.
- **Welcome Animado**: tela inicial com logo animado sincronizado ao carregamento do Hub.

### Corrigido
- **Estabilidade & Layout**: corrigida colisão de modais no iPadOS ao iniciar jogos, eliminada recriação de hierarquia na rotação do iPhone (`AnyLayout` + `NavigationStack` estável), corrigido pull-to-refresh na Home, chaves AES 16 bytes e HUD de telemetria com FPS local.
