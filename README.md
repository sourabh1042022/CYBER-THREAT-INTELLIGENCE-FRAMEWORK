# Cyber Threat Intelligence Framework

A comprehensive, enterprise-grade Cyber Threat Intelligence (CTI) program framework for the financial sector. Includes a formal threat intelligence policy, operational program framework with full lifecycle documentation, TLP-based information sharing policy, and a sample threat brief.

---

## Overview

This framework operationalizes a structured CTI capability aligned to the six-phase intelligence lifecycle. It is designed to help organizations transition from reactive to proactive security postures by institutionalizing intelligence collection, analysis, dissemination, and governance.

**Sector context:** Financial services — designed around APT groups, banking trojans, ransomware campaigns, credential theft, and supply chain risks relevant to fintech and online banking environments.

---

## Repository Structure

```
cyber-threat-intelligence-framework/
├── README.md
├── policies/
│   ├── threat-intelligence-policy.md       # Formal CTI policy — lifecycle, roles, enforcement
│   └── information-sharing-policy-tlp.md   # TLP-based information sharing governance
├── framework/
│   └── cti-program-framework.md            # Full operational program — PIRs, sources, tools, KPIs
├── diagrams/
│   ├── cti-lifecycle.md                    # Six-phase intelligence lifecycle reference
│   └── tlp-workflow.md                     # TLP classification and dissemination workflow
└── threat-briefs/
    └── emotet-resurgence-2025.md           # Sample threat brief — Emotet Epoch5 campaign
```

---

## Key Documents

### 1. Threat Intelligence Policy
Establishes the formal governance framework for all CTI activities:
- Six-phase intelligence lifecycle adherence
- Priority Intelligence Requirements (PIRs) management
- Source validation and collection standards
- Integration with SOC, IR, and risk management
- Enforcement, audit, and review cycles

**Standards aligned to:** NIST SP 800-150, MITRE ATT&CK, ISO/IEC 27010, FS-ISAC, FIRST TLP v2.0

### 2. Information Sharing Policy (TLP)
Controls how threat intelligence is classified and shared internally and externally:
- Full TLP v2.0 implementation (RED, AMBER, AMBER+STRICT, GREEN, CLEAR)
- External trust tier model (Government CERTs → ISACs → Vendors → Peers → Public)
- Pre-sharing validation checklist
- Violation detection, escalation, and incident handling procedures
- GDPR, GLBA, and regulatory compliance alignment

### 3. CTI Program Framework
Operational execution guide for running a CTI capability:
- 7 defined PIRs mapped to consumer functions
- Source inventory with collection frequency and ingestion methods
- Processing pipeline: normalization → de-duplication → whitelist filtering → confidence scoring → ATT&CK mapping
- Intelligence product types (IOC Bulletins, Actor Profiles, Strategic Briefs, Executive One-Pagers)
- Full KPI framework with targets (IAR ≥70%, FPR ≤10%, TTD ≤60 min)
- Tool stack: MISP, AlienVault OTX, Abuse.ch, Elastic Stack, Maltego, Any.Run

### 4. Emotet Threat Brief (Sample)
Demonstrates the threat brief format with a real-world scenario:
- OSINT-sourced campaign intelligence (Abuse.ch, AlienVault OTX, URLHaus)
- IOC table with IPs, domains, file hashes
- MITRE ATT&CK TTP mapping
- Recommended detection and mitigation actions

---

## Intelligence Lifecycle

```
Planning → Collection → Processing → Analysis → Dissemination → Feedback
   ↑                                                                  |
   └──────────────────── Continuous feedback loop ───────────────────┘
```

---

## Priority Intelligence Requirements (PIRs)

| PIR ID | Intelligence Question | Primary Consumers |
|---|---|---|
| PIR-01 | Which threat actors target the financial sector in our region? | CTI, SOC, CISO |
| PIR-02 | What malware TTPs target banking APIs and payment gateways? | CTI, SOC, DevSecOps |
| PIR-03 | Are credentials or infrastructure assets exposed on dark web? | CTI, IT Security |
| PIR-04 | What vulnerabilities are actively exploited in our stack? | CTI, Infrastructure |
| PIR-05 | Are we being impersonated in phishing campaigns? | CTI, Legal, Fraud |
| PIR-06 | What post-exploitation TTPs target peer financial institutions? | CTI, IR, Red Team |
| PIR-07 | Are third-party vendors experiencing active compromise? | CTI, Vendor Risk, GRC |

---

## TLP Classification Summary

| Label | Audience | Sharing Scope |
|---|---|---|
| TLP:RED | Named individuals only | No further sharing |
| TLP:AMBER | Recipient organization + clients | Limited internal distribution |
| TLP:AMBER+STRICT | Internal personnel only | No client forwarding |
| TLP:GREEN | Trusted community participants | Not for public platforms |
| TLP:CLEAR | Any audience | Unrestricted |

---

## KPI Framework

| Metric | Target |
|---|---|
| Indicator Action Rate (IAR) | ≥ 70% |
| False Positive Rate (FPR) | ≤ 10% |
| Time-to-Dissemination (tactical) | ≤ 60 minutes |
| Report Consumption Rate | ≥ 80% monthly |
| Redundancy Ratio | ≤ 5% |

---

## Frameworks & Standards Referenced

| Standard | Application |
|---|---|
| MITRE ATT&CK | TTP mapping, detection engineering, adversary profiling |
| FIRST TLP v2.0 | Information classification and sharing controls |
| NIST SP 800-150 | CTI sharing guidance |
| ISO/IEC 27010 | Inter-organizational security communications |
| STIX/TAXII 2.1 | Structured threat intelligence exchange format |
| FS-ISAC | Financial sector threat sharing community |
| Diamond Model | Intrusion analysis framework |

---

## Author

**Sourabh Kumar** — Cybersecurity Analyst  
[LinkedIn](https://www.linkedin.com/in/sourabh-kumar-73b549227/) | [Medium](https://medium.com/@sourabhkumar1043)

> Produced as part of internship research at Gardiyan System Security Technologies, July 2025.
> No proprietary or confidential organizational data is included. All intelligence examples use publicly available OSINT sources.

---

## Disclaimer

This framework is published for educational and professional reference. Threat brief examples reference publicly reported campaigns using OSINT sources only. No proprietary, classified, or client-specific intelligence is included.
