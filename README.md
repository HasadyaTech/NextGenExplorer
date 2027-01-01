<p align="center">
  <img src="assets/logo.png" width="110" height="110" alt="NextGen Explorer Logo" />
</p>

<h1 align="center">NextGen Explorer</h1>

<p align="center">
  <strong>Modern, AI-Ready Windows 11 File Manager with Smart Split &amp; the Hyper Suite: HyperAI, HyperShell, HyperFetch, HyperTask, HyperSnip &amp; HyperUnlock</strong>
</p>

<p align="center">
  <a href="https://github.com/HasadyaTech/NextGenExplorer/releases/latest">
    <img src="https://img.shields.io/badge/Download-NextGenExplorer.msi-E87B35?style=for-the-badge&logo=windows&logoColor=white" alt="Download MSI" />
  </a>
  <a href="https://www.virustotal.com/gui/file/6048046b395b465e5547fe8c5ee7c0046743d094551ca20d309d433018177a2c">
    <img src="https://img.shields.io/badge/VirusTotal-Inspect%20MSI-394EFF?style=for-the-badge&logo=virustotal&logoColor=white" alt="VirusTotal Check" />
  </a>
  <img src="https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011%20(x64)-1A1A20?style=for-the-badge" alt="Windows 10/11 x64" />
  <img src="https://img.shields.io/badge/Version-1.0.0-2B2B34?style=for-the-badge" alt="Version 1.0.0" />
</p>

---

## Screenshots

### Dark Mode â€” Clean Single-Pane Workspace
![NextGen Explorer Dark Mode](assets/screenshot-dark.png)

### Dual-Pane Split View (Blue Accent)
![NextGen Explorer Split View](assets/screenshot-split.png)

### Light Mode â€” Thumbnail Grid View (Auto-Syncs with Windows Theme)
![NextGen Explorer Light Mode Thumbnail Grid](assets/screenshot-light-grid.png)

---

## Download & Install

1. Go to the **[Latest Release](https://github.com/HasadyaTech/NextGenExplorer/releases/latest)** page.
2. Download **`NextGenExplorer.msi`** (self-contained `win-x64` installer â€” no .NET runtime installation required).
3. Double-click `NextGenExplorer.msi` to install directly to `C:\Program Files\NextGen Explorer` with Start Menu and Desktop shortcuts.

---

## Security, Trust & Verification

We take user trust seriously:
- **100% Offline-First & Private**: Zero telemetry, zero analytics, zero ads, and zero bundled third-party installers. The built-in AI Assistant runs locally by default.
- **No Kernel Drivers**: File Unlocker uses Microsoft's official documented **Windows Restart Manager API** (`rstrtmgr.dll`) â€” safe, standard, and driver-free.
- **Clean Self-Contained Build**: Compiled with official **.NET 10** and packaged with **WiX Toolset v5** (no debug symbols / `.pdb` files included).

### Verify Download Integrity (SHA-256)

| File | SHA-256 Checksum | VirusTotal |
|---|---|---|
| `NextGenExplorer.msi` (`v1.0.0`) | `6048046b395b465e5547fe8c5ee7c0046743d094551ca20d309d433018177a2c` | [View VirusTotal Report](https://www.virustotal.com/gui/file/6048046b395b465e5547fe8c5ee7c0046743d094551ca20d309d433018177a2c) |

Verify locally in PowerShell after downloading:
```powershell
(Get-FileHash .\NextGenExplorer.msi -Algorithm SHA256).Hash -eq "6048046B395B465E5547FE8C5EE7C0046743D094551CA20D309D433018177A2C"
```

> **Windows SmartScreen note:** Because this initial release is not yet signed with a paid EV code-signing certificate, Windows SmartScreen may show *"Windows protected your PC"*. You can verify the SHA-256 hash above and inspect the VirusTotal report, then click **More info â†’ Run anyway** to install.

---

## Key Features

### Next-Generation File Explorer
- **Smart Split Dual-Pane**: Opens cleanly in single-pane mode and **automatically opens a destination pane** whenever you press Copy (`Ctrl+C`) or Cut (`Ctrl+X`), complete with a one-click **Paste Here** banner (`Esc` or `âœ•` cancels cleanly). Manual **Split View** is always one click away.
- **Modern Windows 11 Design**: Integrated custom title bar, native rounded corners, **automatic Windows Light / Dark theme sync**, 5 live accent colors, and responsive **AutoSize** columns.
- **Details & Thumbnail Grid Views**: Switch between natural-sorted Details columns and an async-decoded **Thumbnail Grid** for photos.
- **Archive Browsing & ZIP Tools**: Double-click `.zip`, `.7z`, `.rar`, or `.tar` files to browse inside them like folders; right-click to **Compress to ZIP** or **Extract Here**.
- **Bulk Rename & Undo (`Ctrl+Z`)**: Select multiple files and press `F2` for live-preview Find & Replace or Number Sequence renaming; press `Ctrl+Z` to undo Rename, Move, or Copy operations.
- **Quick Preview Pane**: Live preview for images, code/text files, and audio metadata (Title, Artist, Album, Duration).
- **Deep Subfolder Search**: Filter the current folder instantly or toggle **Deep** for recursive indexed subfolder search.
- **HyperUnlock (File Unlocker)**: Right-click any locked file or folder â†’ **Unlock (Who's using this?)** to inspect locking processes via the Windows Restart Manager API, end processes, or **Unlock & Delete**.
- **Pin to Quick Access & System Tray**: Pin favorite folders to the sidebar, keep downloads running in the System Tray, and enable *"Open in NextGen Explorer"* in the Windows right-click menu or *"Start with Windows"* from **Settings**.

### Built-in Hyper Suite & Offline AI
- **HyperAI (Offline Explorer Assistant)**: Works **100% offline** with zero API key or internet required â€” ask `"largest files"`, `"files over 50mb"`, `"modified today"`, `"find duplicates"` (SHA-256), `"empty folders"`, `"disk usage"`, `"organize"`, `"permissions"`, or `"powershell"`. Optionally connect local **Ollama** or any OpenAI-compatible model for open-ended chat and screenshot analysis.
- **HyperShell (Multi-Tab ConPTY Terminal)**: Run PowerShell 7, Windows PowerShell, and CMD tabs â€” or right-click any folder â†’ **Open in Terminal**.
- **HyperTask (Task Manager)**: Live process tree, hang detection, search/filter, column sorting, Windows Services control, reversible Startup Apps toggle, and real-time CPU, RAM, GPU, Disk, and Network charts.
- **HyperFetch (Download Manager)**: Multi-connection segmented HTTP/HTTPS downloads with pause/resume, automatic retry, and SHA-256 verification.
- **HyperSnip (Screen Capture & OCR)**: Multi-monitor rectangle, full-screen, and window capture with **Text**, **Arrow**, **Rectangle**, **Pixelate/Redact**, **Windows OCR (Copy Text)**, and **AI Analyze**.

---

## Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| `Ctrl + C` / `Ctrl + X` / `Ctrl + V` | Copy (opens Smart Split), Cut, Paste |
| `Esc` | Cancel active Copy/Cut and close Smart Split |
| `Ctrl + Z` | Undo last Rename, Move, or Copy |
| `F2` | Rename item (or Bulk Rename when multiple selected) |
| `Delete` | Move selected items to Recycle Bin |
| `Ctrl + L` / `Alt + D` | Edit address bar path |
| `Ctrl + F` | Focus search / filter bar |
| `Ctrl + T` / `Ctrl + W` | New tab / Close tab |
| `Ctrl + Shift + C` | Copy full path(s) |
| `Alt + Enter` | Open Windows Properties dialog |
| `Backspace` | Go to parent folder / exit archive |
| `F5` | Refresh active folder |

---

## System Requirements
- **OS**: Windows 10 (19041+) or Windows 11 (64-bit / `x64`)
- **Runtime**: Self-contained (no external runtime required)

---

## License & Copyright

**Copyright Â© 2026 HasadyaTech - Raed Hasadya. All Rights Reserved.**

This is proprietary, closed-source software. See [LICENSE](LICENSE) for full terms.
