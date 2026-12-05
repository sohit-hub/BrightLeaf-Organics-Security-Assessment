# BrightLeaf Organics Security Assessment

**Tekloomy – AICTE Cybersecurity & Ethical Hacking Internship (Day 20 Capstone Project)**  
**Student:** Sohit Kushwaha  
**Offer Letter:** `TL/AICTE/OL/2026/0339`

## Project Overview
This capstone project consolidates hands-on security investigations across Network Discovery, Log Analysis, Incident Response, Digital Forensics, and Governance, Risk & Compliance (GRC) for **BrightLeaf Organics** (`websrv01`).

## Scope & Key Findings
- **Network & Service Discovery (Day 12):** `nmap -sV` reconnaissance identifying exposed services (`22/tcp`, `80/tcp`, `9929/tcp`).
- **Attack Detection & Log Analysis (Day 15):** Analyzed `auth.log` revealing 65 failed SSH attempts (60 from `203.0.113.77`), compromise of `admin` at `02:16:13`, and creation of the unauthorized persistence account `svc_update` via `sudo` at `02:16:27`.
- **Incident Response Tabletop (Day 16):** Developed a 6-phase IR playbook covering Preparation, Detection, Containment, Eradication, Recovery, and Lessons Learned.
- **Digital Forensics (Day 17):** Examined disk image `day17_copy.img` and recovered deleted evidence (`SECRET.TXT`) linking `m.shah`, `203.0.113.77`, and `svc_update`.
- **GRC & Risk Register (Day 18):** Built a 7-row prioritized Risk Register, remediation roadmap, and core security policies.

## Repository Files
- `BrightLeaf_Organics_Security_Assessment_Report.pdf` – Complete 8-page security assessment report with terminal evidence, timeline, and IR playbook.
- `BrightLeaf_Organics_Capstone_Presentation.pptx` – Final 10-slide executive presentation deck.
