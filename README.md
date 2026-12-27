# Soumyadip Biswas
 
**Cybersecurity researcher** · Post-Quantum Cryptography · Threat Intelligence · Detection Engineering
 
M.Tech candidate in Cyber Security at Sardar Patel University of Police, Security and Criminal Justice. Recently interned with a national critical information infrastructure protection agency in India, working on post-quantum cryptography deployment, web application red/blue team assessment, and infrastructure hardening. ISO 27001:2022 Lead Auditor.
 
[![LinkedIn](https://img.shields.io/badge/LinkedIn-biswas0xb-0A66C2?logo=linkedin&logoColor=white)](https://linkedin.com/in/biswas0xb)
[![Email](https://img.shields.io/badge/Email-soumyadip022%40gmail.com-D14836?logo=gmail&logoColor=white)](mailto:soumyadip022@gmail.com)
 
---
 
## Research Focus
 
- **Post-quantum migration:** hybrid ML-KEM key exchange for HTTPS and SSH, and measuring cryptographic posture across real services
- **Threat intelligence:** unifying MITRE ATT&CK domains into a single analytical model
- **Detection engineering:** behavioral detection of malware activity using Sysmon, Sigma and YARA
- **Technology and law:** liability and child safety around AI companions
 
## Publications
 
| Title | Venue | Status |
|---|---|---|
| Design and Implementation of a Secure Post-Quantum Architecture for Collaborative Communication | 2026 International Conference on Machine Intelligence and Network Data Security (MINDS) | Published <!-- add DOI link here --> |
| TRINETRA: A Unified Cross-Domain Threat Intelligence Model Integrating Enterprise, Mobile, ICS, and Cloud ATT&CK Tactics | Journal / conference | Under review |
| When the Machines Answer Back: Liability, Childhood, and the Law of AI Companions | Book chapter | <!-- add status --> |
 
## Featured Projects
 
### network-cbom: Cryptographic Bill of Materials Scanner
Give it a domain name and it produces a CycloneDX 1.7 CBOM (JSON/XML) from DNS, TLS, SSH and certificate scanning, with HTML, CSV and SARIF reports that include a post-quantum readiness assessment. A custom pure-Python raw TLS ClientHello engine probes disabled ciphers, individual TLS 1.3 suites and PQC hybrid key-exchange groups, so the tool runs on Windows, Linux and macOS with no OpenSSL dependency. Findings map to NIST FIPS 203/204/205, CNSA 2.0, NIST SP 800-52/800-57 and PCI DSS v4.0.1.
<!-- add repo link: https://github.com/MrB1sw4s/network-cbom -->
 
### [tracexec](https://github.com/MrB1sw4s/tracexec): Behavioral Malware Detection Lab
A SOC-emulation environment built on Sysmon and Windows Event Forwarding, with custom Sigma and YARA detections mapped to MITRE ATT&CK T1055 (process injection) and T1547.001 (registry run keys).
 
### [Implementing-Blockchain-on-AV-Security](https://github.com/MrB1sw4s/Implementing-Blockchain-on-AV-Security): Telemetry Integrity for Autonomous Vehicles
A Python simulation of GPS, infrared and speed telemetry whose integrity is protected with blockchain hashing, with a Flask dashboard.
 
### More
- [Build-Homelab](https://github.com/MrB1sw4s/Build-Homelab): a headless homelab on repurposed hardware with a Raspberry Pi
- [Travel-Router-with-Pi](https://github.com/MrB1sw4s/Travel-Router-with-Pi): a hardened travel router on custom OpenWrt firmware
 
## Tech Stack
 
**Languages:** Python · Bash · PowerShell · C · SQL
**Security:** Nmap · Wireshark · Burp Suite · OWASP ZAP · Metasploit · Sysmon · Sigma · YARA · Suricata
**Standards:** NIST PQC (FIPS 203/204/205) · CNSA 2.0 · CycloneDX · MITRE ATT&CK · ISO 27001:2022 · NIST CSF · OWASP Top 10
**Systems:** Linux · Proxmox · KVM/QEMU · OpenWrt · Flask · SQLAlchemy
 
## Background
 
Earlier in my career I spent time on CTF platforms (peaked at global rank #2949 on TryHackMe) and built hands-on labs. These days my focus is research.
 
