<div align="center">

🇺🇸 [English](README.md) | 🇪🇸 **Español**

# 🏠 Home Assistant Companion para Windows (x86 / 32-bit)

**Dale una segunda vida a PCs y tablets Windows de 32 bits como paneles de control y terminales completos de Home Assistant mediante la integración oficial `mobile_app`.**

*Incluye motor Chromium 108 integrado y puente nativo `.NET Framework 4.0` x86 sin requerir WebView2 externo.*

[![Último Release](https://img.shields.io/github/v/release/dariogemi/home-assistant-companion-windows-x86?color=0EA5E9&label=Release)](https://github.com/dariogemi/home-assistant-companion-windows-x86/releases/latest)
[![Descargas](https://img.shields.io/github/downloads/dariogemi/home-assistant-companion-windows-x86/total?color=10B981&label=Descargas)](https://github.com/dariogemi/home-assistant-companion-windows-x86/releases/latest)
[![Arquitectura](https://img.shields.io/badge/Arq-Windows%20x86%20(32--bit)-0078D6?logo=windows&logoColor=white)](#-compatibilidad-y-validación)
[![Home Assistant](https://img.shields.io/badge/Home%20Assistant-mobile__app-18BCF2?logo=homeassistant&logoColor=white)](#-funcionalidades)
[![WebView2](https://img.shields.io/badge/WebView2%20Externo-No%20Requerido-F59E0B)](#-requisitos)
[![SHA-256 Verificado](https://img.shields.io/badge/Instalador-SHA--256%20Verificado-6366F1)](#-descarga-y-verificación-sha-256)

</div>

> **Distribución:** este repositorio público publica documentación oficial e **instaladores binarios compilados** en [GitHub Releases](https://github.com/dariogemi/home-assistant-companion-windows-x86/releases). No publica el código fuente.
>
> **Proyecto independiente:** no es un producto oficial de Home Assistant ni está afiliado, respaldado o mantenido por Nabu Casa. Utiliza la integración oficial `mobile_app` de Home Assistant.

---

## 🎯 Por qué existe este proyecto

Los clientes modernos suelen abandonar el soporte de 32 bits (`x86`) o exigir Edge WebView2, dejando atrás tablets y equipos antiguos con Windows 8 / 8.1 / 10. **Home Assistant Companion para Windows (x86)** empaqueta su propio Chromium 108 y puente nativo `.NET 4.0` x86 para reutilizar ese hardware como paneles, terminales de Assist y nodos con sensores en tiempo real.

| Capacidad | **HA Companion Windows (x86)** | Pestaña navegador | HASS.Agent | App móvil oficial |
| :--- | :---: | :---: | :---: | :---: |
| **Windows 8+ 32-bit / Tablets antiguas** | ✅ | Navegadores dejan Win 8 | Enfoque 64-bit / .NET 6+ | ❌ (Android/iOS) |
| **Sin WebView2 externo** | ✅ (Chromium 108 incluido) | N/A | App aparte | N/A |
| **Menú nativo `window.externalApp`** | ✅ | ❌ | ❌ | ✅ |
| **15 sensores del PC en tiempo real** | ✅ | ❌ | ✅ | Sensores móviles |
| **Push local WebSocket + botones** | ✅ (mientras corre) | Solo pestaña | MQTT/Local | Cloud FCM / Local |
| **Multi-servidor + cambio por SSID Wi-Fi** | ✅ | Manual | Config única | ✅ |

---

## 📦 Descarga y verificación SHA-256

Descarga la versión estable desde **[Releases](https://github.com/dariogemi/home-assistant-companion-windows-x86/releases/latest)**:

- **Instalador:** `Home-Assistant-Companion-Setup-1.0.0-win-x86.exe` *(Instalador Windows NSIS 32-bit)*
- **Tamaño publicado:** ~62 MB
- **SHA-256 publicado:** `44655171B66C6AF01D5F9D889D26839B61DEFA28F5753E62915ABE0E3FE582EC`

Verifica el hash antes de ejecutar el instalador:

```powershell
Get-FileHash .\Home-Assistant-Companion-Setup-1.0.0-win-x86.exe -Algorithm SHA256
```

El valor calculado debe coincidir exactamente con el SHA-256 publicado en la release.

---

## 🚀 Funcionalidades

- **Onboarding:** descubrimiento automático mDNS (`_home-assistant._tcp.local.`), URL manual, soporte opcional de certificados autofirmados por servidor en LAN y autenticación OAuth2.
- **Integración frontend:** puente `window.externalApp` / `externalBus`, habilitando **Configuración → Aplicación complementaria**, refresco de sesión y sincronización de tema claro/oscuro.
- **Múltiples servidores:** selección de instancia y conmutación automática entre URL interna y externa según el **SSID Wi-Fi** conectado.
- **Sensores del PC:** 15 entidades/sensores declarados para CPU, memoria, disco, batería, ventana activa, inactividad, audio, Wi-Fi, IP, monitores, cámara, micrófono y uptime *(la disponibilidad de algunos sensores depende de Windows y del hardware)*.
- **Notificaciones locales:** recepción mediante el canal WebSocket de `mobile_app`, con botones de acción (`mobile_app_notification_action`).
  > *Nota:* dependen de que la aplicación mantenga una conexión WebSocket autenticada y activa; no equivalen a entrega push garantizada si la app está cerrada o desconectada.
- **Comandos remotos opt-in:** bloqueo, suspensión, apagado, reinicio, pantalla, volumen, multimedia, TTS y navegación remota.
- **Acceso rápido:** bandeja del sistema, atajos globales, Acciones Rápidas y Home Assistant Assist.

---

## ⌨️ Atajos globales

| Atajo | Acción |
| :--- | :--- |
| `Ctrl + Shift + H` | Mostrar / Ocultar ventana principal |
| `Ctrl + Shift + Q` | Abrir panel flotante de Acciones Rápidas |
| `Ctrl + Shift + A` | Abrir **Home Assistant Assist** |

---

## 🖥️ Compatibilidad y validación

El instalador es `x86` (32 bits). En Windows de 64 bits se ejecuta como aplicación de 32 bits mediante la capa de compatibilidad del sistema operativo.

| Sistema operativo anfitrión | Arquitectura del SO | Resultado observado |
| :--- | --- | --- |
| **Windows 8** | x86 (32 bits) | Instalado; acceso a la instancia Home Assistant confirmado en tablet |
| **Windows 11** | x64 (64 bits) | Instalado; acceso a la instancia Home Assistant confirmado en PC |
| **Windows 8.1** | x86 / x64 | Pendiente de prueba documentada |
| **Windows 10** | x86 / x64 | Pendiente de prueba documentada |

> **Alcance de la evidencia:** las dos validaciones confirmadas corresponden a instalaciones reales en el entorno del mantenedor y acreditan instalación y acceso a Home Assistant, junto con verificaciones de build (`node --check`, empaquetado x86, cabeceras PE, respuesta del puente de sensores y arranque de 3 segundos). El detalle y sus límites figuran en [Verificación del build y validación en equipos reales](docs/BUILD_AND_VALIDATION.md).
>
> **Importante:** Windows 11 no tiene una edición x86 de 32 bits; la app corre en 32 bits sobre un SO anfitrión x64.

### Requisitos
- Home Assistant Core (2023.x+) con la integración `mobile_app` habilitada.
- Conectividad IP entre el equipo Windows y la instancia de Home Assistant.
- No requiere instalación externa de WebView2 (incluye el runtime y el puente nativo `.NET 4.0` x86).

---

## 📚 Documentación

- [Guía de usuario y configuración](docs/USER_GUIDE.md)
- [Sensores, notificaciones y comandos](docs/SENSORS_AND_COMMANDS.md)
- [Seguridad, privacidad y solución de problemas](docs/SECURITY_AND_PRIVACY.md)
- [Verificación de build y validación en equipos reales](docs/BUILD_AND_VALIDATION.md)
- [Checklist de calidad para releases](docs/RELEASE_CHECKLIST.md)
- [Historial de cambios](CHANGELOG.md)
- [Política de seguridad](SECURITY.md)

---

## 🔐 Seguridad y privacidad

El archivo de configuración debe tratarse como información sensible: puede contener tokens OAuth2 y el identificador de webhook de `mobile_app`. No compartas archivos de configuración ni diagnósticos sin redactar secretos, y revisa los permisos de comandos remotos antes de habilitar automatizaciones. Más detalles en [SECURITY.md](SECURITY.md) y [docs/SECURITY_AND_PRIVACY.md](docs/SECURITY_AND_PRIVACY.md).

---

## 🤝 Incidencias y comentarios

- Versión publicada: **1.0.0**
- Reportes de errores o pruebas en Windows 8.1 / 10: [GitHub Issues](https://github.com/dariogemi/home-assistant-companion-windows-x86/issues)

<div align="center">

**Si te sirvió para recuperar una PC o tablet Windows antigua, ¡déjanos una ⭐ en GitHub!**

</div>
