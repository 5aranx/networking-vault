<div align="center">

# 🌐 Networking Vault
### A Zettelkasten Knowledge Base for Computer Networking & Network Security, Published with Docusaurus

[![Docusaurus](https://img.shields.io/badge/Engine-Docusaurus_3.10-3ECC5F?style=flat&logo=docusaurus&logoColor=white)](https://docusaurus.io/)
[![React](https://img.shields.io/badge/Framework-React_19-61DAFB?style=flat&logo=react&logoColor=white)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/Language-TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Node.js](https://img.shields.io/badge/Node.js-20+-5FA04E?style=flat&logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![Deploy](https://img.shields.io/badge/Deploy-GitHub_Actions_%E2%86%92_Pages-2088FF?style=flat&logo=githubactions&logoColor=white)](.github/workflows/deploy.yml)

<br/>

<p align="center">
  <b>A website to learn about networking: 41 interlinked Markdown notes on network models, protocols, attacks and defenses.</b><br/>
  Written as atomic notes in an Obsidian vault and published as a static Docusaurus site — the notes tie each concept to the protocols it touches, the attacks that abuse it and the controls that defend it.
</p>

</div>

---

## 📌 Executive Summary

Networking Vault organises networking knowledge as a **Zettelkasten**: each note is a short, self-contained idea that links outward to related notes. The notes are grouped into five categories — **Maps of Content, Models, Protocols, Attacks, Defenses** — and the 29 protocol notes are further split by layer (Application, Transport, Network, Data Link, Security, Routing, Wireless & Modern), so a reader can follow a thread from physical cabling up to application-layer exploits.

The site is a Docusaurus 3 classic-preset build with the blog disabled. The sidebar is generated from the `docs/` folder tree, and every folder's `_category_.json` produces an index page under `/docs/category/…`. A custom landing page adds ASCII figures (network stack, OSI-to-TCP/IP mapping, common ports) and a category browser; the theme ships light and dark palettes (dark by default, following the visitor's system preference) and Dracula-themed code highlighting. A GitHub Actions workflow builds and deploys the site to GitHub Pages on every push to `main`.

---

## 📚 Knowledge Base Contents

| Category | Notes | Topics |
|---|:---:|---|
| **Maps of Content** | 1 | Central hub: protocol index by layer, attack vectors, defense mechanisms |
| **Models** | 2 | OSI Model · TCP/IP Model |
| **Protocols — Application Layer** | 13 | HTTP · HTTPS · FTP · SFTP · SMTP · POP3 · IMAP · DNS · DHCP · SNMP · Telnet · SSH · NTP |
| **Protocols — Transport Layer** | 2 | TCP · UDP |
| **Protocols — Network Layer** | 4 | IPv4 · IPv6 · ICMP · IPsec |
| **Protocols — Data Link Layer** | 2 | Ethernet · ARP |
| **Protocols — Security Protocols** | 2 | SSL/TLS · Security Protocols Overview |
| **Protocols — Routing Protocols** | 3 | RIP · OSPF · BGP |
| **Protocols — Wireless & Modern** | 3 | WPA2 · WPA3 · QUIC |
| **Attacks** | 4 | ARP Spoofing · DDoS · DNS Hijacking · MITM |
| **Defenses** | 4 | Firewall · IDS/IPS · VPN · Zero Trust |

Plus `docs/index.md`, the docs landing page with the vault structure, quick links and protocol coverage.

---

## 🔬 Note Anatomy

Every topic note carries front-matter tags (e.g. `[attack, arp, spoofing, mitm, layer2]`) and follows a fixed template for its type:

| Note type | Sections |
|---|---|
| **Protocols & models** | Definition → Key Points → Cybersecurity Relevance → Example → Links (the Security Protocols Overview uses Key Protocols → Selection Criteria instead) |
| **Attacks** | Definition → (Key Points / Types) → Protocol Interactions → Defense → Example → Links |
| **Defenses** | Definition → Types / Principles → Protocol Interactions → Limitations / Deployment / Security Considerations / Architecture → Example → Links |

The **Links** section connects each note to its neighbours — for example, `ARP Spoofing` links to the `ARP` protocol note, the `MITM Attack` it enables and the switch-level defenses (Dynamic ARP Inspection, DHCP Snooping) it lists. Concepts that do not have a note of their own yet appear as plain text.

---

## 🎯 Who It's For

- **Network engineers & sysadmins** — a quick reference for the OSI and TCP/IP models, common ports, IPv4/IPv6 header and addressing notes, and the RIP/OSPF/BGP routing protocols.
- **Security practitioners** — protocol notes carry a *Cybersecurity Relevance* section, and every attack note maps the protocols it abuses (*Protocol Interactions*) to concrete countermeasures (*Defense*).
- **Certification candidates** — the topic set overlaps CompTIA Network+, Security+ and Cisco CCNA material; the notes are not mapped to exam objectives.

---

## 🗂️ Repository Structure

```
networking-vault/
├── docs/                              # The knowledge base (41 Markdown notes)
│   ├── index.md                       # Docs landing page: vault structure, quick links, protocol coverage
│   ├── MOCs/                          # Map of Content — central navigation hub
│   ├── Models/                        # OSI Model, TCP-IP Model
│   ├── Protocols/                     # 29 protocol notes grouped by layer
│   │   ├── Application-Layer/         # HTTP, HTTPS, FTP, SFTP, SMTP, POP3, IMAP, DNS, DHCP, SNMP, Telnet, SSH, NTP
│   │   ├── Transport-Layer/           # TCP, UDP
│   │   ├── Network-Layer/             # IPv4, IPv6, ICMP, IPsec
│   │   ├── Data-Link-Layer/           # Ethernet, ARP
│   │   ├── Security-Protocols/        # SSL-TLS, Security Protocols Overview
│   │   ├── Routing-Protocols/         # RIP, OSPF, BGP
│   │   └── Wireless-Modern/           # WPA2, WPA3, QUIC
│   ├── Attacks/                       # ARP Spoofing, DDoS, DNS Hijacking, MITM
│   └── Defenses/                      # Firewall, IDS-IPS, VPN, Zero Trust
│                                      # (each folder: _category_.json → sidebar label, order, index page)
├── src/
│   ├── pages/index.tsx                # Landing page: ASCII figures, category browser, stats
│   ├── css/custom.css                 # Paper/zine theme, light + dark palettes, mobile breakpoints
│   └── components/HomepageFeatures/   # Docusaurus starter component (not used by the landing page)
├── static/
│   ├── .nojekyll                      # Disables Jekyll processing on GitHub Pages
│   └── img/                           # logo.svg, favicon.ico + Docusaurus starter images
├── .github/workflows/deploy.yml       # Node 20 → npm ci → npm run build → deploy build/ to GitHub Pages
├── docusaurus.config.ts               # Title, baseUrl /networking-vault/, navbar, footer, color mode, Prism
├── sidebars.ts                        # One autogenerated sidebar for the whole docs/ tree
├── package.json / package-lock.json   # Docusaurus 3.10.1, React 19, TypeScript 6 + npm scripts
└── tsconfig.json                      # Editor type-checking (npm run typecheck)
```

---

## 🚀 Quick Start Guide

### 1. Prerequisites

- **Node.js 20+** (`engines` in `package.json`; CI builds with Node 20)
- **npm** or yarn

### 2. Install and Run the Dev Server

```bash
# Clone the repository
git clone https://github.com/5aranx/networking-vault.git
cd networking-vault

# Install dependencies
npm install

# Start the local documentation server (hot reload)
npm run start
```

The site launches at **`http://localhost:3000/networking-vault/`** (the configured `baseUrl`), and most edits appear without a restart.

### 3. Build and Preview the Static Site

```bash
# Generate the production site into build/
npm run build

# Preview the production build locally
npm run serve

# Optional: type-check the TypeScript config and pages
npm run typecheck
```

### 4. Add a Note

Create a Markdown file in the matching folder under `docs/` (for example `docs/Protocols/Transport-Layer/SCTP.md`), follow the note template above and link it from related notes or the Map of Content. The sidebar picks it up automatically.

### 5. Deploy

Pushing to `main` runs `.github/workflows/deploy.yml`, which installs with `npm ci`, runs `npm run build` and publishes `build/` with `actions/deploy-pages`. The workflow can also be started manually from the **Actions** tab (`workflow_dispatch`).

---

## 🙏 Acknowledgements

- **[Docusaurus](https://docusaurus.io/)** — static site generator (classic preset); the starter component and `undraw_*` / `docusaurus*` images in `static/img/` come from its project template.
- **[Obsidian](https://obsidian.md/)** and the **[Zettelkasten method](https://zettelkasten.de/)** — where and how the notes were written, as credited in the site footer.
- **Design** — `src/css/custom.css` credits sahilkumar.dev (vintage-print) and Hermes Agent gold as the inspiration for the paper/zine theme. Fonts: [Libre Bodoni](https://fonts.google.com/specimen/Libre+Bodoni), [Spectral](https://fonts.google.com/specimen/Spectral) and [JetBrains Mono](https://fonts.google.com/specimen/JetBrains+Mono) via Google Fonts.
- **[prism-react-renderer](https://github.com/FormidableLabs/prism-react-renderer)** — syntax highlighting with the Dracula theme.

---

<div align="center">
  <sub>Curated reference architecture for computer networking and network security.</sub><br/>
  <b>Made by Saransh Singh</b>
</div>
