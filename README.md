<div align="center">

# 🌐 Networking Vault
### Interactive Knowledge Base & Reference Architecture for Computer Networking & Cyber Defense

[![Docusaurus](https://img.shields.io/badge/Engine-Docusaurus_v3-3ECC5F?style=flat&logo=docusaurus&logoColor=white)](https://docusaurus.io/)
[![TypeScript](https://img.shields.io/badge/Language-TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![React](https://img.shields.io/badge/Framework-React-61DAFB?style=flat&logo=react&logoColor=black)](https://react.dev/)
[![Domain](https://img.shields.io/badge/Domain-Networking_%7C_Network_Security-0052CC?style=flat&logo=cisco&logoColor=white)](https://github.com/5aranx/networking-vault)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

<br/>

<p align="center">
  <b>A comprehensive, 65+ document digital garden and interactive reference system mapping enterprise network protocols, packet mechanics, adversarial attack surfaces, and active defensive controls.</b>
</p>

</div>

---

## 📌 Knowledge Base Architecture

The vault is structured into modular Maps of Content (MOCs) and technical documentation covering:

```
networking-vault/docs/
├── Fundamentals/          # OSI 7-Layer model, TCP/IP stack, frame & packet headers
├── Protocols/             # In-depth mechanics of ARP, DNS, DHCP, BGP, OSPF, TLS 1.3
├── Attacks/               # Threat vectors & exploitation walkthroughs
│   ├── ARP-Spoofing.md    # Poisoning mechanics, gratuitous ARP, MITM routing
│   ├── DNS-Hijacking.md   # Cache poisoning, rogue resolvers, DNS tunneling
│   ├── MITM-Attack.md     # SSL stripping, session hijacking, rogue gateway insertion
│   └── DDoS-Attack.md     # SYN floods, amplification vectors, volumetric mitigation
├── Defenses/              # Active security architectures & containment
│   ├── Firewall.md        # State inspection, Next-Gen (NGFW) rule design, iptables
│   ├── IDS-IPS.md         # Signature vs anomaly detection, Snort/Suricata rules
│   ├── VPN.md             # IPsec IKEv2, WireGuard tunnels, split-tunneling policies
│   └── Zero-Trust.md      # Micro-segmentation, identity-aware proxies, least-privilege
└── MOCs/                  # Master maps organizing multi-disciplinary domain knowledge
```

---

## 🚀 Local Development & Site Building

The documentation site is powered by Docusaurus with search, category sidebars, and dark/light themes:

### Prerequisites
- Node.js 18+
- npm or yarn

### Quick Start

```bash
# Clone the repository
git clone https://github.com/5aranx/networking-vault.git
cd networking-vault

# Install dependencies
npm install

# Start local interactive documentation server
npm run start
```

The site will launch at `http://localhost:3000` with hot-reloading enabled.

### Static Build & Deployment

```bash
# Generate production static site into /build
npm run build

# Preview the production build locally
npm run serve
```

---

## 🎯 Target Audience & Learning Objectives

- **Network Engineers & Sysadmins:** Clear reference for protocol headers, subnetting, CIDR, and routing decisions.
- **Cybersecurity Practitioners:** Deep-dive attack mechanics with packet flows showing how adversaries exploit network vulnerabilities and how to detect them.
- **Certification Candidates:** Structured curriculum covering concepts aligned with CompTIA Network+, Security+, and Cisco CCNA.

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

<div align="center">
  <sub>Curated reference architecture for computer networking and network security.</sub><br/>
  <b>Made by Saransh Singh</b>
</div>
