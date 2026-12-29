# Changelog — VibeHKTask

Todas as mudanças notáveis do **VibeHKTask** (iOS, iPadOS, macOS e watchOS) estão documentadas neste arquivo.

---

## [0.0.21] - 2026-12-29 (Build 21)

Suporte a **Desbloqueio Remoto por Biometria (Face ID / Touch ID → Windows Host)** e **Apple Pencil (Normal & Pro)** com extensão de protocolo `VIBE_PEN_EXT_PACKET` (`0x55000050`), compatível com **VibeHKTask-Host v0.2.0**.

### Adicionado
- **Desbloqueio Remoto por Biometria (`BiometricUnlockService`, `BiometricUnlockBannerView`, `BiometricUnlockSettingsView`)**:
  - Geração de par de chaves **ECDSA P-256** no **Secure Enclave** por Host (`instanceId`), assinatura canônica X9.62 SHA-256 via `LAContext` e `NSFaceIDUsageDescription`.
  - Integração autenticada (`Cache-Control: no-store`) com `GET /api/system/lock-state`, `GET /api/unlock/status`, `POST /api/unlock/enroll`, `POST /api/unlock/challenge`, `POST /api/unlock/verify` e `POST /api/unlock/revoke`.
  - Banner contextual **Liquid Glass** na **Home** e em **Controle** quando o PC está bloqueado (`locked` / `pre_logon`) e tela de cadastro/revogação e escolha de método (`auto` / `credential_provider` / `winlogon_pin`) em **Sistema → Rede**.
- **Apple Pencil Normal & Pro (`VIBE_PEN_EXT_PACKET` `0x55000050`)**:
  - Extensão de 44 bytes (`LiSendExtendedPenEvent`) em `CMoonlightCommon` (`Input.h`, `Limelight.h`, `InputStream.c`) e ponte `GameControllerInputBridge` com fallback automático para `LiSendPenEvent` (`0x55000003`) e mouse.
  - `ApplePencilConfig` retrocompatível em `StreamClientConfig`, `ApplePencilStreamController` 240 Hz (`coalescedTouches`, `predictedTouches`, `UIHoverGestureRecognizer` exclusivo, `UIPencilInteraction` Double-Tap & Squeeze Pro, Palm Rejection inteligente/estrito e conversão UIKit → Windows Ink).
  - Paleta Radial **Liquid Glass**, retículo local de hover e badge Caneta/Borracha no HUD de `StreamSessionView`, além da seção dedicada **APPLE PENCIL** em `StreamClientSettingsView`.
- **Contratos de Capacidades do Host (`HostModels`)**:
  - `HostHealthResponse` atualizado com `lockState`, `biometricUnlockReady` e `capabilities` (`HostCapabilities`).

### Corrigido
- **Retículo de Hover e Fallback de Clique do Apple Pencil**:
  - Limpeza garantida do retículo local em `.began`/`.ended`/`.cancelled`, pressão mínima de contato (`0.05`) em `.down`/`.move`, `delaysTouchesBegan/Ended = false` no hover e fallback automático para `LiSendPenEvent` / mouse quando o envio retorna erro.

---

## [0.0.20] - 2026-12-27 (Build 20)

Correção definitiva de **áudio cortando no macOS/Bluetooth** e otimização completa do **CoverFlow 3D** (eliminação de artefato de linha no background e lag durante scroll rápido).

### Melhorado
- **CoverFlow 3D Fluido a 120 Hz (`HostCoverArtworkProvider`, `CoverFlowGamesView`, `ConsoleAudioEngine`)**:
  - Pré-computação única do blur gaussiano em background via `CIContext` + `.clampedToExtent()` (eliminando custo de `.blur(radius:)` por frame e linhas de borda).
  - Remoção de invalidação contínua por pixel (`zOrderCenterIndex`) e de camada extra `.ultraThinMaterial` full-screen; sombra mantida apenas no card selecionado; debounce de crossfade (`70 ms`), prefetch (`100 ms`) e throttle de efeito sonoro `.coverShift` (`55 ms`).
  - Hidratação do cache em disco movida para `@concurrent` com atualização em lote de `cacheRevision`.

### Corrigido
- **Áudio Sem Cortes no macOS & Fones Bluetooth (`OpusAudioRenderer`)**:
  - Pipeline migrado de agendamento por pacote de `5 ms` no `AVAudioPlayerNode` para **`AVAudioSourceNode` + `AudioPCMBufferRing`** protegido por `OSAllocatedUnfairLock` (zero alocações na thread de áudio).
  - Pre-buffer calibrado para Bluetooth A2DP (`40 ms` no macOS, `25 ms` no iOS), micro fade-in/fade-out para eliminar estalos, re-prime automático pós-underrun e observer `AVAudioEngineConfigurationChange` para troca de rota/sample rate.
- **Artefato de Linha no Background do CoverFlow (`CoverFlowBackdropView`)**:
  - Renderização full-bleed via `GeometryReader` com `.ignoresSafeArea()` na camada raiz do backdrop.

---

## [0.0.19] - 2026-12-27 (Build 19)

Revisão completa de **Design Engineering, Acessibilidade, Movimento, Gestos Físicos e Swift 6.0** em todas as plataformas (iOS 26, iPadOS 26, macOS 26 e watchOS 26).

### Adicionado
- **Tokens de Movimento & Contraste WCAG AA (`LiquidGlassModifiers`, `WatchLiquidGlass`)**:
  - Criados `VibeDesignTokens.Motion` (`standard`, `snappy`, `momentum`, `controllerFocus`, `ambient`, `reduced`) e `VibeDesignTokens.Accent` (`prominentCyan`, `prominentGreen`, `prominentPurple`) garantindo contraste `>= 4.5:1` em botões `.glassProminent` e pílulas sólidas.
- **Acessibilidade Adaptativa Global**:
  - Suporte nativo a `accessibilityReduceMotion` (CoverFlow em plano horizontal, splash estático, remoção de rotações/overscroll), `accessibilityReduceTransparency` e `colorSchemeContrast == .increased` (superfícies opacas de alto contraste) e `accessibilityDifferentiateWithoutColor` (símbolos semânticos no cabeçalho e telemetria).
- **Logging Estruturado (`AppLogger`)**:
  - Subsistema `os.Logger` com preservação de privacidade (`.private(mask: .hash)`) integrado aos fluxos de rede e descoberta.

### Melhorado
- **Gestos Físicos & Touch Ergonomics (`StreamSessionView`, `NowPlayingMediaCard`, `LiquidGlassBottomBar`, `ContentView`, `TrainerHubView`)**:
  - Botão flutuante da HUD de stream com rubber-banding nas bordas, projeção de momentum (`predictedEndTranslation`), snap magnético às bordas horizontais e anel linear assimétrico no gesto de segurar para ocultar.
  - Scrubber de mídia expandido para hitbox mínimo de `44 pt` no iOS, tracking 1:1 sem easing, feedback háptico e `.accessibilityAdjustableAction` (±10s via VoiceOver).
  - Projeção de velocidade + rubber-banding no dock flutuante e swipe-down-to-dismiss nos toasts.
- **Zero Layout Shift, Startup & watchOS**:
  - Skeleton de 4 tiles `.redacted(reason: .placeholder)` em `TelemetryDashboardCard` para eliminar saltos verticais no primeiro tick de telemetria; larguras estabilizadas em botões de ação dinâmica (`Retomar`/`Jogar`, `Salvo`/`Configurar`).
  - Abertura (`AppSplashOverlayView`) acelerada para mínimo de `0,28 s` e remoção da animação por tecla em campos de busca.
  - App watchOS (`WatchHubView`, `WatchMediaView`, `WatchTrainerView`, `WatchNotificationsView`) atualizado com `.sensoryFeedback`, `LazyVStack` e confirmação visual.
- **Concorrência Swift 6.0**:
  - Migração de `VibeHTask` e `VibeHTask Watch` para `SWIFT_VERSION = 6.0`, `HostISO8601DateParser` com `Date.ISO8601FormatStyle`, helpers `@concurrent nonisolated` no lugar de `Task.detached` e substituição de `DispatchQueue.main.async` / `Timer.scheduledTimer` residuais por `Task` estruturada.

### Corrigido
- **Isolamento de Callbacks em Background (`NowPlayingSystemBridge`, `AppGameControllerManager`)**:
  - Corrigido crash `SIGTRAP` (`_swift_task_checkIsolatedSwift`) quando `MPNowPlayingInfoCenter` / `MPRemoteCommandCenter` ou `GCController` invocavam closures fora da thread principal em modo Swift 6.0.
- **Truncamento de Cabeçalho em Telas Compactas (`HubScreenHeader`)**:
  - Ajustado `minimumScaleFactor(0.68)` + `.allowsTightening(true)` para manter `"VibeHKTask"` legível em `375 pt` (iPhone 16e).

---

## [0.0.18] - 2026-12-24 (Build 18)

Correções definitivas na posse do controle físico (**HUD ↔ CoverFlow**), **auto-scroll horizontal no HUD**, **modo híbrido Touch ↔ Controle**, **navegação espacial 2D uniforme** (zero pulo para `✕` no topo) e **redesign 100% Liquid Glass** da marcação de foco/seleção (proibindo definitivamente wireframe/linha seca).

### Melhorado
- **Foco por Controle 100% Liquid Glass (`LiquidGlassModifiers`, `StreamClientSettingsView`, `StreamSessionView`)**:
  - Redesign completo de `VibeControllerFocusModifier` com 3 estilos nativos (`VibeControllerFocusStyle`: `.glassRow`, `.glassCard` e `.glassCapsule`): material/vidro translúcido, wash delicado, sheen especular superior, halo difuso suave e borda refrativa ultrafina (`<= 0.85 pt`).
  - Padding/respiro unificado (`10×8 pt`) nas linhas de configuração (`Resolução`, `Taxa de Quadros`, `Bitrate`, `Codec de Vídeo`, etc.) e cabeçalho/rodapé full-bleed em iPhone Landscape.
  - Regra permanente registrada em `GEMINI.md`, `ui-liquid-glass-audit/SKILL.md` e como gate bloqueante em `qa-contract-and-ui-gates/SKILL.md`.
- **Navegação Espacial 2D Uniforme (`ControllerMenuNavigator`)**:
  - Suporte nativo a `rows: [[String]]` com clamp estrito no topo/base/bordas (zero wrap aleatório) e `←/→` alternando ajuste de controle ou coluna adjacente.
  - Remoção de botões `✕` / `Fechar` de cabeçalho das listas navegáveis em todas as sheets/overlays (`B / ○` fecha todas de forma uniforme).

### Corrigido
- **Controle Travando no CoverFlow ao Vir do HUD via Combo (`AppGameControllerManager`, `StreamSessionView`)**:
  - `resumeFromStream()` agora sempre reanexa os handlers de UI e analog polling após teardown ou minimização; `returnToCoverFlow()`, `exitToGamesCatalog()` e `.onDisappear` limpam `"stream-hud-nav"` e chamam `clearOverlaySessionForTeardown()`.
- **Auto-Scroll Horizontal na Barra Expandida do HUD (`StreamSessionView`)**:
  - `ScrollViewReader` com `.id(...)` explícito nos botões da linha 2 e `scrollTo(..., anchor: .center)` automático ao navegar para a direita/esquerda.
- **Modo Híbrido Touch ↔ Controle no HUD (`StreamSessionView`)**:
  - Expandir o HUD por toque ativa automaticamente o foco de controle quando há gamepad conectado; recolher ou tocar na superfície de vídeo (`onVideoSurfaceTapWhileHUDFocused`) devolve 100% do controle ao jogo; fechar modais com `isHUDExpanded == true` preserva o foco no HUD.
- **Alinhamento do HUD no macOS (`StreamSessionView`)**:
  - `topHUDHitHeight` expandido sincronizado para `124 pt` no macOS.

---

## [0.0.17] - 2026-12-24 (Build 17)

Navegação **100% controller-friendly** em todos os menus e sheets, **combo universal de controle** para invocar e navegar o HUD da stream (mesmo oculto), botão **`CoverFlow`** no HUD, **cache persistente em disco** de capas com sync incremental, **áudio ambiente e SFX estilo console**, CoverFlow em leque 3D fluido e correção definitiva da rotação **Portrait ↔ Landscape**.

### Adicionado
- **Navegação 100% por Controle em Todos os Menus & Sheets (`ControllerMenuNavigator`)**:
  - Navegação completa (`↑/↓/←/→/A/B/X/Y/LB/RB`) em `StreamClientSettingsView`, `ConnectionSettingsSheet`, `StreamGamesCatalogView`, `StreamClientsAndPinSheet`, `StreamConfigSheet`, `ConnectedDevicesSheet`, `NotificationsCenterSheet`, `AboutView`, `WhatsNewBannerView`, `HostChangelogSheet`, `WakeOnLANSettingsSheet`, `ClipboardSyncSheet`, `DebugMenuSheet` e `HostAuthSheet`.
  - Precedência de prioridades (`modalBarrier = 90` → `modalContent = 110` → `streamHUD = 130` → `streamOverlay = 140`), auto-scroll sincronizado e `ControllerPromptBar` contextual.
- **Combo Universal do Controle p/ HUD da Stream (`GameControllerInputBridge`, `StreamClientConfig`)**:
  - Atalho configurável compatível com Xbox, PlayStation, Nintendo e PC/MFi: padrão **`LB + RB + Menu`** (`L1 + R1 + Options` / `L + R + +`, hold `~300 ms`), mais `L3 + R3`, `LB + RB + View/Share/Select` e `Desativado`.
  - Revela automaticamente o HUD mesmo em modo `.completelyHidden` / `.floatingButtonOnly`, envia pacote neutro para o jogo (evitando botões presos), permite navegar as 2 linhas do HUD (incluindo `Ocultar HUD`) e devolve 100% do gamepad ao jogo ao fechar.
- **Botão `CoverFlow` no HUD da Stream (`StreamSessionView`)**:
  - Botão `CoverFlow` substituindo `Início` no HUD da stream (retorna ao CoverFlow focado no jogo atual).
- **Áudio Ambiente no CoverFlow & Efeitos Sonoros de Console (`ConsoleAudioEngine`)**:
  - Ativos próprios embarcados em `VibeHTask/Resources/Audio/`: `coverflow_ambient.m4a` (loop suave ~34 s) e 8 efeitos `.caf` (`sfx_cover_shift`, `sfx_focus_move`, `sfx_confirm`, `sfx_back`, `sfx_menu_open`, `sfx_menu_close`, `sfx_toggle_on`, `sfx_toggle_off`).
  - `AVAudioSession` `.ambient` + `.mixWithOthers`, fade-in/fade-out automático ao abrir stream/sair do CoverFlow/background e toggles independentes + volume nas configurações.
- **Cache Local Persistente em Disco de Capas (`HostCoverArtworkProvider`)**:
  - Cache em 2 níveis (L1 `NSCache` + L2 disco em `Caches/VibeCoverArtCache/<instanceID>/manifest.json`) com hidratação imediata no boot/`fetchStreamApps()`, revalidação condicional (`If-None-Match` / `If-Modified-Since` / SHA-256 / `304`), poda de órfãs, validação `isSameOrigin` e opção `"Limpar Cache de Capas"`.

### Melhorado
- **CoverFlow em Leque 3D Contínuo & Fluido (`CoverFlowGamesView`)**:
  - Espaçamento compacto/negativo (`-0.14` a `-0.18 * cardWidth`), curva suave de sobreposição, `zIndex` contínuo, elevação `-6 pt` no herói, `±48°` (`perspective: 0.46`) e mola 120 Hz.
- **Acabamento Liquid Glass & Acessibilidade**:
  - Contraste WCAG reforçado em botões `.glassProminent` no iOS 26 e safe area restaurada no `StreamSessionView` iOS.

### Corrigido
- **Transição Portrait ↔ Landscape (`AdaptiveLayout` + Views)**:
  - Corrigida detecção de `isLandscapePhone` / `isRegularLayout` (especialmente em `iPhone 17 Pro Max` horizontal), removidos `.animation(..., value: verticalSizeClass/horizontalSizeClass/isLandscapePhone)` conflitantes, `AnyLayout` no CoverFlow, remoção de `GeometryReader` no backdrop e re-ancoragem silenciosa de `scrolledAppID`.
- **Snapshot Dinâmico & Concorrência (`ControllerMenuNavigator`)**:
  - Atualização dinâmica de `items` / `columnCount` em listas que mudam em tempo real e remoção de `@Sendable` redundante em closures `@MainActor` (zero warnings Swift 6).

---

## [0.0.16] - 2026-12-24 (Build 16)

Modo Controller-Friendly global em toda a navegação, seletor de jogos **CoverFlow 3D** em Liquid Glass 120 Hz, migração definitiva de Bundle Identifier para `com.huntertech.VibeHTask` e compatibilidade com Host v1.4.0 (`../Agents-Repo/handoff/host-to-app.json`).

### Adicionado
- **Modo Controller-Friendly Global (`AppGameControllerManager`, `ControllerPromptBar`, `ContentView`, abas)**:
  - Suporte completo a gamepads físicos (Xbox, PlayStation, Nintendo e genéricos) em toda a navegação do app, abas e modais.
  - `ControllerPromptBar` contextual indicando os atalhos ativos (`A/✕` para selecionar, `B/○` para voltar/fechar, `X/□` para ações secundárias, `Y/△` para hot-plug / opções, `LB/RB` para alternar abas).
  - Modificador `.vibeControllerFocused` e suporte a navegação direcional nos menus e grid de jogos.
- **Seletor de Jogos CoverFlow 3D em Liquid Glass (`CoverFlowGamesView`, `CoverFlowBackdropView`, `HostCoverArtworkProvider`)**:
  - Tela de seleção de jogos com carrossel 3D imersivo em Liquid Glass a 120 Hz ProMotion.
  - Fundo dinâmico da capa do jogo em efeito fosco blur com crossfade suave (`0.42s`).
  - Cache e prefetch compartilhado otimizado (`HostCoverArtworkProvider`) para carregamento instantâneo das capas.
- **Detecção Automática de Controle & Hot-Plug (`AppGameControllerManager`)**:
  - Detecção automática de controle conectado no startup, abrindo diretamente no modo CoverFlow (configurável via `"Iniciar em CoverFlow com controle conectado"`).
  - Toast não intrusivo para hot-plug de controle pós-boot acionado via `Y/△`.
  - Atributo `GCSupportsControllerUserInteraction = true` adicionado em `VibeHTask/Info.plist`.

### Alterado / Nota de Migração
- **Migração de Bundle Identifier (`VibeHTask.xcodeproj`, targets iOS, iPadOS, macOS, watchOS)**:
  - Bundle Identifier migrado de `com.reinaldolopes.VibeHTask` para **`com.huntertech.VibeHTask`** (companion Watch: **`com.huntertech.VibeHTask.watchkitapp`**).
  - No iOS, iPadOS e watchOS o app instala como uma nova aplicação (exigindo nova autenticação/pareamento no Host na 1ª abertura).
  - No macOS o sistema pode solicitar autorização única no Keychain para o item legado `com.thiefxhunter.hktask.device-id`.

### Corrigido
- **Handoff Seguro de `GameController` (`GameControllerInputBridge`, `StreamSessionView`)**:
  - `GameControllerInputBridge.stop()` limpa handlers de gamepad/mouse corretamente.
  - `resumeFromStream()` executa apenas após o teardown real de `StreamSessionView`, eliminando race de controle mudo.
- **Isolamento de Input e Z-Index (`CoverFlowGamesView`, modais)**:
  - Bloqueio total de vazamento de input digital e analógico (~120 Hz) por baixo de CoverFlow e modais via prioridade de pilha e tratamento de eventos de foco.
- **Prevenção de Conflito Fullscreen (`StreamSessionView`)**:
  - Correção de conflito de `.focusable()` / `.onKeyPress` do CoverFlow no macOS durante sessão ativa em fullscreen travado.
- **Estabilidade de Conexão e Caching (`HostCoverArtworkProvider`, `HubDevicesScreenView`)**:
  - Resolução de race em `inFlightTasks` / chave por `instanceID` no `HostCoverArtworkProvider`, melhoria na acessibilidade do botão `Jogar` offline e blindagem com `guard isOnline` em `HubDevicesScreenView`.

---

## [0.0.15] - 2026-12-22 (Build 15)

Persistência inteligente da sessão de stream em segundo plano (30s de tolerância) e botão **Reconectar** contextual na própria tela de stream.

### Adicionado
- **Botão Reconectar na Tela de Stream (`StreamSessionView`)**:
  - Novo overlay **Liquid Glass** (`disconnectedOverlay` / `failedOverlay`) com o botão proeminente **Reconectar** e **Voltar aos Jogos**, exibido exclusivamente quando a conexão cai (`wasDisconnectedByHost` / `.failed`) ou quando o app retorna após expirar o tempo limite em segundo plano (`.stopped`).
  - O app não expulsa mais o usuário da tela de stream em caso de queda de conexão.

### Melhorado
- **Persistência em Segundo Plano & Barra de Status (`StreamSessionView`, `MoonlightSession`, `VideoToolboxRenderer`, `OpusAudioRenderer`)**:
  - Puxar a barra de status, Central de Notificações ou Central de Controle (`.inactive`) não desconecta mais a sessão; apenas solta botões virtuais pressionados para evitar comandos presos.
  - Ao ir para `.background`, o iOS inicia uma `UIBackgroundTaskIdentifier` com tolerância de 30 segundos, pausa o enfileiramento de frames no `AVSampleBufferDisplayLayer` (`setInBackground(true)`) e mantém a conexão e o áudio ativos.
  - Ao retornar ao app dentro da janela de 30 segundos, `resumeFromBackground()` faz flush no renderer se necessário, solicita um IDR keyframe imediato (`LiRequestIdrFrame()`) e reativa o áudio (`resumeIfNeeded()`).

---

## [0.0.14] - 2026-12-21 (Build 14)

Barra de navegação **Liquid Glass** de 6 abas unificada no iOS/iPadOS/macOS (sem aba `More`), correção de alinhamento do pill minimizado e otimização de fluidez **120 Hz ProMotion** no scroll e troca de abas.

### Melhorado
- **Barra de Navegação Liquid Glass de 6 Abas (`ContentView`, `LiquidGlassBottomBar`, `LiquidGlassCategoryPill`)**:
  - iPhone e iPad agora utilizam a barra flutuante `LiquidGlassBottomBar` com todas as 6 abas (`Início`, `Stream`, `Controle`, `Mídia`, `Dispositivos`, `Sistema`), eliminando o agrupamento em `More` (`...`).
  - Removido `.scaleEffect` sobre o container `GlassEffectContainer` no estado colapsado, substituindo por padding horizontal real para manter os 6 ícones simétricos e a lente de seleção 100% centralizada dentro da cápsula.
- **Fluidez 120 Hz ProMotion (`ScrollReactiveModifiers`, `ContentView`, `LiquidGlassBottomBar`)**:
  - Isolamento do estado de colapso da barra inferior (`HubChromeScrollModel` + `HubBottomChromeOverlay`) e caixa de rastreamento não-`@Observable` (`HubScrollTrackerBox`), eliminando re-renders do `ScrollView` durante o arraste.
  - Remoção de sombras offscreen sobre `.glassEffect` vivo e remoção do `BottomGlassScrollScrim` escuro atrás da barra inferior em retrato e paisagem.
- **Limpeza de UI (`HubSystemScreenView`)**:
  - Removido o botão e o modal redundante de **Dispositivos** dentro da aba **Sistema**, centralizando o gerenciamento na aba dedicada **Dispositivos**.

---

## [0.0.13] - 2026-12-21 (Build 13)

Nova aba dedicada **Dispositivos** em **Liquid Glass** na barra de navegação principal (antes de **Sistema**) e gerenciamento completo de clientes de streaming **Vibepollo / Moonlight** e dispositivos da **API Host**.

### Adicionado
- **Aba Dedicada Dispositivos (`HubDevicesScreenView`, `HubScreenTab`, `ContentView`, `LiquidGlassBottomBar`)**:
  - Nova aba `.devices` (**Dispositivos**, SF Symbol `laptopcomputer.and.iphone`, cor semântica `.blue`) na barra de navegação principal antes de **Sistema** (`TabView` no iOS/iPadOS e `LiquidGlassBottomBar` no macOS).
  - Layout **Liquid Glass** com KPIs Bento (`Streaming`, `Ativos Recentes`, `Total Host`, `Banidos`), filtro rápido (`Todos`, `Streaming`, `API Host`), cartão de pareamento por PIN (`POST /api/stream/pin` com `pin` e `name` opcional) e grid responsivo de 2 colunas no iPad e macOS.
- **Gerenciamento Completo de Clientes Vibepollo / Moonlight (`HostModels`, `TrainerHubStore`, `TrainerClient`, `ConnectedDevicesSheet`)**:
  - Decodificação resiliente de `GET /api/stream/clients` (`named_certs`) com preservação sem perdas (`JSONValue`) de `do`, `undo`, `config_overrides`, `hdr_profile`, `output_name_override`, `virtual_display_mode`, `virtual_display_layout` e `enable_legacy_ordering`.
  - Ações rápidas: Habilitar/Desabilitar (`POST /api/stream/clients/update`), Desconectar (`POST /api/stream/clients/disconnect`), Desparear (`POST /api/stream/clients/unpair`), Desparear Todos (`POST /api/stream/clients/unpair-all`) e sheet **Permissões & Opções** com edição de `name`, `display_mode`, bitmask `perm` (`uint32`) e flags booleanas.
- **Ícones SF Symbols por Dispositivo (`DeviceIconResolver`)**:
  - Resolução automática de ícones (`applewatch`, `ipad`, `iphone`, `visionpro`, `appletv`, `gamecontroller`, `desktopcomputer`, `laptopcomputer`) para clientes de streaming e dispositivos da API Host.

---

## [0.0.12] - 2026-12-20 (Build 12)

Correções críticas para o **Trackpad Remoto** no iPhone/iPad e para a **sessão de stream em fullscreen no macOS**.

### Corrigido
- **Trackpad & Teclado Remoto (`TrainerClient`)**:
  - `makeEndpointURL(path:queryItems:)` agora utiliza `hubStore?.activeHostBaseURL` para `/api/mouse`, `/api/type` e perfis gerenciados pelo Host, corrigindo comandos que falhavam silenciosamente quando a rota ativa usava HTTPS, Tailscale, DNS customizado ou porta deslocada.
- **Fullscreen & HUD no macOS (`StreamSessionView`)**:
  - `configureMacStreamWindow(entering: true)` agora aplica `.fullSizeContentView`, `titlebarAppearsTransparent = true`, `titlebarSeparatorStyle = .none` e `backgroundColor = .black`, eliminando a barra cinza superior na janela de stream.
  - `topHUDContainer` e os controles flutuantes da HUD foram movidos para dentro do `ZStack` com `zIndex(20)` / `zIndex(25)` acima da camada de vídeo (`AVSampleBufferDisplayLayer`).

---

## [0.0.11] - 2026-12-20 (Build 11)

**Localização completa** para **Português (Brasil)**, **English** e **Español** em todas as plataformas Apple, **sincronização de idioma com o VibeHKTask Host** e **documentação multilíngue** no repositório.

### Adicionado
- **Localização Completa (`Localizable.xcstrings`, `InfoPlist.xcstrings` — iOS, iPadOS, macOS & watchOS)**:
  - Tradução completa de 922 strings no app principal e 52 strings no `VibeHTask Watch` para **English (`en`)** e **Español (`es`)**, mantendo **Português (`pt-BR`)** como idioma base.
  - Detecção automática pelo idioma do sistema com suporte nativo a override por app em **Ajustes → VibeHKTask → Idioma** no iOS/iPadOS e **Ajustes do Sistema → Idioma e Região** no macOS.
- **Card de Idioma & Sincronização com o Host (`AboutView`, `TrainerHubStore`, `HostModels`)**:
  - Novo card **Idioma do Aplicativo** em **Sistema → Sobre** com atalho direto para os Ajustes do iOS / Idioma e Região do macOS.
  - Suporte ao contrato `GET /api/health` (`language`, `effectiveLanguage`) e `POST /api/settings/language` (`auto`, `pt`, `en`, `es`) para alterar o idioma do **VibeHKTask Host** no Windows direto do app.
- **Documentação Multilíngue no GitHub (`README.md`, `README.pt-BR.md`, `README.es.md`)**:
  - `README.md` em inglês como entrada padrão internacional, acompanhado de `README.pt-BR.md` e `README.es.md` com seletor de idiomas no topo.

---

## [0.0.10] - 2026-12-20 (Build 10)

**Home redesenhada** com botão hero `Jogos`, **layout responsivo** para iPad e iPhone Landscape, **polimento visual** em Sobre e Novidades, abertura instantânea da janela de stream, mouse indireto natural e estabilidade do **Menu Energia**.

### Melhorado
- **Home Redesenhada & Botão Hero `Jogos` (`TrainerHubView`, `StreamGamesCatalogView`, `ContentView`)**:
  - Novo botão circular **Jogos** em destaque na Home com alinhamento uniforme dos controles laterais e reset automático do catálogo de jogos ao clicar em **Jogos**.
  - Cabeçalho compacto na horizontal com controles de **Energia/Bloquear** centralizados e atalhos independentes na toolbar com **Liquid Glass**.
- **Layout Responsivo iPad & iPhone Landscape (`NowPlayingMediaCard`, `TrackpadView`)**:
  - Aba **Mídia** no iPad dividida em **50% / 50%** (Player + Volume do Windows).
  - Aba **Controle / Trackpad** no iPad expandida em largura total.
  - Aba **Mídia** no iPhone Landscape com capa *full-bleed* em degradê lateral e Volume centralizado sem lacunas.
- **Polimento Visual (`AboutView`, `WhatsNewBannerView`)**:
  - Alinhamento pareado dos cards de **Autoria** e **Repositórios** na tela **Sobre**.
  - Botão **Continuar** flutuante limpo na tela de **Novidades**, sem linhas retangulares.
- **Abertura Instantânea da Stream (`StreamSessionView`, `TrainerHubStore`, `StreamGamesCatalogView`)**:
  - Ao iniciar um jogo do zero ou tocar em **Retomar**, a janela de vídeo abre imediatamente exibindo o progresso em etapas (*Validando sessão*, *Preparando no Windows*, *Negociando vídeo e áudio*), sem travar o usuário na tela anterior.
- **Mouse Indireto Natural (`StreamSessionView` / `VideoLayerHostUIView`)**:
  - Curva de aceleração recalibrada para movimento natural e proporcional ao dedo (`1,0x` em movimentos lentos/precisos até `~2,2x` em arrastes rápidos).

### Corrigido
- **Menu Energia na Home (`TrainerHubView`)**:
  - `HostQuickShortcutsHeaderBar` agora conforma com `Equatable` (comparando apenas estados primitivos e ignorando closures) e é invocado com `.equatable()`, eliminando o *flickering* do menu aberto durante os ticks de telemetria em tempo real.
- **Barra de Navegação na Horizontal & Pílula Retomar (`NowPlayingMediaCard`, `ContentView`)**:
  - Desativados o encolhimento automático (`.tabBarMinimizeBehavior(.never)`) e o acessório flutuante inferior na horizontal do iPhone para eliminar piscadas e saltos da barra de navegação ao alternar entre **Início** e **Stream**.
  - Reduzida a altura da arte e o espaçamento vertical do card de reprodução embutido no iPhone, elevando o card de **Volume do Windows** acima da pílula `tabViewBottomAccessory` (**Retomar**) com `bottomBarInset` dinâmico (`82 pt` quando ativo).

---

## [0.0.9] - 2026-12-20 (Build 9)

Polimento visual no **seletor de rota no macOS**.

### Corrigido
- **Seletor de Rota no macOS (`TrainerHubView`)**:
  - Aplicados `.buttonStyle(.plain)` e `.menuIndicator(.hidden)` no `Menu` `Rota: Auto`, eliminando a borda retangular externa e o chevron duplicado do AppKit no macOS.

---

## [0.0.8] - 2026-12-20 (Build 8)

Melhorias de **ergonomia e precisão** na stream, na tela inicial e no **Companion watchOS**, além de correção no disparo da tela de Novidades.

### Melhorado
- **Mouse Indireto na Stream (`StreamSessionView` / `VideoLayerHostUIView`)**:
  - Acumulação por evento e curva de aceleração proporcional à velocidade do dedo (`1,15x` em movimentos lentos até `~3,8x` em arrastes rápidos), eliminando a sensação de lentidão/atraso ao arrastar.
- **Botão Flutuante do HUD (`FloatingHUDRevealButtonView`)**:
  - Posição normalizada persistida via `@AppStorage` (lembra o último local onde foi solto em retrato, paisagem ou janela redimensionada) e margens seguras ampliadas para não acionar o ajuste de escala/janela do iPadOS e macOS.
- **Seletor de Rota na Home (`TrainerHubView`)**:
  - Pílula horizontal `Auto | LAN | Tailscale` substituída por menu nativo compacto (`Rota: Auto`), eliminando cliques acidentais no Tailscale durante a rolagem vertical da tela inicial.

### Corrigido
- **Tela de Novidades (`ContentView`)**:
  - Removido o disparo tardio em `.onChange(of: scenePhase)` que fazia o modal de Novidades aparecer apenas ao baixar/fechar a Central de Notificações do iOS; agora avalia de forma determinística na janela de boot logo após a splash.
- **Companion watchOS (`WatchMediaView`, `WatchContentView`, `WatchHubStore`, `WatchSyncBridge`)**:
  - Conteúdo da aba **Mídia** envolvido em `ScrollView` para não sobrepor o título de navegação `"Mídia"`.
  - Aba, payload (`activeGame`) e comandos de **Trainer** bloqueados e ocultos no Apple Watch quando `isTrainerFeaturesEnabled == false` (regra adicionada também como gate bloqueante no QA).

---

## [0.0.7] - 2026-12-20 (Build 7)

Correção de responsividade no **modo mouse indireto** e fluidez no **botão flutuante do HUD** durante o stream.

### Corrigido
- **Modo Mouse Indireto (`StreamSessionView` / `VideoLayerHostUIView`)**:
  - Ao clicar e segurar por `0,18s`, o botão esquerdo (`onMouseButton(true, 1)`) é acionado imediatamente com feedback tátil e cancela o timer de clique direito (`0,50s`), permitindo selecionar vários ícones sem atraso nem bloqueio.
- **Botão Flutuante do HUD (`FloatingHUDRevealButtonView`)**:
  - Isolado em subview própria com `coordinateSpace` fixo (`.named("StreamHUDRevealSpace")`), transação sem animação implícita durante o arraste e remoção de `.contextMenu` concorrente — eliminando ghosting e travamentos ao mover o ícone de olho.

---

## [0.0.6] - 2026-12-20 (Build 6)

Correção de estabilidade nas animações de **abertura (Splash)** e **botões de refresh**.

### Corrigido
- **Botões de Refresh (`VibeRefreshSpinIcon`)**:
  - Substituído o loop em `Task` (que capturava `isSpinning` por valor e causava giro contínuo infinito) por `TimelineView(.animation(paused: !isAnimating))` controlado via `@State`, girando a `0,42 s/volta` em 120 Hz apenas durante a atualização e funcionando corretamente também nos botões circulares Liquid Glass da aba **Mídia**.
- **Animação de Abertura (`AppSplashOverlayView`)**:
  - Removida a montagem antecipada das 5 abas durante o giro inicial da splash, mantendo a Main Thread livre para o anel girar a 120 Hz sem travar até a transição.

---

## [0.0.5] - 2026-12-20 (Build 5)

Atualização focada em **fluidez real a 120 Hz (ProMotion)**, **animação de giro ágil em todos os botões de refresh** e **abertura contínua sem tela parada**. Compatível com **VibeHKTask-Host `v1.4.0+`**.

### Melhorado
- **Fluidez ProMotion 120 Hz em iOS, iPadOS e macOS**:
  - Adicionado `CADisableMinimumFrameDurationOnPhone = true` em `Info.plist` para liberar 120 Hz nativos no iPhone.
  - Eliminados re-renders por pixel de `ContentView` durante o scroll (`ScrollReactiveModifiers` agora propaga apenas transições discretas `isAtTop`/`isCollapsed` e usa `.visualEffect` no header).
  - Adicionado cache em memória thread-safe (`OSAllocatedUnfairLock`) em `KeychainTokenStore`, eliminando XPC síncrono (`SecItemCopyMatching`) na Main Thread durante `View.body`.
  - Reduzido overdraw de GPU: `AmbientGamingBackdrop` fixo e rasterizado com `.drawingGroup()`, sombra de `VibeGlassCardModifier` restrita à forma de fundo, substituição de `TimelineView` 30 Hz por 1 Hz em `NowPlayingMediaCard`, remoção do `.blur(radius: 64)` em tempo real na aba Mídia e remoção de `.animation` em containers raiz.
  - Movidos decodificação/downsampling de imagens (`AuthenticatedHostImage`, `MediaArtworkLoader`, `CurrentGamePresenceCard`), JSON decoding de polls (`TrainerHubStore`), envio Watch (`WatchSyncBridge`) e cálculo coalescido do trackpad (`TrackpadMoveDispatcher`) para fora de `@State` / Main Thread, além de `AVAudioSession` e `MPNowPlayingInfoCenter` sob demanda em `NowPlayingSystemBridge`.
- **Animação de Giro Rápida nos Botões de Refresh**:
  - Criado `VibeRefreshSpinIcon` com rotação contínua de `0,42 s/volta` em 120 Hz, aplicado em todos os botões de atualizar e sincronizar (`TrainerHubView`, `StreamGamesCatalogView`, `StreamingControlCard`, `NowPlayingMediaCard`, `TelemetryDashboardView`, `HubNetworkGlassView`, `NotificationsCenterSheet`, `ClipboardSyncSheet`, `ConnectedDevicesSheet`, `DebugMenuSheet` e `ContentView`).

### Corrigido
- **Animação de Abertura (`AppSplashOverlayView`)**:
  - Corrigida captura estática de `isLoadingFinished` usando `@Binding`, evitando espera fixa até o timeout de `4,5 s` após o carregamento concluir.
  - Removida a pausa antecipada do `TimelineView` e sleeps mortos antes da saída: o anel gira continuamente até o final do crossfade (`isExiting`) para a tela inicial já pré-montada nos bastidores.

---

## [0.0.4] - 2026-12-20 (Build 4)

Revisão e refatoração completa de UI/UX **SwiftUI Liquid Glass 26** em todas as plataformas suportadas (**iPhone Portrait/Landscape**, **iPad Portrait/Landscape**, **macOS Hub & Fullscreen travado** e **Companion watchOS**), acompanhada da **Área de Transferência bidirecional** (`/api/clipboard`) e validação visual real em simulador e Xcode Previews. Compatível com **VibeHKTask-Host `v1.4.0+`**.

### Adicionado
- **Área de Transferência Bidirecional (`/api/clipboard`)**:
  - Novo `ClipboardSyncService` e `ClipboardSyncSheet` para envio/recebimento de texto, imagens e arquivos entre iOS/iPadOS/macOS e o Host Windows (com `Cache-Control: no-store` e limites de 2/10/25 MB).
- **Design System Centralizado (`VibeDesignTokens`, `VibeHostUIState` & `WatchDesignTokens`)**:
  - Escala unificada de raios (`12/16/22/28 pt`), espaçamentos (`4/8 pt`), sombras contidas (`<= 0.14`), hitboxes mínimos `>= 44×44 pt` (`.vibeMinTouchTarget()`) e helper `VibeHostUIState` garantindo higiene de estado offline / HTTP `401` em todo o app.
  - `WatchGlassContainer` (`GlassEffectContainer`) e `.watchGlassCapsule()` para o Companion watchOS 26.

### Melhorado
- **Hierarquia Liquid Glass Nativa ("Anti-IA") nas 5 Abas e Modais**:
  - Removido vidro-sobre-vidro em `LiquidGlassCategoryPill`, `LiquidGlassBottomBar`, `NowPlayingMediaCard`, `VibeGlassCardModifier`, `inStreamKeyboardBar` e `ClipboardSyncSheet` (overlay de stream no macOS).
  - Unificados cabeçalhos (`HubScreenHeader`), `.monospacedDigit()` em métricas/telemetria/stream, `.adaptiveMacGroupedFormBackground()` em todos os modais macOS e textos 100% em Português (Brasil).
- **Adaptação Real por Plataforma (iPhone 375 pt, iPad Regular & macOS Desktop)**:
  - Grids Bento de 2 colunas em largura regular para `Mídia` (player + volume lado a lado), `Rede`, `Alertas` e `Sobre`, além de deck centralizado no `TrackpadView` (`maxWidth: 820`) e alturas uniformes no catálogo de jogos (`StreamGamesCatalogView`).
  - Ocultados controles exclusivos de toque (`Modo de Toque`, `Controles Virtuais`, `Trackpad`/`Toque Direto`) no macOS e corrigido alinhamento de switches e menus em `StreamClientSettingsView`.
- **Companion `watchOS`**:
  - Resolvido conflito entre `.digitalCrownRotation` e `ScrollView` no `WatchMediaView`, adicionados `accessibilityLabel` em PT-BR, Dynamic Type e tratamento unificado de `401`/`403 device_banned` sem requisições duplicadas em `WatchHubStore`.

### Corrigido
- **Higiene Offline & HTTP `401` / Banimento (`403`)**:
  - Eliminados todos os badges, cadeados HTTPS e seleções verdes falsas quando o Host está offline, em `forceOffline` ou bloqueado em `401` (`TrainerHubView`, `ConnectionSettingsSheet`, `HostAuthSheet`, `ConnectedDevicesSheet`, `NotificationsCenterSheet`, `NowPlayingMediaCard`, `HubNetworkGlassView`, `AboutView` e `WatchNotificationsView`), além da limpeza de estado stale (`clipboard*` e `connectedDevices*`) em `TrainerHubStore`.
- **Contraste, Vibrancy & Layout no iOS/iPadOS/macOS 26**:
  - Corrigidos botões verde-sobre-verde e ciano-sobre-ciano em `StreamingControlCard` e truncamento do resumo de stream no iPad via `WrappingFlowLayout`.
  - Corrigida anulação de vibrancy de `.secondary` causada por `.clipShape` antes de `.vibeGlassCard` no player `Mídia` e expansão vertical indevida de `Label` dentro de `LabeledContent` no `Form` agrupado do iPadOS 26 (`ConnectionSettingsSheet`).
  - Corrigido alinhamento da lente de `LiquidGlassCategoryPill` no 1º frame com `GeometryReader` síncrono e separado `scrollMetricsByTab` por aba no `TabView`.
- **Safe Areas, Controle Xbox Multitouch & macOS Fullscreen**:
  - `floatingHUDRevealButton` e Controle Xbox em Landscape agora respeitam `safeAreaInsets` (sem colidir com Dynamic Island, notch ou home indicator), com hitboxes `>= 44×44 pt` em Portrait.
  - Sincronizada a faixa superior de reexibição de cursor local (`topHUDHitHeight`: `58 pt` compacta / `112 pt` expandida) em `VideoLayerHostNSView` no macOS fullscreen travado.
  - Corrigido fallback de `WatchCertificateDelegate` para exigir `!trustedHosts.isEmpty && trustedHosts.contains(host)`.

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
