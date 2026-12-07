<div align="center">

🇺🇸 **English** | 🇪🇸 [Español](README.es.md)

# 🏠 Home Assistant Companion for Windows (x86 / 32-bit)

**Give legacy 32-bit Windows PCs and tablets a second life as full-featured Home Assistant wall panels and desktop terminals — via the official `mobile_app` integration.**

*Bundled Chromium 108 engine + native `.NET Framework 4.0` x86 sensor/command bridge with zero external WebView2 runtime required.*

[![Latest Release](https://img.shields.io/github/v/release/dariogemi/home-assistant-companion-windows-x86?color=0EA5E9&label=Release)](https://github.com/dariogemi/home-assistant-companion-windows-x86/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/dariogemi/home-assistant-companion-windows-x86/total?color=10B981&label=Downloads)](https://github.com/dariogemi/home-assistant-companion-windows-x86/releases/latest)
[![Architecture](https://img.shields.io/badge/Arch-Windows%20x86%20(32--bit)-0078D6?logo=windows&logoColor=white)](#-compatibility--validation)
[![Home Assistant](https://img.shields.io/badge/Home%20Assistant-mobile__app-18BCF2?logo=homeassistant&logoColor=white)](#-key-features)
[![WebView2](https://img.shields.io/badge/External%20WebView2-Not%20Required-F59E0B)](#-requirements)
[![SHA-256 Verified](https://img.shields.io/badge/Installer-SHA--256%20Verified-6366F1)](#-download--sha-256-verification)

</div>

> **Distribution note:** This public repository publishes official documentation and **compiled Windows x86 binary installers** in [GitHub Releases](https://github.com/dariogemi/home-assistant-companion-windows-x86/releases). Source code is not published in this repository.
>
> **Independent project:** Not an official Home Assistant product and not affiliated with, endorsed by, or maintained by Nabu Casa. Integrates with Home Assistant's official `mobile_app` integration.

---

## 🎯 Why This Project Exists

Modern desktop companions drop 32-bit (`x86`) support or rely on Edge WebView2, leaving older Windows 8 / 8.1 / 10 tablets and compact PCs stranded. **Home Assistant Companion for Windows (x86)** bundles its own Chromium 108 runtime and native `.NET 4.0` x86 bridge so you can repurpose existing hardware into responsive dashboards, Assist terminals, and sensor-reporting PCs.

| Capability | **HA Companion Windows (x86)** | Browser Tab | HASS.Agent | Official Mobile App |
| :--- | :---: | :---: | :---: | :---: |
| **32-bit Windows 8+ / Legacy Tablets** | ✅ | Modern browsers dropping Win 8 | 64-bit / .NET 6+ focus | ❌ (Android/iOS) |
| **Zero External WebView2 Required** | ✅ (Bundled Chromium 108) | N/A | Separate app | N/A |
| **Native `window.externalApp` Companion Menu** | ✅ | ❌ | ❌ | ✅ |
| **15 Real-Time PC Sensors (`mobile_app`)** | ✅ | ❌ | ✅ | Mobile sensors |
| **Local WebSocket Push + Action Buttons** | ✅ (while running) | Tab-only | MQTT/Local | Cloud FCM / Local |
| **Multi-Server + Wi-Fi SSID URL Switching** | ✅ | Manual | Single/Config | ✅ |

---

## 📦 Download & SHA-256 Verification

Download the latest stable installer from **[GitHub Releases](https://github.com/dariogemi/home-assistant-companion-windows-x86/releases/latest)**:

- **Installer:** `Home-Assistant-Companion-Setup-1.0.0-win-x86.exe` *(Windows NSIS 32-bit installer)*
- **Published size:** ~62 MB
- **Published SHA-256:** `44655171B66C6AF01D5F9D889D26839B61DEFA28F5753E62915ABE0E3FE582EC`

Verify integrity in PowerShell before running the installer:

```powershell
Get-FileHash .\Home-Assistant-Companion-Setup-1.0.0-win-x86.exe -Algorithm SHA256
```

The computed hash must match the SHA-256 published in the release.

---

## 🚀 Key Features

- **Official-Style Onboarding:** Local network mDNS discovery (`_home-assistant._tcp.local.`), manual URL entry, optional per-server self-signed LAN SSL support, and OAuth2 authentication.
- **Native Frontend Integration:** Implements the `window.externalApp` / `externalBus` bridge, enabling **Settings → Companion app** inside Home Assistant, automatic session refresh, and light/dark theme sync.
- **Multi-Server & Smart Wi-Fi Switching:** Switch between multiple Home Assistant instances and automatically toggle internal vs. external URLs based on the connected **Wi-Fi SSID**.
- **15 Declared PC Sensors:** CPU, RAM, primary disk, battery & charging state, active window & process, idle time, audio volume & mute, Wi-Fi SSID, local IP, connected monitors, camera/microphone in-use state, and uptime *(availability of specific sensors depends on Windows and hardware)*.
- **Real-Time Local Notifications:** Receives `mobile_app` WebSocket notifications with **actionable buttons** (`mobile_app_notification_action`).
  > *Note:* Local notifications rely on an active, authenticated WebSocket connection while the app is running; they are not guaranteed push delivery when the app is closed or disconnected.
- **Opt-In Remote PC Commands:** Lock session, sleep, shutdown, reboot, turn display on/off, adjust volume, media controls, Text-to-Speech (TTS), and remote dashboard navigation.
- **Quick Actions, Assist & System Tray:** Pin favorite entities to a quick popup, chat with **Home Assistant Assist**, and control everything from the Windows tray.

---

## ⌨️ Global Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `Ctrl + Shift + H` | Show / Hide main Home Assistant window |
| `Ctrl + Shift + Q` | Open Quick Actions floating panel |
| `Ctrl + Shift + A` | Open **Home Assistant Assist** |

---

## 🖥️ Compatibility & Validation

The installer is `x86` (32-bit). On 64-bit Windows, it runs smoothly via Windows WOW64 compatibility.

| Host OS | OS Architecture | Observed Result |
| :--- | :--- | :--- |
| **Windows 8** | `x86` (32-bit) | Installed; Home Assistant instance access confirmed on tablet |
| **Windows 11** | `x64` (64-bit) | Installed; Home Assistant instance access confirmed on PC |
| **Windows 8.1** | `x86` / `x64` | Pending documented field test |
| **Windows 10** | `x86` / `x64` | Pending documented field test |

> **Evidence scope:** Confirmed validations cover real installations in the maintainer's environment (installation + Home Assistant access), alongside build-time checks (`node --check`, x86 packaging, PE header verification, sensor bridge JSON response, and 3-second startup check). Full coverage details and limits are documented in [Build Verification & Field Validation](docs/BUILD_AND_VALIDATION.md).
>
> **Note:** Windows 11 does not have a 32-bit x86 OS edition; the app runs as 32-bit x86 on a 64-bit Windows 11 host.

### Requirements
- Home Assistant Core (2023.x+) with the `mobile_app` integration enabled.
- IP connectivity between the Windows device and your Home Assistant instance.
- No external WebView2 installation required (runtime and native `.NET 4.0` x86 bridge are bundled).

---

## 📚 Documentation

- [User & Configuration Guide](docs/USER_GUIDE.md)
- [Sensors, Notifications & Remote Commands Reference](docs/SENSORS_AND_COMMANDS.md)
- [Security, Privacy & Troubleshooting](docs/SECURITY_AND_PRIVACY.md)
- [Build Verification & Field Validation](docs/BUILD_AND_VALIDATION.md)
- [Release Quality Checklist](docs/RELEASE_CHECKLIST.md)
- [Changelog](CHANGELOG.md)
- [Security Policy](SECURITY.md)

---

## 🔐 Security & Privacy

Configuration files may store OAuth2 tokens and the Home Assistant `mobile_app` webhook ID (used as a credential by Home Assistant). Treat config and diagnostic files as sensitive, never share them unredacted, and review opt-in remote commands before enabling automations. See [SECURITY.md](SECURITY.md) and [docs/SECURITY_AND_PRIVACY.md](docs/SECURITY_AND_PRIVACY.md).

---

## 🤝 Feedback & Issues

- Current published version: **1.0.0**
- Bug reports & compatibility feedback (especially Windows 8.1 / 10 field reports!): [GitHub Issues](https://github.com/dariogemi/home-assistant-companion-windows-x86/issues)

<div align="center">

**Found this useful for reviving an older Windows PC or tablet? Give the repo a ⭐ on GitHub!**

</div>
