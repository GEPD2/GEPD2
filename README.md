<div align="center">

```
╔══════════════════════════════════════════════════════════════════╗
║                   GEPD2 :: SECURITY RESEARCHER                   ║
║     CTI | Offensive Security | Digital Forensics (building)      ║
╚══════════════════════════════════════════════════════════════════╝
```

[![Profile Views](https://komarev.com/ghpvc/?username=GEPD2&label=PROFILE+VIEWS&color=00ff41&style=flat-square)](https://github.com/GEPD2)
[![GitHub Followers](https://img.shields.io/github/followers/GEPD2?label=FOLLOWERS&style=flat-square&color=00ff41&labelColor=0d1117)](https://github.com/GEPD2?tab=followers)
[![TryHackMe](https://img.shields.io/badge/TryHackMe-TOP%202%25-00ff41?style=flat-square&labelColor=0d1117)](https://tryhackme.com/p/GEPD1)

</div>

---

## OPERATOR PROFILE

```python
class SecurityResearcher:
    def __init__(self):
        self.handle       = "GEPD2"
        self.role         = "Security Researcher | Cyber Threat Intelligence | Post-Quantum Cryptography"
        self.education    = "Ionian University Computer Science (2023–2027)"
        self.affiliation  = "Working closely with NMSLab on cybersecurity"
        self.location     = "Corfu, Greece"
        self.contact      = "georgios.efthymiou@tuta.com"

    def current_operations(self):
        return {
            "cti"       : "Threat actor tracking, IOC pipelines, dark web intelligence collection",
            "research"  : "Post-Quantum Cryptography and quantum-resistant cryptographic systems",
            "offensive" : ["Web & network pentesting (labs, CTFs)", "Exploit development (labs)", "Wireless security (labs)"],
            "defensive" : ["Digital forensics (building)", "Network protocol analysis"],
            "platform"  : "AGENTS-HQ: local-first AI intelligence platform (any local Ollama model, no cloud AI)",
            "homelab"   : "Tailnet-only home server: SIEM (Grafana, Loki, Vector), Suricata IDS, WAF-fronted services",
            "thesis"    : "BSc thesis (in progress): Automation of Attacks on Industrial Control Systems (ICS) and their Detection with a SIEM"
        }

    def opsec_stack(self):
        return {
            "operations" : ["Parrot OS", "Kali Linux", "BlackArch", "Kali Purple"],
            "high_opsec" : ["Qubes OS", "Tails OS"],
            "methodology": "Methodical analysis and thorough documentation"
        }
```

---

## FEATURED PROJECTS

### Intelligence & CTI Infrastructure

<table>
<tr>
<td width="50%">

**[AGENTS-HQ](https://github.com/GEPD2/agents-hq)**

Local-first AI intelligence platform with 10 agents. LLM inference runs locally through Ollama, with no cloud AI or telemetry; collection modules query external sources (Shodan, Censys, VirusTotal, Tor) by design.

**Stack:** Python · FastAPI · MySQL · n8n · Ollama · Docker · Tor  
**Model:** any local Ollama model, selectable in the panel (currently Qwen3-30B, IQ3)  
**Agents:** OSINT Collector · Task Recon · RAG KB · Orchestrator · Red Team · Ghidra RE · Crypto Analysis · News Intel · Market Intel · Dark Web Monitor  
**Highlights:** evidence chain per dark web capture (SHA-256, RFC 3161 timestamps, chain-of-custody log) · offline MITRE ATT&CK mapping of findings · code-side grounding checks on LLM reports · replay and scorecard over stored runs · hardened panel (login, CSP, webhook token, loopback only) · privacy policy derived from the code  
**Status:** `ACTIVE BUILD`

</td>
<td width="50%">

**[Crypto Toolkit](https://github.com/GEPD2/encryption_app)**

Cryptography GUI spanning classical ciphers to post-quantum key encapsulation.

**Stack:** Python · Kivy  
**Covers:** Caesar · Affine · Vigenère · 11 hash functions · ML-KEM-512/768/1024 (FIPS 203), hand-ported in pure Python  
**Purpose:** Teaching the classical-to-post-quantum span  
**Status:** `OPERATIONAL`

</td>
</tr>
</table>

### Offensive Security

<table>
<tr>
<td width="50%">

**[Automation Arsenal](https://github.com/GEPD2/automation_tool)**

Offensive security automation for network reconnaissance through vulnerability testing.

**Stack:** C · Python · Bash  
**Features:** Nmap automation · XSS testing · XML injection · UDP simulation  
**Context:** Controlled lab environments  
**Status:** `OPERATIONAL`

</td>
<td width="50%">

**[Web Attack Framework](https://github.com/GEPD2/web_csan_enumeration_and_attack_tool)**

Integrated web security testing with automated scanning through credential analysis.

**Stack:** Python  
**Features:** Web enumeration · Automated scanning · Hydra integration  
**Context:** Lab and CTF environments  
**Status:** `OPERATIONAL`

</td>
</tr>
<tr>
<td width="50%">

**[CTF Toolbox](https://github.com/GEPD2/CTF-scripts)**

Automation scripts for CTFs and labs, from reconnaissance through privilege escalation.

**Stack:** Bash  
**Features:** Automated recon · Enumeration · Exploitation workflows  
**Context:** CTF competitions · TryHackMe Top 2% · HTB  
**Status:** `OPERATIONAL`

</td>
<td width="50%">

**[SATCOM-SR](https://github.com/GEPD2/satellite_simulation)**

Authenticated, post-quantum, reliable transport between a simulated satellite and a ground station over real UDP sockets.

**Stack:** Python · ML-KEM · AEAD  
**Features:** Physics-driven link model · Adversary with 15 attacks · Blue-team detectors (MITM, jamming) · ~1300 tests, mypy strict, gitleaks  
**Context:** Research and education simulator, not reviewed for operational use  
**Status:** `COMPLETE`

</td>
</tr>
<tr>
<td width="50%">

**reconchain**

Interactive engagement framework that drives external tools from one dashboard, from recon to reporting.

**Stack:** C++20 · FTXUI  
**Features:** nmap / nuclei / searchsploit orchestration · Output parsing · CVE mapping  
**Context:** Isolated VirtualBox lab with target VMs  
**Status:** `IN DEVELOPMENT` (repo not public yet)

</td>
<td width="50%">

**[NetSentinel](https://github.com/GEPD2/network_analyser)**

Network traffic analyser with live capture, anomaly detection and a validated packet crafter.

**Stack:** Python · Scapy · Kivy · Pandas  
**Features:** Port scan / SYN flood / blacklist rules · Flow statistics · Streaming pcap reader · Input validation at the controller layer  
**Status:** `IN DEVELOPMENT`

</td>
</tr>
</table>

### Networks & Embedded

<table>
<tr>
<td width="50%">

**[Off-Grid Mesh](https://github.com/GEPD2/off-grid-network)**

Encrypted LoRa mesh for text messaging with no internet, mobile network or server.

**Stack:** Python · Kivy · Meshtastic · ESP32 (TTGO LoRa32)  
**Features:** 868 MHz, AES-256 channel · Desktop app and web dashboard with CLI parity · Measurement logger  
**Context:** Ionian University; basis of the PQC-over-LoRa research below  
**Status:** `IN DEVELOPMENT` (1 node built, multi-hop not yet measured)

</td>
<td width="50%">

**Home Lab Server**

Tailnet-only home server used for monitoring and for hosting the Kyber platform.

**Stack:** Void Linux · Docker · Caddy · Tailscale  
**Features:** SIEM (Grafana, Loki, Vector) · Suricata IDS · nftables, no LAN/internet listeners · Weekly CVE checks  
**Status:** `OPERATIONAL`

</td>
</tr>
</table>

---

## THREAT INTELLIGENCE WORK

```
IOC Extraction Pipelines    : automated extraction of IPs, hashes, domains, CVEs
Dark Web Collection         : passive .onion surface monitoring, ransomware leak site tracking
Threat Actor Profiling      : actor profiles and infrastructure correlation
RAG-Augmented Analysis      : LLM-assisted CTI via local MySQL KB + local LLM
Evidence Integrity          : SHA-256, RFC 3161 timestamps, chain of custody per capture
Credential Exposure Ops     : breach database monitoring and hash analysis
```

---

## RESEARCH

```
[ DEPLOYED ]     CRYSTALS-Kyber: Bridging Theory and Practice in PQ Key Encapsulation
                 Dependency-free C implementation checked against FIPS 203 vectors
                 and notebooks. Presented at IUSCI 2026 (Ionian University, May 2026);
                 manuscript in preparation
                 Teaching platform built and deployed: 7 levels incl. an ESP32 lab,
                 server-side answers, WAF + CSP + host firewall, HTTPS only

[ IN PROGRESS ]  Cross-layer error correction for PQC key establishment over a LoRa mesh
                 ML-KEM decryption failures and channel FEC across fragments,
                 simulated dataset calibrated by real nodes

[ IN PROGRESS ]  BSc thesis: Automation of Attacks on Industrial Control Systems (ICS)
                 and their Detection with a SIEM
                 Isolated testbed, Modbus and OPC UA

[ IN PROGRESS ]  Autonomous CTI Platform (AGENTS-HQ)
                 Local AI agent stack for threat intelligence automation
                 Local LLM inference; collectors query external sources by design

[ PLANNED ]      Dark Web Telemetry Analysis
                 Passive collection methodology and IOC enrichment pipeline

[ PLANNED ]      Vulnerability Research & Responsible Disclosure
                 Start bug bounty on HackerOne, Bugcrowd, YesWeHack, Intigriti
```

Kyber platform source: [GEPD2/kyber-platform](https://github.com/GEPD2/kyber-platform)

---

## TECHNICAL ARSENAL

### Languages & Scripting
![Python](https://img.shields.io/badge/Python-0d1117?style=flat-square&logo=python&logoColor=00ff41)
![C](https://img.shields.io/badge/C-0d1117?style=flat-square&logo=c&logoColor=00ff41)
![C++](https://img.shields.io/badge/C++-0d1117?style=flat-square&logo=cplusplus&logoColor=00ff41)
![Bash](https://img.shields.io/badge/Bash-0d1117?style=flat-square&logo=gnubash&logoColor=00ff41)
![Java](https://img.shields.io/badge/Java-0d1117?style=flat-square&logo=openjdk&logoColor=00ff41)
![PHP](https://img.shields.io/badge/PHP-0d1117?style=flat-square&logo=php&logoColor=00ff41)
![MySQL](https://img.shields.io/badge/MySQL-0d1117?style=flat-square&logo=mysql&logoColor=00ff41)
![HTML5](https://img.shields.io/badge/HTML5-0d1117?style=flat-square&logo=html5&logoColor=00ff41)

### CTI & Intelligence Platform
![Tor](https://img.shields.io/badge/Tor_Network-0d1117?style=flat-square&logo=torproject&logoColor=00ff41)
![n8n](https://img.shields.io/badge/n8n-0d1117?style=flat-square&logo=n8n&logoColor=00ff41)
![ollama](https://img.shields.io/badge/ollama-0d1117?style=flat-square&logoColor=00ff41)
![Docker](https://img.shields.io/badge/Docker-0d1117?style=flat-square&logo=docker&logoColor=00ff41)

### Network & Reconnaissance
![Nmap](https://img.shields.io/badge/Nmap-0d1117?style=flat-square&logoColor=00ff41)
![Wireshark](https://img.shields.io/badge/Wireshark-0d1117?style=flat-square&logo=wireshark&logoColor=00ff41)
![EtherApe](https://img.shields.io/badge/EtherApe-0d1117?style=flat-square&logoColor=00ff41)
![Snort](https://img.shields.io/badge/Snort-0d1117?style=flat-square&logoColor=00ff41)

### Web Application Security
![Burp Suite](https://img.shields.io/badge/Burp_Suite-0d1117?style=flat-square&logoColor=00ff41)
![OWASP ZAP](https://img.shields.io/badge/OWASP_ZAP-0d1117?style=flat-square&logo=owasp&logoColor=00ff41)
![SQLmap](https://img.shields.io/badge/SQLmap-0d1117?style=flat-square&logoColor=00ff41)
![Gobuster](https://img.shields.io/badge/Gobuster-0d1117?style=flat-square&logoColor=00ff41)

### Exploitation & Post-Exploitation
![Metasploit](https://img.shields.io/badge/Metasploit-0d1117?style=flat-square&logoColor=00ff41)
![Hydra](https://img.shields.io/badge/Hydra-0d1117?style=flat-square&logoColor=00ff41)

### Reverse Engineering
![Ghidra](https://img.shields.io/badge/Ghidra-0d1117?style=flat-square&logoColor=00ff41)

### Cryptography & Password Analysis
![Hashcat](https://img.shields.io/badge/Hashcat-0d1117?style=flat-square&logoColor=00ff41)
![John the Ripper](https://img.shields.io/badge/John_the_Ripper-0d1117?style=flat-square&logoColor=00ff41)

### Digital Forensics
![Autopsy](https://img.shields.io/badge/Autopsy-0d1117?style=flat-square&logoColor=00ff41)
![YARA](https://img.shields.io/badge/YARA-0d1117?style=flat-square&logoColor=00ff41)

### Wireless Security
![Airgeddon](https://img.shields.io/badge/Airgeddon-0d1117?style=flat-square&logoColor=00ff41)

### Operating Systems

**Operations**
![Parrot OS](https://img.shields.io/badge/Parrot_OS-0d1117?style=flat-square&logoColor=00ff41)
![Kali Linux](https://img.shields.io/badge/Kali_Linux-0d1117?style=flat-square&logo=kalilinux&logoColor=00ff41)
![Kali Purple](https://img.shields.io/badge/Kali_Purple-0d1117?style=flat-square&logo=kalilinux&logoColor=00ff41)
![BlackArch](https://img.shields.io/badge/BlackArch-0d1117?style=flat-square&logo=archlinux&logoColor=00ff41)

**High OPSEC**
![Qubes OS](https://img.shields.io/badge/Qubes_OS-0d1117?style=flat-square&logoColor=00ff41)
![Tails OS](https://img.shields.io/badge/Tails_OS-0d1117?style=flat-square&logoColor=00ff41)

---

## COMPETENCIES

```yaml
Cyber Threat Intelligence:
  - Dark web monitoring & passive .onion collection
  - Threat actor profiling
  - IOC extraction, enrichment & correlation
  - Automated CTI pipeline development
  - OSINT, open-source intelligence collection

Offensive Security:
  - Web and network penetration testing in labs and CTFs
  - Exploit development (labs)
  - CTF: TryHackMe Top 2% | HackTheBox

Digital Forensics (building):
  - Storage media imaging and file recovery
  - Autopsy, YARA rules
  - Evidence integrity and chain of custody (learning)
  - Network protocol analysis with Wireshark
  - SIEM searches and Snort IDS (labs)

Research:
  - Post-quantum cryptography: CRYSTALS-Kyber / ML-KEM (FIPS 203)
  - Basic reverse engineering with Ghidra
  - AI agent development for security automation
  - Wireless security assessment (labs)
  - Secure transport design (SATCOM-SR)
  - LoRa / Meshtastic mesh networking (1 node, developing)
  - BSc thesis (in progress): Automation of Attacks on ICS and their Detection with a SIEM
```

---

## OPERATIONAL OBJECTIVES

**Threat Intelligence Platform**
- [x] Agent-10 Dark Web Monitor: Tor-routed crawler + IOC pipeline
- [x] Agent-04 Master Orchestrator: routing across agents
- [x] Evidence-integrity module: SHA-256, RFC 3161 timestamps, chain-of-custody log
- [x] MITRE ATT&CK auto-mapping for Dark Web Monitor findings
- [ ] Evidence module aligned with ISO/IEC 27037

**Security Research**
- [x] CRYSTALS-Kyber teaching platform built and deployed
- [ ] BSc thesis: Automation of Attacks on Industrial Control Systems (ICS) and their Detection with a SIEM
- [ ] Complete and publish the CRYSTALS-Kyber manuscript
- [ ] Off-Grid Mesh: first multi-hop measurement, then the PQC-over-LoRa paper
- [ ] First responsible disclosure via HackerOne/Bugcrowd
- [ ] Dark web telemetry analysis methodology writeup

**Certifications**
- [x] Basel Institute on Governance: Open-source Intelligence (OSINT), eLearning certificate (2026)
- [x] Basel Institute on Governance: Data Cleaning and Harvesting, eLearning certificate (2026)
- [x] Basel Institute on Governance: Visualise Cases and Flows of Money, eLearning certificate (2026)
- [x] Basel Institute on Governance: Financial Analysis using Excel, eLearning certificate (2026)
- [x] Basel Institute on Governance: Source and Application of Funds Analysis, eLearning certificate (2027)
- [ ] Basel Institute on Governance: Operational Analysis of Suspicious Transaction Reports (next)
- [ ] PNPT, TCM Security (Practical Network Penetration Tester)
- [ ] CompTIA CySA+ (Cybersecurity Analyst)
- [ ] OSCP (Offensive Security Certified Professional)
- [ ] Entry-level DFIR certification (BTL1 or CCD)

**Competition & Community**
- [ ] Hellenic University Hack 2026
- [x] Research presentation: CRYSTALS-Kyber case study, 2nd Ionian University Student Conference in Informatics (IUSCI 2026)
- [ ] Technical writeups for CTF solutions & vulnerability research

---

## SECURE COMMS

<div align="center">

[![Email](https://img.shields.io/badge/georgios.efthymiou@tuta.com-0d1117?style=flat-square&logo=tutanota&logoColor=00ff41)](mailto:georgios.efthymiou@tuta.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0d1117?style=flat-square&logo=linkedin&logoColor=00ff41)](https://www.linkedin.com/in/%CE%B3%CE%B5%CF%8E%CF%81%CE%B3%CE%B9%CE%BF%CF%82-%CE%B5%CF%85%CE%B8%CF%85%CE%BC%CE%AF%CE%BF%CF%85-4520883b1/)
[![HackTheBox](https://img.shields.io/badge/HackTheBox-0d1117?style=flat-square&logo=hackthebox&logoColor=00ff41)](https://app.hackthebox.com/public/users/2158940)
[![TryHackMe](https://img.shields.io/badge/TryHackMe-0d1117?style=flat-square&logo=tryhackme&logoColor=00ff41)](https://tryhackme.com/p/GEPD1)

*Encrypted communication preferred: tuta.com natively supports end-to-end encryption.*

</div>

---

<div align="center">

```
Security research, threat intelligence, and defensive engineering.
All offensive work is done in labs, CTFs and controlled environments.
```

</div>
