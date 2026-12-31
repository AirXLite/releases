<h1 align="center"><img src="https://raw.githubusercontent.com/AirXLite/.github/main/profile/assets/airxlite-icon.svg" width="34" alt="" align="texttop"> AirX - AI Coding Agent</h1>

<p align="center">
  <a href="https://airxlite.ai"><img alt="AirXlite on Website" src="https://raw.githubusercontent.com/AirXLite/.github/main/profile/assets/website.svg"></a>
  <a href="https://x.com/airxlite"><img alt="AirXlite on X" src="https://raw.githubusercontent.com/AirXLite/.github/main/profile/assets/x.svg"></a>
  <a href="https://www.linkedin.com/company/airxlite"><img alt="AirXlite on LinkedIn" src="https://raw.githubusercontent.com/AirXLite/.github/main/profile/assets/linkedin.svg"></a>
  <a href="https://medium.com/@airxlite"><img alt="AirXlite on Medium" src="https://raw.githubusercontent.com/AirXLite/.github/main/profile/assets/medium.svg"></a>
  <a href="https://dev.to/airxlite"><img alt="AirXlite on DEV.to" src="https://raw.githubusercontent.com/AirXLite/.github/main/profile/assets/devto.svg"></a>
</p>

<p align="center">Release downloads and install scripts for <strong>AirX CLI</strong>, the terminal coding agent, and <strong>AirX Studio</strong>, the desktop app.<br>Both are part of <a href="https://airxlite.ai"><strong>AirXlite</strong></a> (formerly AirLLM), an AI coding platform by JettySoft.</p>

<p align="center"><strong><a href="#downloads">Downloads</a> · <a href="#install-airx-cli">Install CLI</a> · <a href="#verify-your-download">Verify</a> · <a href="#update-and-uninstall">Update and uninstall</a> · <a href="https://airxlite.ai/developer-doc">Docs</a></strong></p>

The files here are published by the AirX release pipeline.

## Downloads

Choose **Studio** for the desktop app or **CLI** for the terminal. If you already use a coding agent, [connect it to AirX Router](https://airxlite.ai/developer-doc#router-tools) without installing either app.

| Platform | Studio installer | CLI archive |
| :--- | :--- | :--- |
| macOS · Apple silicon | [Download DMG](https://airxlite.ai/download/airx-studio/mac-apple-chip) | [Mac ARM64](https://github.com/AirXLite/releases/releases/latest/download/airx-macos-aarch64.tar.gz) |
| macOS · Intel | [Download DMG](https://airxlite.ai/download/airx-studio/mac-intel-chip) | [Mac x64](https://github.com/AirXLite/releases/releases/latest/download/airx-macos-x86_64.tar.gz) |
| Windows · x64 | [Download EXE](https://airxlite.ai/download/airx-studio/windows-x64) | [Windows x64](https://github.com/AirXLite/releases/releases/latest/download/airx-windows-x86_64.tar.gz) |
| Linux · x64 (glibc) | — | [Linux x64](https://github.com/AirXLite/releases/releases/latest/download/airx-linux-x86_64.tar.gz) |

[All releases and checksums →](https://github.com/AirXLite/releases/releases)

## Install AirX CLI

**macOS and Linux**

~~~sh
curl -fsSL https://raw.githubusercontent.com/airxlite/releases/main/install.sh | sh
~~~

**Windows (PowerShell)**

~~~powershell
irm https://raw.githubusercontent.com/airxlite/releases/main/install.ps1 | iex
~~~

**With npm** (Node.js 16 or newer). The npm package installs the CLI only.

~~~sh
npm install -g airxlite
~~~

**With Homebrew** (macOS or Linux)

~~~sh
brew install airxlite/airx/airx
~~~

Then sign in and start the agent in your project folder:

~~~sh
airx --version
airx login
airx
~~~

**Try a first task.** To see a plan before AirX changes anything, run this from your shell.

~~~sh
airx run --plan "Trace checkout and suggest a regression test"
~~~

[Setup guide](https://airxlite.ai/developer-doc#cli-setup) · [Command reference](https://airxlite.ai/developer-doc#cli-commands) · [npm package](https://www.npmjs.com/package/airxlite)

## Verify your download

Every release carries `SHA256SUMS` and `SHA256SUMS.sig`; the install scripts check the signature before they install anything.

## Update and uninstall

**Update** with the package manager you installed with, then check the installation:

~~~sh
npm install -g airxlite@latest   # npm
brew upgrade airx                # Homebrew
airx doctor
~~~

**Uninstall.** By default your settings, sign-in and sessions are kept, so a reinstall picks up where you left off. `--yes` confirms the removal.

macOS and Linux:

~~~sh
curl -fsSL https://raw.githubusercontent.com/AirXLite/releases/main/uninstall.sh | bash -s -- --yes
~~~

To also delete settings, sign-in, sessions and logs, add `--purge`. To see what would be removed first, use `--dry-run` instead of `--yes`.

~~~sh
curl -fsSL https://raw.githubusercontent.com/AirXLite/releases/main/uninstall.sh | bash -s -- --yes --purge
~~~

Windows (PowerShell):

~~~powershell
irm https://raw.githubusercontent.com/AirXLite/releases/main/uninstall.ps1 | iex
~~~

## About AirXlite

AirXlite is an AI coding platform for building, testing, and reviewing software. It has four products:

| Product | What it does |
| :--- | :--- |
| [**AirX CLI**](https://airxlite.ai/airx-cli) | A terminal coding agent. Give it a goal, a test, and a spending limit. |
| [**AirX Studio**](https://airxlite.ai/airx-studio) | A desktop app to build apps with AI agents and see them run beside your code. |
| [**AirX Router**](https://airxlite.ai/airx-router) | Choose a model for each step of Claude Code, Codex, Cursor and other coding agents. |
| [**Bring Your Own Key**](https://airxlite.ai/byok) | Keep your provider billing and give each teammate a budget. |

[Pricing](https://airxlite.ai/pricing) · [Model savings](https://airxlite.ai/models/discounted) · [Security and data handling](https://airxlite.ai/developer-doc#security-data)

## Help and community

[Developer guide](https://airxlite.ai/developer-doc) · [Release notes](https://github.com/AirXLite/releases/releases) · [Contact support](https://airxlite.ai/contact)

[Website](https://airxlite.ai) · [X](https://x.com/airxlite) · [LinkedIn](https://www.linkedin.com/company/airxlite) · [Medium](https://medium.com/@airxlite) · [DEV.to](https://dev.to/airxlite)

---

<p align="center"><strong><a href="https://airxlite.ai/login?view=signup">Start free →</a> &nbsp; · &nbsp; <a href="#downloads">Download AirX Studio</a> &nbsp; · &nbsp; <a href="#install-airx-cli">Install AirX CLI</a></strong></p>
