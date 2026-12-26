# AGENTS.md — Nmap XML Analyzer / Visualizer

## Overview
Single-file HTML/CSS/JS visualizer for Nmap XML scan reports. The app lives in `index.html` and runs without a build step.

## How to run / test
**Run tests** from the repository root in PowerShell with Chrome on your PATH. The runner loads the app in a local iframe.
```powershell
$testUrl = ([uri](Resolve-Path .\tests.html).Path).AbsoluteUri
$dom = chrome.exe --headless=new --disable-gpu --allow-file-access-from-files --virtual-time-budget=15000 --dump-dom $testUrl | Out-String
if ($dom -notmatch '<title>TESTS_DONE</title>') { throw $dom }
```
The assertion summary appears in `<pre id="result">`. A title of `RUNNING_TESTS` means the dump finished before the tests did.

**Run the app:** Open `index.html` directly in a browser — it's self-contained, no server needed.

## How the app works
- `window.NMAP_ANALYZER` is the public API:
  - `parseNmapXml(xmlText, filename)` — parses Nmap XML (asynchronous via `setTimeout`)
  - `getData()` — returns parsed data (`ips`, `ports`, `services`, `hostCount`, `metrics`)
- Port keys include the protocol, so `53/tcp` and `53/udp` are distinct.
- Theme: `data-theme` attribute on `<html>` (`dark` or `light`). Toggle via `toggleTheme()` or the Theme button (`#dockThemeToggle` / `#themeToggle`)
- The app logic is inline in `index.html`. Charts use Chart.js and PDF export uses jsPDF, both loaded from CDNs.

## Key files
| File | Purpose |
|------|---------|
| `index.html` | Entire app (HTML + CSS + JS inline) |
| `tests.html` | Test runner — loads `index.html` in an iframe, drives `NMAP_ANALYZER` |
| `IMPLEMENTATION_CHECKLIST.md` | Local, Git-ignored task list. Update when present. |

## Port data model
- `PORT_KEY = port/protocol` (e.g. `443/tcp`)
- `DATA.ips[ip].ports[]` includes the port, protocol, state, service details, CPEs and scripts. MAC and vendor belong to `DATA.ips[ip]`.
- `DATA.ports[portKey]` exposes `services`, `total`, `open` and `ipList`. The list includes all hosts where the port was observed.

## Conventions / gotchas
- **No build step:** Edit `index.html` directly. No transpile, bundle, or lint.
- **`parseNmapXml` is asynchronous:** Wait (~500ms) after calling before calling `getData()`.
- **Theme state:** Stored in `data-theme` attribute on `<html>` — use `data-theme="dark"` or `data-theme="light"`.
- **Port keys:** Always use `port/protocol` format. Do not assume protocol-agnostic port numbers.
- **Icons:** UI controls use inline SVG in `index.html`. Favicon assets live in `img/favicon/`.
- **Theme colors use CSS variables** (`--bg`, `--layer`, `--layer-2`, `--text-01`, `--text-02`, `--interactive`, `--interactive-hover`, `--accent`, `--border`) defined in `:root` and `[data-theme="light"]`.
