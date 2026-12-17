# AirX releases

Release downloads and install scripts for AirX, the terminal coding agent of
AirXlite, and for AirX Studio.

The files here are published by the AirX release pipeline.

## Install

macOS and Linux:

```sh
curl -fsSL https://raw.githubusercontent.com/airxlite/releases/main/install.sh | sh
```

Windows (PowerShell):

```powershell
irm https://raw.githubusercontent.com/airxlite/releases/main/install.ps1 | iex
```

With npm:

```sh
npm install -g airxlite
```

Then run `airx login` and `airx`.

Every release carries `SHA256SUMS` and `SHA256SUMS.sig`; the install scripts
check the signature before they install anything.

Docs: https://airxlite.ai/developer-doc
