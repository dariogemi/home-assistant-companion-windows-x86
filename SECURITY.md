# Security Policy

## Supported Versions

| Version | Supported |
| --- | --- |
| `1.0.x` | :white_check_mark: |

## Integrity Verification

Always verify the SHA-256 hash of downloaded installers against the published value in [GitHub Releases](https://github.com/dariogemi/home-assistant-companion-windows-x86/releases) before executing:

```powershell
Get-FileHash .\Home-Assistant-Companion-Setup-1.0.0-win-x86.exe -Algorithm SHA256
```

## Credential & Configuration Handling

- Local configuration files may contain **OAuth2 tokens** and the Home Assistant **`mobile_app` webhook ID**, which acts as an authentication credential.
- Never upload raw configuration files or unredacted diagnostic logs to public issues.
- Remote system commands (`shutdown`, `reboot`, `lock`, `sleep`, volume, TTS) are opt-in and should be restricted in your Home Assistant automations.

For detailed guidance, see [docs/SECURITY_AND_PRIVACY.md](docs/SECURITY_AND_PRIVACY.md).

## Reporting a Vulnerability

Please do not disclose sensitive security issues in public issues with credentials or server URLs attached. Open a minimal issue or contact the maintainer directly via the profile email listed on [github.com/dariogemi](https://github.com/dariogemi).
