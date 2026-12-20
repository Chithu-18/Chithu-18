<div align="center">

# Hi, I'm Sree Chitharthan (`Chithu-18`) 👋

### Firewall & Network Security Engineer

Designing resilient, Zero Trust enterprise infrastructure across **FortiGate**, **SonicWall**, **IPsec/SSL VPNs**, **Microsoft Entra ID**, **Qualys VMDR**, **EDR**, and **Proxmox VE**.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Sree%20Chitharthan-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/sree-chitharthan-r-v-5a9470352)
[![Email](https://img.shields.io/badge/Email-sreechitharthan.rv%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:sreechitharthan.rv@gmail.com)
[![Certification](https://img.shields.io/badge/Qualys-Certified%20Specialist%20VMDR%202026-ED1C24?style=for-the-badge)](https://github.com/Chithu-18/Qualys-VMDR-Workflow)

</div>

---

## Core Tech Stack & Certifications

![FortiGate](https://img.shields.io/badge/FortiGate-NGFW%20%26%20SD--WAN-EE3124?style=flat-square&logo=fortinet&logoColor=white)
![SonicWall](https://img.shields.io/badge/SonicWall-Firewall%20%26%20VPN-F26522?style=flat-square)
![VPN](https://img.shields.io/badge/VPN-IPsec%20%7C%20SSL--VPN-0F172A?style=flat-square)
![Entra ID](https://img.shields.io/badge/Microsoft%20Entra%20ID-Zero%20Trust%20%26%20CA-0078D4?style=flat-square&logo=microsoft&logoColor=white)
![Qualys VMDR](https://img.shields.io/badge/Qualys-VMDR%20Certified%202026-ED1C24?style=flat-square)
![EDR](https://img.shields.io/badge/Endpoint%20Security-EDR%20%26%20Hardening-1B5E20?style=flat-square)
![Active Directory](https://img.shields.io/badge/Windows%20Server-AD%20DS%20%7C%20GPO%20%7C%20LAPS-0078D6?style=flat-square&logo=windows&logoColor=white)
![Proxmox VE](https://img.shields.io/badge/Proxmox%20VE-Hybrid%20Virtualization-E57000?style=flat-square&logo=proxmox&logoColor=white)
![PowerShell](https://img.shields.io/badge/Automation-PowerShell-5391FE?style=flat-square&logo=powershell&logoColor=white)

---

## Featured Projects

| Repository | Focus Area | Key Highlights |
| :--- | :--- | :--- |
| [**Enterprise-Network-Setup**](https://github.com/Chithu-18/Enterprise-Network-Setup) | Perimeter & Core Networking | FortiGate NGFW, dual-WAN SD-WAN failover, route-based IPsec VPN, 802.1Q VLAN segmentation, FSSO integration |
| [**Proxmox-Hybrid-Virtualization**](https://github.com/Chithu-18/Proxmox-Hybrid-Virtualization) | Virtualization & Lab Engineering | Proxmox VE hybrid architecture, isolated validation lab networks, snapshot-driven testing workflows |
| [**RDS-RDGateway-Hardening**](https://github.com/Chithu-18/RDS-RDGateway-Hardening) | Secure Remote Access | Blocking direct RDP (`3389`), TLS 443 RD Gateway proxy, CAP/RAP policies, firewall matrix, read-only PowerShell audit |
| [**EntraID-ZeroTrust-Security**](https://github.com/Chithu-18/EntraID-ZeroTrust-Security) | Cloud Identity & Zero Trust | Conditional Access JSON templates (Report-Only), phishing-resistant MFA, risky sign-in & Break-Glass runbooks |
| [**Qualys-VMDR-Workflow**](https://github.com/Chithu-18/Qualys-VMDR-Workflow) | Vulnerability Management | End-to-end VMDR lifecycle, CVSS + EPSS + CISA KEV prioritization, SLA matrix, executive reporting template |
| [**Endpoint-Hardening-AD-Baselines**](https://github.com/Chithu-18/Endpoint-Hardening-AD-Baselines) | AD DS & Endpoint Hardening | Tiered OU/GPO hierarchy, native Windows LAPS deployment guide, isolated Proxmox lab, read-only compliance script |

---

## Defense-in-Depth Approach

```mermaid
flowchart LR
    EDGE["Perimeter Security<br/>FortiGate • SonicWall<br/>IPsec / SSL VPN"] --> ID["Cloud Identity<br/>Entra ID Zero Trust<br/>Conditional Access • MFA"]
    ID --> END["Endpoint & AD DS<br/>GPO • Windows LAPS<br/>EDR • RD Gateway"]
    END --> LAB["Virtualization & Testing<br/>Proxmox VE Isolated Lab<br/>Pre-Prod Rollout Validation"]
    LAB --> VMDR["Continuous VMDR<br/>Qualys • EPSS • CISA KEV<br/>SLA Remediation & Metrics"]
    VMDR -. "Feedback Loop" .-> EDGE

    style EDGE fill:#0f172a,color:#ffffff,stroke:#38bdf8,stroke-width:2px
    style ID fill:#1e3a8a,color:#ffffff,stroke:#60a5fa,stroke-width:2px
    style END fill:#14532d,color:#ffffff,stroke:#22c55e,stroke-width:2px
    style LAB fill:#7c2d12,color:#ffffff,stroke:#f97316,stroke-width:2px
    style VMDR fill:#7f1d1d,color:#ffffff,stroke:#ef4444,stroke-width:2px
```

---

## Competency Overview

| Domain | Capabilities & Tooling |
| :--- | :--- |
| **Network & Firewall Security** | FortiGate & SonicWall policy architecture, dual-WAN SD-WAN, NAT/VIP hardening, IPS, Web/App filtering, site-to-site IPsec & SSL VPNs |
| **Identity & Access Management** | Microsoft Entra ID, Conditional Access, PIM & role separation, Break-Glass governance, Active Directory DS, FSSO, RD Gateway (CAP/RAP) |
| **Vulnerability Management & EDR** | Qualys VMDR (Certified Specialist 2026), CVSS/EPSS/CISA KEV prioritization, SLA tracking, EDR deployment & incident triage |
| **Infrastructure & Automation** | Windows Server 2022, GPO & Windows LAPS baselines, Proxmox VE virtualization, read-only PowerShell compliance auditing |
| **Security Operations** | Security operations, change management, runbook engineering, executive security reporting, audit readiness |

---

## Credentials & Recognition

| Category | Folder | Highlights |
| :--- | :--- | :--- |
| **Certificates** | [`credentials/certificates/`](credentials/certificates/) | Qualys Certified Specialist — VMDR (2026) & vendor credentials |
| **Awards** | [`credentials/awards/`](credentials/awards/) | Performance, engineering, and security excellence awards |
| **Appreciation Mails** | [`credentials/appreciation-mails/`](credentials/appreciation-mails/) | Redacted stakeholder & leadership appreciation highlights |

> Browse the full index and upload guidelines in [`credentials/README.md`](credentials/README.md).

---

## Connect

- **LinkedIn:** [linkedin.com/in/sree-chitharthan-r-v-5a9470352](https://www.linkedin.com/in/sree-chitharthan-r-v-5a9470352)
- **Email:** [sreechitharthan.rv@gmail.com](mailto:sreechitharthan.rv@gmail.com)
- **Email:** [Chithu-18.github.io](https://Chithu-18.github.io)

---

## Sanitization Disclaimer

> All technical documentation, lab topologies, scripts, and sample policies published across my portfolio repositories use sanitized RFC 1918 private subnets, RFC 5737 documentation IPs, and synthetic hostnames/domains (`corp.example.com`). No production client data, live credentials, or real public IP addresses are disclosed.
