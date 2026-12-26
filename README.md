# Nmap-X Nmap XML Parser and Visualizer

**Single-file HTML/CSS/JS visualizer for Nmap XML scan reports.** Everything lives in `index.html` (~164 KB). No build step, no Node.js, no npm, no framework - just open it in any modern browser and start analyzing your scans.


## 📖 Overview

`index.html` is a self-contained tool for analyzing Nmap XML scan output. Drag and drop your Nmap XML report, and instantly get an interactive breakdown of your network's open ports, running services, hosts, and potential risks - all without installing anything.

Designed for security professionals, network administrators, and anyone who needs to quickly understand Nmap scan results without setting up a local development environment.


## ▶️ How to Run

1. **Open `index.html`** directly in any modern browser (Chrome, Firefox, Edge, Safari).
2. **Upload your Nmap XML scan** (`.xml`, up to 50 MB) by dragging and dropping the file, clicking "Upload Scan File" / "Load Scan", or click "Load Example" to explore the built-in 14-host sample scan.



## 🔗 Merge Multiple Scan Files

If you have multiple Nmap XML files (e.g. nmap_tcp.xml, nmap_udp.xml), it is recommended to merge them to easily analyze the scans instead of opening the application in multiple tabs. Use the tool [nMap_Merger](https://github.com/CBHue/nMap_Merger).



## 🛠️ Key Features

### Scan Summary Dashboard

Get an instant snapshot of your scan results:
- **Hosts** - Distinct IP addresses discovered
- **Open Ports** - Unique open port numbers across all hosts
- **TCP Ports** - Unique open TCP port numbers
- **UDP Ports** - Unique open UDP port numbers

### Ports Table

A sortable, filterable table of every port found across your scan:
- Sort by port number, protocol, service name, status, or host count
- Open ports are color-coded green; inactive ports are color-coded red
- Service tooltips show full service details (name, product, version)
- Toggle to show or hide closed/filtered ports

### Host Inventory

Browse every host discovered in your scan:
- Expand each host to see its open ports in detail
- View IP address, hostname, MAC address, vendor, and OS detection
- Per-port details include service, product, version, extra info, CPEs, and NSE script output
- "View formatted" generates a clean, nmap-style plain-text report for each host
- "View raw" shows the original XML data
- Copy any host IP to clipboard with one click
- Search across host fields (IP, including case-insensitive IPv6, hostname, MAC, vendor) and open port fields (port, service, product, version)
- Filter hosts by port, port number, service, vendor, product, or risk/NSE/EOL/hostscript finding (with multi-port "Show All Ports" / "Show Filtered Ports" toggle)
- Sort by IP, open port count, hostname, or filter match count
- Expand or collapse all hosts or all port details at once
- Up hosts with 0 open ports are hidden by default with an inline toggle to reveal them (and shown automatically when filtering by a host-level script finding); expanded hosts also display `<extraports>` summaries and `<hostscript>` output

### Risk & Vulnerability Indicators

A heuristic risk engine flags potentially exposed services:
- Identifies commonly risky ports (e.g., Telnet, SMB, RDP, FTP, databases)
- Severity tiers: Critical, High, Medium, Low (shown as badges in Potentially Risky Ports and `[<SEV> RISK]` labels in PDF Per-Host Inventory)
- NSE script escalation for confirmed port-level and host-level (`<hostscript>`) vulnerability findings (requiring affirmative evidence such as `VULNERABLE`, `LIKELY VULNERABLE`, or allowed anonymous FTP login)
- End-of-Life (EOL) product version detection
- Disclaimer: These are heuristic exposure indicators - not a vulnerability scanner. Verify findings with a dedicated scanner.

### Interactive Charts

Visualize your scan data with theme-aware charts:
- **Top 10 Services** - Most common services across your hosts
- **Top 10 Open Ports** - Most frequently open port numbers
- **MAC Vendors** - Hosts grouped by hardware vendor (synced with the 0-open-port host toggle)
- **Products** - Hosts grouped by detected product
- Click any chart segment to filter your host inventory to matching results

### Data Export

Export your analysis in multiple formats with **Full Scan** or **Active Filter** scope:
- **JSON** - Structured parsed scan data (omits per-host raw XML)
- **CSV** - 14-column tabular data (including host-level script findings) with formula-injection protection
- **PDF** - Printable report with scan summary, top ports, risk/EOL/hostscript findings, and Per-Host Inventory

### Themes & Accessibility

- **Dark and Light modes** - Toggle with a single click; preference is remembered
- Responsive layout that adapts to desktop and mobile screens
- Keyboard shortcuts: `/` to search, `?` for help, `Esc` to close modals, `Ctrl+L` to load example, `Ctrl+K` to clear data


## 🎨 Themes

Nmap-X ships with two themes: dark and light. Toggle with a single click; your preference is remembered.

**Light mode:**

![Nmap-X Light Theme](img/nmap-x-light.png)

**Dark mode:**

![Nmap-X Dark Theme](img/nmap-x-dark.png)


## 🔒 Privacy

Your scan data never leaves your computer. The application processes everything locally in your browser - no data is uploaded to any server.



## 🌐 Browser Compatibility

Works in all modern browsers:
- Chrome (including headless)
- Firefox
- Edge
- Safari

No plugins or extensions required to open and parse a scan.

**Internet-dependent features:** Charts (Chart.js) and PDF export (jsPDF) are loaded from public CDNs with Subresource Integrity (SRI) hashes, and `JetBrains Mono` is loaded from Google Fonts. Charts and PDF export work only when online; in offline or air-gapped environments charts render blank and PDF export shows an offline notice.

Built as a lightweight, single-file alternative to heavier Nmap visualization tools.