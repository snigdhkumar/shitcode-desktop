# ShitCode Desktop (`v1.8.4`)

Connect ChatGPT, Gemini, Claude, or Grok directly to your computer — in one clean desktop app.

## What's New in v1.8.4
- Clicking the browser icon now opens Chromium reliably and focuses the existing window if already open.
- AI tools automatically reuse your already-open browser window without conflicts.
- Browser download shows clear step-by-step progress (`0–100%`) and resumes cleanly if closed early.
- Browser windows now open full-screen and properly scaled on Windows displays.

## Download

### Windows (PowerShell)
```powershell
irm https://shitcode.in/install.ps1 | iex
```

### Direct Installer
- **Windows (x64):** [Download Shitcode-Desktop.exe](https://download.shitcode.in)
- **All Releases:** [GitHub Releases](https://github.com/snigdhkumar/shitcode-desktop/releases)
- **Issues & Fixes:** [shitcode.in/issues](https://shitcode.in/issues)
- **What's New:** [Changelog](https://shitcode.in/changelog/)

> **Windows 11 Smart App Control Note:** Commercial Windows code-signing certificates cost $200–$500/year (~₹17,000–₹42,000/year), so this solo-built `.exe` is currently unsigned. If Windows 11 blocks launch, open **Windows Security → App & browser control → Smart App Control → Off** and re-run the installer, or use [ShitCode Standalone CLI](https://github.com/snigdhkumar/shitcode-cli) (runs on official PSF-signed Python with Smart App Control ON).

## Quick Start

1. Install and open **ShitCode Desktop**.
2. Sign in at [dashboard.shitcode.in](https://dashboard.shitcode.in) and copy your **Client Token**.
3. Paste your Client Token into the app to connect.
4. Add `https://api.shitcode.in/mcp` to your AI assistant.

## Links

- **Website:** [https://shitcode.in](https://shitcode.in)
- **Downloads:** [https://shitcode.in/download/](https://shitcode.in/download/)
- **Setup Guide:** [https://shitcode.in/tutorial/](https://shitcode.in/tutorial/)
- **Issues & Fixes:** [https://shitcode.in/issues](https://shitcode.in/issues)
- **Dashboard:** [https://dashboard.shitcode.in](https://dashboard.shitcode.in)
- **Standalone CLI:** [snigdhkumar/shitcode-cli](https://github.com/snigdhkumar/shitcode-cli)
- **Contact:** contact@shitcode.in
