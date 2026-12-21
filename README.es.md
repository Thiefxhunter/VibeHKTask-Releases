<p align="center">
  <strong>🌐 Idioma:</strong>
  <a href="./README.md">English</a> •
  <a href="./README.pt-BR.md">Português (Brasil)</a> •
  <strong>Español</strong>
</p>

<p align="center">
  <img src="screenshots/banner-showcase.png" alt="VibeHKTask — Multi-Device Liquid Glass Showcase" width="100%" />
</p>

<h1 align="center">VibeHKTask</h1>

<p align="center">
  <strong>Cliente nativo Apple (iOS • iPadOS • macOS • watchOS) y Companion App para PC Windows con Vibepollo + MoonlightCore</strong>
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
  <a href="https://github.com/Thiefxhunter/VibeHKTask-Releases/releases/tag/v0.0.12"><strong>⬇️ Descargar v0.0.12</strong></a> •
  <a href="#-instalación"><strong>📲 Guía de Instalación</strong></a> •
  <a href="#-en-acción"><strong>🎬 En Acción</strong></a> •
  <a href="./CHANGELOG.md"><strong>📋 Changelog</strong></a>
</p>

---

**VibeHKTask** no es solo otro cliente de Moonlight. Trabaja en conjunto con **[VibeHKTask-Host](https://github.com/Thiefxhunter/VibeHKTask-Host)** en Windows para convertir tu iPhone, iPad, Mac y Apple Watch en un control completo del PC: enciende el equipo mediante Wake-on-LAN, abre juegos directamente con el perfil adecuado de resolución/FPS/HDR, controla Spotify y el volumen desde Dynamic Island, usa el iPhone como trackpad de 120 Hz fuera del stream y cambia de dispositivo sin cerrar el juego.

---

## ⚡ Qué hace VibeHKTask que ningún otro fork de Sunshine/Vibepollo hace

| Función | Moonlight / Forks Estándar | VibeHKTask + Host |
| :--- | :--- | :--- |
| **📊 Telemetría en el Hub e In-Game** | Solo estadísticas básicas de red/decodificación dentro del stream | CPU, GPU, VRAM, temperatura, vatios, FPS, frametime y espacio en disco en el Hub y en una píldora discreta en el juego |
| **🎵 Medios en Dynamic Island / Centro de Control** | No existe | Spotify y reproductores de Windows integrados nativamente en la Pantalla de Bloqueo, Centro de Control y Dynamic Island |
| **🖱️ Trackpad 120 Hz + Teclado fuera del stream** | Solo funciona con una sesión de video abierta | Trackpad ProMotion 120 Hz (con arrastre, clic derecho y desplazamiento con 2 dedos) y teclado completos sin abrir video |
| **🔄 Handoff fluido + Pantalla Virtual + Restauración** | Cerrar y reabrir manualmente; riesgo de quedarse en el monitor virtual | Cambia de Mac → iPad → iPhone sin cerrar el juego, ajustando resolución/FPS/HDR bajo demanda y con botón seguro **Restaurar Monitores** |
| **✨ RTX HDR en vivo** | Requiere configurar antes o reiniciar | Activa y desactiva RTX HDR en tiempo real durante la sesión |
| **🔐 Control del Daemon y PIN en la app** | Requiere abrir el navegador en el puerto web del host | Inicia, detiene, reinicia Vibepollo, empareja clientes con PIN de 4 dígitos y desconecta sesiones directo desde la app |
| **🎮 HUD de 3 estados + Xbox multitáctil** | Barra fija o botones simples | HUD ocultable (completo, botón flotante reposicionable o 100% oculto) + control Xbox UIKit multitáctil respetando safe area/notch |
| **🖥️ macOS Fullscreen bloqueado Retina 1:1** | Ventana común con barra y escala aproximada | Fullscreen bloqueado sin arrastre accidental, cursor local oculto alineado 1:1 y video en escala Retina nativa sin cola de frames |
| **🛡️ Entrada UAC / Winlogon** | Se bloquea en la pantalla de administrador o bloqueo | Toque, trackpad, desplazamiento y teclado siguen funcionando en UAC y en la pantalla de inicio de sesión de Windows |
| **📡 Descubrimiento UDP `instanceId` + Ruta Híbrida** | Falla cuando cambia la IP o exige cambiar el host manualmente | Descubrimiento UDP (`8764`) inmune a DHCP y cambio transparente entre LAN y Tailscale (`Auto → LAN → Tailscale`) sobre HTTPS/TLS |
| **⌚ Apple Watch Companion** | No existe | App nativa en Apple Watch (`VibeHTask Watch`) para estado del PC, medios, energía y accesos rápidos en la muñeca |
| **📱 Pestaña Dedicada Dispositivos y Barra Liquid Glass de 6 Pestañas** | Ajustes dispersos o menú `More` estándar de 5 pestañas | Barra flotante Liquid Glass unificada con 6 pestañas (`Inicio`, `Stream`, `Control`, `Media`, `Dispositivos`, `Sistema`), desplazamiento ProMotion de 120 Hz, emparejamiento PIN y permisos completos de clientes Vibepollo/Host |

---

## 🎬 En Acción

<p align="center">
  <img src="screenshots/gifs/iphone-hub-tour.gif" alt="Tour Liquid Glass en iPhone" width="24%" />
  &nbsp;&nbsp;
  <img src="screenshots/gifs/ipad-multitask.gif" alt="iPad Landscape Liquid Glass" width="38%" />
  &nbsp;&nbsp;
  <img src="screenshots/gifs/ingame-hud.gif" alt="HUD de 3 estados y Control Xbox (Mockscreen)" width="34%" />
</p>

<p align="center">
  <sub><i>Izquierda: desplazamiento y refracción Liquid Glass en iPhone • Centro: iPad en Horizontal (Inicio, Medios 50/50, Control, Sistema) • Derecha: HUD de 3 estados y Control Xbox multitáctil</i></sub>
</p>

---

## 📸 Capturas de Pantalla

> Todas las capturas siguientes muestran la interfaz **Liquid Glass** de la versión **v0.0.12** en cada dispositivo.

### iPhone
| Inicio | Stream y Catálogo | In-Game (HUD y Xbox) | Medios | Sistema y Red |
| :---: | :---: | :---: | :---: | :---: |
| <img src="screenshots/iphone-home.png" alt="iPhone Inicio" width="175" /> | <img src="screenshots/iphone-stream.png" alt="iPhone Stream y Catálogo" width="175" /> | <img src="screenshots/iphone-ingame.png" alt="iPhone In-Game" width="175" /> | <img src="screenshots/iphone-media.png" alt="iPhone Medios" width="175" /> | <img src="screenshots/iphone-network.png" alt="iPhone Sistema y Red" width="175" /> |

### iPad
| Inicio | Medios (50% / 50%) | Control (Ancho Completo) |
| :---: | :---: | :---: |
| <img src="screenshots/ipad-home.png" alt="iPad Inicio" width="280" /> | <img src="screenshots/ipad-media.png" alt="iPad Medios" width="280" /> | <img src="screenshots/ipad-control.png" alt="iPad Control" width="280" /> |

### macOS y Apple Watch
| macOS Hub | watchOS Companion |
| :---: | :---: |
| <img src="screenshots/macos-home.png" alt="macOS Hub Liquid Glass" width="540" /> | <img src="screenshots/watchos-home.png" alt="watchOS Companion" width="190" /> |

---

## 📋 Requisitos

- **iPhone / iPad**: iOS / iPadOS `26.0+`
- **Mac**: macOS `26.0+` (Apple Silicon o Intel)
- **Apple Watch** *(opcional)*: watchOS `26.0+` (instalado automáticamente junto con la app de iPhone)
- **PC Windows**: **[VibeHKTask-Host](https://github.com/Thiefxhunter/VibeHKTask-Host)** ejecutándose en Windows con **Vibepollo** configurado

---

## 📲 Instalación

Descarga los archivos oficiales de la versión actual en la página de lanzamientos:
👉 **[VibeHKTask Releases — v0.0.12](https://github.com/Thiefxhunter/VibeHKTask-Releases/releases/tag/v0.0.12)**

---

### 🖥️ macOS (`VibeHKTask-macOS-v0.0.14.zip`)

1. Descarga el archivo **`VibeHKTask-macOS-v0.0.12.zip`** en la [página del lanzamiento v0.0.12](https://github.com/Thiefxhunter/VibeHKTask-Releases/releases/tag/v0.0.12).
2. Haz doble clic en el `.zip` para extraerlo y arrastra **`VibeHTask.app`** a la carpeta **`/Applications`** (Aplicaciones).
3. Como la app se distribuye fuera de la Mac App Store y sin notarización de Apple, Gatekeeper puede bloquear el primer inicio. Para permitirlo:
   - **Por Finder**: haz **clic derecho** (o `Control + clic`) en `/Applications/VibeHTask.app` → **Abrir** → confirma en **Abrir**. *(En macOS Sequoia/Tahoe, si solo aparece "Mover al Basurero", ve a **Ajustes del Sistema → Privacidad y Seguridad**, baja hasta el aviso de `VibeHTask` y haz clic en **Abrir de todos modos**).*
   - **O por Terminal** *(más rápido)*:
     ```bash
     xattr -cr /Applications/VibeHTask.app
     ```
4. En el primer inicio, autoriza el permiso de **Red Local** cuando macOS lo solicite.

---

### 📱 iOS / iPadOS (`VibeHKTask-iOS-v0.0.14.ipa`)

El archivo **`VibeHKTask-iOS-v0.0.12.ipa`** ya incluye la app de **Apple Watch (`VibeHTask Watch`) integrada**. Elige cualquiera de los métodos de sideload siguientes:

#### Opción 1: Sideloadly (Windows o Mac — más sencillo para empezar)
1. Instala [Sideloadly](https://sideloadly.io/) en Windows o Mac y conecta el iPhone/iPad por cable USB (o Wi-Fi si ya está emparejado).
2. Descarga **`VibeHKTask-iOS-v0.0.12.ipa`** y arrástralo a la ventana de Sideloadly.
3. Ingresa tu **Apple ID** (la cuenta gratuita expira cada **7 días**; la cuenta Apple Developer de pago dura **1 año**).
4. Haz clic en **Start** y espera a que termine la instalación en el dispositivo.
5. En el iPhone/iPad, ve a **Ajustes → General → Gestión de VPN y dispositivos**, toca tu Apple ID en *App de desarrollador* y toca **Confiar**.

#### Opción 2: SideStore / AltStore (renovación automática sin PC)
1. Configura [SideStore](https://sidestore.io/) (recomendado — funciona directo en el iPhone sin necesitar PC tras la configuración inicial) o [AltStore](https://altstore.io/) en tu dispositivo.
2. Descarga **`VibeHKTask-iOS-v0.0.12.ipa`** en Safari / app Archivos del iPhone o iPad.
3. Abre **SideStore** (con la VPN WireGuard/StosVPN activa) o **AltStore**, ve a la pestaña **My Apps**, toca **`+`** y selecciona el `.ipa` descargado.
4. La app se firmará e instalará directamente en el dispositivo, con renovación automática antes de los 7 días.

#### Opción 3: Feather (firma en el dispositivo con certificado propio)
1. Si usas un certificado de desarrollador `.p12` + `.mobileprovision` propio en [Feather](https://github.com/khcrysalis/Feather), importa **`VibeHKTask-iOS-v0.0.12.ipa`** en la biblioteca de Feather.
2. Toca para firmar usando tu certificado y selecciona **Install** para instalar directo en iOS/iPadOS.

#### Opción 4: iLoader (Windows o Mac)
1. Descarga y abre **iLoader** en tu computadora con el iPhone/iPad conectado.
2. Carga el archivo **`VibeHKTask-iOS-v0.0.12.ipa`**, ingresa las credenciales de firma solicitadas e inicia la instalación.
3. Si es tu primera firma con cuenta gratuita, activa la confianza del perfil en **Ajustes → General → Gestión de VPN y dispositivos**.

> ⚠️ **Permiso obligatorio en el primer inicio:** al abrir **VibeHKTask** por primera vez en iOS o iPadOS, **toca Permitir para "Red Local"**. Sin este permiso, la app no puede descubrir tu PC por UDP (`8764`) ni conectarse por LAN o Tailscale.

---

## 🙏 Créditos y Agradecimientos

**VibeHKTask** existe gracias a la comunidad open-source que construyó la base del streaming moderno:

- **[Moonlight](https://github.com/moonlight-stream)** (`moonlight-common-c` & `moonlight-ios`) — protocolo cliente, transporte RTSP/ENet, entrada remota y decodificación de baja latencia (`MoonlightCore`).
- **[Sunshine](https://github.com/LizardByte/Sunshine)** (LizardByte) — el servidor open-source que dio origen a todo este ecosistema.
- **[Apollo](https://github.com/ClassicOldSong/Apollo)** (ClassicOldSong) — pantalla virtual integrada, control de permisos por cliente y base de los forks modernos.
- **[Vibepollo](https://github.com/Nonary/Vibepollo)** (Nonary y colaboradores) — evolución del host en Windows con pantalla virtual bajo demanda, RTX HDR y optimizaciones de baja latencia.
- **[Opus](https://opus-codec.org/)** (Xiph.Org Foundation), **[ENet](http://enet.bespin.org/)** (Lee Salzman) y **[OpenSSL](https://www.openssl.org/)**.

---

## 👤 Autor y Licencia

Desarrollado por **Reinaldo Lopes** ([@Thiefxhunter](https://github.com/Thiefxhunter)).  
Distribuido bajo la licencia **BSD 3-Clause**.
