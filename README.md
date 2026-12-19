<div align="center">

# Dynodoc — Public Releases

**Semantic version control, reviewed change requests, and verifiable provenance for documents, spreadsheets, and presentations.**

[![Desktop Pre-Alpha](https://img.shields.io/badge/Desktop-v0.1.0--alpha.4%20(pre--alpha)-1d56a8)](https://github.com/Vernesystems/dynodoc-releases/releases/tag/v0.1.0-alpha.4)
[![CLI & TUI](https://img.shields.io/badge/CLI%20%26%20TUI-v0.3.0--alpha.5%20(pre--alpha)-106938)](https://github.com/Vernesystems/dynodoc-cli/releases)
[![Platforms](https://img.shields.io/badge/platforms-Windows%20x64%20%C2%B7%20Linux%20x64-5a636e)](#download-v010-alpha4)

[Website](https://dynodoc.online) · [Hosted Pilot](https://app.dynodoc.online) · [Add-Ins & Connectors](https://app.dynodoc.online/connectors) · [dynodoc-cli](https://github.com/Vernesystems/dynodoc-cli) · [dynodoc-engine](https://github.com/Vernesystems/dynodoc-engine)

<br />

<img alt="Dynodoc Connect Everywhere hub with Office, Google Workspace, VS Code, LibreOffice, CLI/TUI, and AI Agent connectors" src="docs/screenshots/web-connectors.png" width="900" />

<table>
  <tr>
    <td width="50%">
      <img alt="Dynodoc built-in interactive Terminal UI" src="docs/screenshots/tui-overview-dark.png" />
      <p align="center"><sub><b>Built-In Terminal UI (<code>dynodoc</code>)</b> — workspace status, OS-keystore login, and staged documents</sub></p>
    </td>
    <td width="50%">
      <img alt="Dynodoc block-level split diff viewer" src="docs/screenshots/tui-diff-split.png" />
      <p align="center"><sub><b>Semantic Block Diff</b> — side-by-side paragraph changes verified against the signed commit graph</sub></p>
    </td>
  </tr>
</table>

</div>

---

This repository hosts public Windows and Linux downloads, signed Tauri updater metadata (`latest.json`), checksums, and release notes for **Dynodoc Desktop** and Linux server binaries. The hosted web workspace and desktop source are private; the core engine ([`dynodoc-engine`](https://github.com/Vernesystems/dynodoc-engine)) and unified CLI/TUI ([`dynodoc-cli`](https://github.com/Vernesystems/dynodoc-cli)) are public under MIT.

## Download (`v0.1.0-alpha.4`, Pre-Alpha)

> **Pre-alpha notice:** Windows installers are unsigned (SmartScreen may prompt on first launch). Signed updater signatures (`*.sig` + `latest.json`) verify in-app updates.

| Component | Platform | File | Size |
| --- | --- | --- | --- |
| **Dynodoc Desktop (Installer)** | Windows x64 | [`Dynodoc_0.1.0-alpha.4_windows-x64-setup.exe`](https://github.com/Vernesystems/dynodoc-releases/releases/download/v0.1.0-alpha.4/Dynodoc_0.1.0-alpha.4_windows-x64-setup.exe) | 36.80 MB |
| **Dynodoc Desktop (Portable)** | Windows x64 | [`Dynodoc_0.1.0-alpha.4_windows-x64-portable.zip`](https://github.com/Vernesystems/dynodoc-releases/releases/download/v0.1.0-alpha.4/Dynodoc_0.1.0-alpha.4_windows-x64-portable.zip) | 52.93 MB |
| **Dynodoc Desktop (AppImage)** | Linux x64 | [`Dynodoc_0.1.0-alpha.4_amd64.AppImage`](https://github.com/Vernesystems/dynodoc-releases/releases/download/v0.1.0-alpha.4/Dynodoc_0.1.0-alpha.4_amd64.AppImage) | 110.44 MB |
| **Dynodoc Desktop (Debian/Ubuntu)** | Linux x64 | [`Dynodoc_0.1.0-alpha.4_amd64.deb`](https://github.com/Vernesystems/dynodoc-releases/releases/download/v0.1.0-alpha.4/Dynodoc_0.1.0-alpha.4_amd64.deb) | 37.75 MB |
| **Engine API Server** | Linux x64 | [`engine-api_0.1.0-alpha.4_linux-x64.tar.gz`](https://github.com/Vernesystems/dynodoc-releases/releases/download/v0.1.0-alpha.4/engine-api_0.1.0-alpha.4_linux-x64.tar.gz) | 11.99 MB |
| **Engine Admin CLI** | Linux x64 | [`engine-admin_0.1.0-alpha.4_linux-x64.tar.gz`](https://github.com/Vernesystems/dynodoc-releases/releases/download/v0.1.0-alpha.4/engine-admin_0.1.0-alpha.4_linux-x64.tar.gz) | 6.03 MB |
| **Checksums** | All | [`SHA256SUMS.txt`](https://github.com/Vernesystems/dynodoc-releases/releases/download/v0.1.0-alpha.4/SHA256SUMS.txt) | — |

Looking for the standalone CLI + built-in Paper & Ink TUI (`v0.3.0-alpha.5`)? Download it from [Vernesystems/dynodoc-cli/releases](https://github.com/Vernesystems/dynodoc-cli/releases).

---

## Verify Downloads

```powershell
# Windows (PowerShell)
Get-FileHash .\Dynodoc_0.1.0-alpha.4_windows-x64-setup.exe -Algorithm SHA256
# Compare with SHA256SUMS.txt from the release
```

```sh
# Linux
sha256sum -c SHA256SUMS.txt --ignore-missing
```

---

Designed and built by [Verne Ltd.](https://vernesystems.com)
