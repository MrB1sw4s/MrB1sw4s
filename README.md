<!-- ───────────────────────── HEADER ───────────────────────── -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=210&section=header&text=Soumyadip%20Biswas&fontSize=50&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Cybersecurity%20Researcher&descSize=20&descAlignY=60&descColor=00e5ff" alt="header"/>
</p>

<p align="center">
  <a href="https://github.com/MrB1sw4s">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&pause=1200&color=00E5FF&center=true&vCenter=true&width=720&lines=Post-Quantum+Cryptography+%7C+ML-KEM+%2F+FIPS+203;Cryptographic+Bill+of+Materials+(CBOM)+%26+PQC+Readiness;Threat+Intelligence+%7C+MITRE+ATT%26CK;Detection+Engineering+%7C+Sigma+%2B+YARA;Red+%2F+Blue+Team+Web+Application+Assessment" alt="typing animation"/>
  </a>
</p>

<p align="center">
  <a href="https://linkedin.com/in/biswas0xb"><img src="https://img.shields.io/badge/LinkedIn-biswas0xb-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/></a>
  <a href="mailto:soumyadip022@gmail.com"><img src="https://img.shields.io/badge/Email-Contact-D14836?style=for-the-badge&logo=gmail&logoColor=white"/></a>
  <img src="https://img.shields.io/badge/ISO%2027001%3A2022-Lead%20Auditor-00e5ff?style=for-the-badge&logo=letsencrypt&logoColor=black"/>
  <img src="https://img.shields.io/badge/GATE-2024%20Qualified-2ea44f?style=for-the-badge"/>
</p>

---

## `$ whoami`

```console
soumyadip@research:~$ cat profile.txt
role        : Cybersecurity researcher (M.Tech, Cyber Security)
institution : Sardar Patel University of Police, Security and Criminal Justice
recent      : Intern, national critical information infrastructure protection agency (Jun-Oct 2026)
focus       : PQC migration | CBOM | threat intelligence | detection engineering
status      : publishing, building, breaking things (authorized)
```

---

## 🔬 Research

| | Publication | Venue | Status |
|:-:|---|---|:-:|
| 🔐 | **Design and Implementation of a Secure Post-Quantum Architecture for Collaborative Communication** | 2026 International Conference on Machine Intelligence and Network Data Security (MINDS) | ![Published](https://img.shields.io/badge/-Published-2ea44f) <!-- add DOI link --> |
| 🛰️ | **TRINETRA:** A Unified Cross-Domain Threat Intelligence Model Integrating Enterprise, Mobile, ICS, and Cloud ATT&CK Tactics | Journal / conference | ![Under review](https://img.shields.io/badge/-Under%20review-f0ad4e) |
| ⚖️ | **When the Machines Answer Back:** Liability, Childhood, and the Law of AI Companions | Book chapter | <!-- add status --> |

---

## 🚀 Featured Projects

### 🧬 network-cbom: Cryptographic Bill of Materials Scanner
<!-- add repo link: https://github.com/MrB1sw4s/network-cbom -->
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![CycloneDX](https://img.shields.io/badge/CycloneDX-1.7-1f6feb?style=flat-square)
![PQC](https://img.shields.io/badge/PQC-Readiness-00e5ff?style=flat-square)
![Cross-platform](https://img.shields.io/badge/Windows%20%7C%20Linux%20%7C%20macOS-555?style=flat-square)

Give it a domain and it returns a **CycloneDX 1.7 CBOM** plus HTML, CSV and **SARIF** reports with a post-quantum readiness assessment. A custom pure-Python **raw TLS ClientHello engine** probes disabled ciphers, individual TLS 1.3 suites and PQC hybrid key-exchange groups, so it needs no OpenSSL, compiler or system libraries. Findings map to NIST FIPS 203/204/205, CNSA 2.0, NIST SP 800-52/800-57 and PCI DSS v4.0.1.

```mermaid
flowchart LR
    A[Domain] --> B[DNS lookup]
    B --> C[TLS scan<br/>raw ClientHello]
    B --> D[SSH scan]
    C --> E[Certificate analysis]
    D --> F[Findings engine]
    E --> F
    F --> G[CycloneDX 1.7 CBOM<br/>JSON / XML]
    F --> H[HTML + CSV report]
    F --> I[SARIF<br/>PQC readiness]
```

<table>
<tr>
<td width="50%" valign="top">

### 🛡️ [tracexec](https://github.com/MrB1sw4s/tracexec)
![Sysmon](https://img.shields.io/badge/Sysmon-0078D4?style=flat-square&logo=windows&logoColor=white)
![Sigma](https://img.shields.io/badge/Sigma-555?style=flat-square)
![YARA](https://img.shields.io/badge/YARA-b22222?style=flat-square)

Behavioral malware detection lab: Sysmon + Windows Event Forwarding SOC emulation with custom Sigma and YARA rules for **T1055** and **T1547.001**.

</td>
<td width="50%" valign="top">

### 🚗 [Blockchain on AV Security](https://github.com/MrB1sw4s/Implementing-Blockchain-on-AV-Security)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000?style=flat-square&logo=flask&logoColor=white)

Autonomous vehicle telemetry simulation (GPS, infrared, speed) with blockchain-hashed integrity and a live Flask dashboard.

</td>
</tr>
</table>

<sub>Also: [Build-Homelab](https://github.com/MrB1sw4s/Build-Homelab) · [Travel-Router-with-Pi](https://github.com/MrB1sw4s/Travel-Router-with-Pi)</sub>

---

## 🧰 Arsenal

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,bash,powershell,c,linux,flask,sqlite,git,vscode&theme=dark" alt="skills"/>
</p>

| Domain | Tools & Standards |
|---|---|
| **Cryptography** | ML-KEM · NIST FIPS 203/204/205 · CNSA 2.0 · CycloneDX CBOM · TLS 1.3 · SSH |
| **Offensive / Assessment** | Nmap · Burp Suite · OWASP ZAP · Metasploit · Playwright |
| **Defensive / Detection** | Sysmon · Sigma · YARA · Suricata · Wireshark · MITRE ATT&CK |
| **Infrastructure** | Proxmox · KVM/QEMU · OpenWrt · Linux hardening · WSUS |
| **Governance** | ISO 27001:2022 · NIST CSF · OWASP Top 10 · PCI DSS |

---

## 📊 GitHub Stats

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=MrB1sw4s&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0f2027" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=MrB1sw4s&layout=compact&theme=tokyonight&hide_border=true&bg_color=0f2027" />
</p>

---

<p align="center">
  <sub>Former CTF grinder (peak global rank #2949 on TryHackMe), now focused on research.</sub>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:2c5364,50:203a43,100:0f2027&height=100&section=footer" alt="footer"/>
</p>
