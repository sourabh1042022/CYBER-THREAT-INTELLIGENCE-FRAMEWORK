# CTI Program Framework

**Author:** Sourabh Kumar, Cybersecurity Analyst  
**Date:** July 2025  
**Sector:** Financial Services  
**Standards:** MITRE ATT&CK | Diamond Model | STIX 2.1 | FIRST TLP v2.0 | NIST SP 800-150

---

## 1. Introduction

This framework defines the operational structure, workflows, tools, and responsibilities required to implement an effective and repeatable Cyber Threat Intelligence (CTI) capability. It translates the intent of the Threat Intelligence Policy into practical execution, enabling security teams to anticipate, identify, and respond to cyber threats targeting financial systems.

**Program objectives:**
- Proactively detect adversary activity and reduce dwell time
- Enrich incident response with timely, contextual intelligence
- Inform executive risk decisions with structured threat briefings
- Align intelligence production to measurable Priority Intelligence Requirements (PIRs)

---

## 2. Priority Intelligence Requirements (PIRs)

PIRs are the foundational intelligence questions driving all collection and analysis activities. They are derived through consultation with security leadership, risk managers, SOC and IR teams, and business stakeholders. Reviewed quarterly.

| PIR ID | Intelligence Question | Intelligence Type | Primary Consumers |
|---|---|---|---|
| PIR-01 | Which threat actors are currently targeting the financial sector in our region? | Strategic / Operational | CTI, SOC, Risk, CISO |
| PIR-02 | What malware families and TTPs target online banking, fintech APIs, or payment gateways? | Tactical / Technical | CTI, SOC, DevSecOps, AppSec |
| PIR-03 | Are credentials, configs, or infrastructure assets exposed on dark web or forums? | Operational | CTI, IT Security, Compliance |
| PIR-04 | What vulnerabilities are actively exploited in the wild affecting our technology stack? | Technical | CTI, Infrastructure, Patch Mgmt |
| PIR-05 | Are we being impersonated in phishing campaigns or brand abuse targeting customers? | Operational | CTI, Legal, Communications, Fraud |
| PIR-06 | What lateral movement or post-exploitation TTPs are used against peer financial institutions? | Tactical | CTI, IR, Red Team |
| PIR-07 | Are third-party vendors in our supply chain experiencing active compromise? | Strategic | CTI, Vendor Risk, Procurement, GRC |

---

## 3. Intelligence Sources and Collection Plan

### 3.1 Source Classification

| Source Type | Description |
|---|---|
| OSINT | Publicly available threat data (IOCs, actor profiles, malware samples) from trusted feeds |
| Commercial Feeds | Subscription-based threat intelligence |
| Internal Telemetry | EDR, SIEM, firewall, UBA, proxy logs from own infrastructure |
| Information Sharing Communities | FS-ISAC, CERT-IN, and other sector-based trust groups |
| Government Advisories | CERTs, NCSC, RBI-CSIRT alerts and bulletins |

### 3.2 Source Inventory

| Source | Type | Relevance | Collection Method | Frequency |
|---|---|---|---|---|
| AlienVault OTX | OSINT | APT campaigns, malware families, IOCs | API-based ingestion | Daily |
| Abuse.ch Feodo Tracker | OSINT | Banking trojans, malware C2 domains/IPs | CSV download + enrichment | Hourly |
| blocklist.de | OSINT | Network threats, SSH brute force IPs | Auto-pull via cron | Daily |
| PhishTank / URLhaus | OSINT | Phishing domains, brand abuse indicators | Manual + threat connector | Daily |
| FS-ISAC | Community | Sector-specific TTPs and threat actor info | Encrypted portal | As released |
| Internal SIEM | Internal | Real-time detections, IOC correlation | SIEM API | Real-time |
| EDR Platform | Internal | Host behavior, file execution, lateral movement | Log forwarding + query | Real-time |
| CERT-IN / RBI Advisories | Government | National threat alerts, banking exploits | Email + portal | Event-driven |

### 3.3 Collection Architecture

**Automation:** API-based collectors (Python scripts) pull daily indicators into MISP or custom enrichment store.

**Manual Collection:** Analysts enrich high-confidence indicators via VirusTotal, Shodan, and public repositories during active investigations.

**Filtering:** Raw feeds are filtered against known-benign infrastructure (Google, Microsoft), deduplicated, and tagged with metadata (confidence, actor, malware family) before entering the enrichment pipeline.

**Governance:** All collection methods must comply with legal requirements. No intelligence collected through unauthorized scanning or scraping. Third-party sources reviewed quarterly.

---

## 4. Intelligence Processing and Normalization

### 4.1 Processing Pipeline

```
Ingest raw data
      ↓
Normalize to common schema (STIX 2.1 / JSON)
      ↓
De-duplicate across time windows and sources
      ↓
Apply whitelist filters (known-good infrastructure)
      ↓
Enrich (GeoIP, VirusTotal, AbuseIPDB, Shodan)
      ↓
Tag: TLP level | Confidence | TTL | Threat type | ATT&CK mapping
      ↓
Push to MISP / enrichment store for analysis
```

### 4.2 Standardization Procedures

| Task | Details |
|---|---|
| Format normalization | Convert to unified JSON or STIX 2.1 bundles |
| De-duplication | Hash comparison and TTL tracking across feeds |
| Whitelist filtering | Suppress known-good infrastructure from Microsoft, AWS, Google |
| Confidence scoring | LOW / MEDIUM / HIGH based on source reliability and corroboration |
| Threat actor tagging | Link IOCs to known actor profiles where attribution is available |
| ATT&CK mapping | Correlate behaviors to MITRE ATT&CK tactics and techniques |
| Timestamping / TTL | Assign creation time, observation time, and expiration for short-lived indicators |

### 4.3 Enrichment Stack

| Tool / Platform | Purpose |
|---|---|
| VirusTotal API | File hash and URL enrichment |
| Shodan | Host fingerprinting, port and service exposure |
| AbuseIPDB / IPVoid | IP reputation scoring |
| MISP Taxonomies | Structured tagging and classification |
| WHOIS & GeoIP APIs | Location, ASN, domain metadata |
| MITRE ATT&CK Navigator | Behavioral mapping of observed patterns |

---

## 5. Intelligence Analysis and Production

### 5.1 Levels of Analysis

| Level | Focus | Target Audience |
|---|---|---|
| Tactical | IOCs, infrastructure, short-term defensive actions | SOC Analysts, IR Team |
| Operational | Threat actor profiles, active campaigns, attack flows | CTI Analysts, IR Leads |
| Strategic | Industry trends, long-term risk assessments | CISO, Executives, Risk Management |

### 5.2 Analytical Frameworks

- **MITRE ATT&CK Mapping** — TTPs mapped to tactics/techniques to improve detection logic and incident classification
- **Diamond Model of Intrusion Analysis** — Structures investigation across Adversary, Capability, Infrastructure, and Victim
- **Kill Chain Contextualization** — Places threat events along the intrusion lifecycle to assess progression and dwell time
- **Adversary Profiling** — Historical context, known affiliations, typical tools, and attribution confidence
- **Campaign Correlation** — Links discrete IOCs and behavioral patterns to known threat actor campaigns

### 5.3 Intelligence Product Types

| Product | Purpose | Frequency |
|---|---|---|
| IOC Bulletins | IPs, URLs, hashes for blocking/detection | As-needed |
| Threat Actor Profiles | Adversary behavior, tooling, and intent | Monthly or per-campaign |
| Malware Campaign Reports | Attack chains, infrastructure, payload behaviors | Per high-severity event |
| Strategic Threat Briefs | Business-aligned overview of major threat shifts | Quarterly |
| Executive One-Pagers | Plain-language summaries for leadership | Ad hoc / executive request |
| SOC Detection Notes | ATT&CK context for alert tuning | Weekly or per IOC batch |

### 5.4 Confidence and TLP Requirements

Every intelligence product must include:
- **Confidence Assessment** (High / Medium / Low) based on: source reliability, cross-source corroboration, analyst validation
- **TLP Classification** per Information Sharing Policy
- **Limitations and Caveats** (attribution uncertainty, IOC lifespan, single-source intelligence)

---

## 6. Intelligence Dissemination

### 6.1 Target Recipients and Formats

| Recipient | Format | Delivery Method | Frequency |
|---|---|---|---|
| SOC Team | IOC Bulletins, Detection Notes | SIEM Dashboards, Secure Email | Real-time / Weekly |
| IR Team | Campaign Reports, Malware TTP Summaries | CTI Portal, Analyst Briefings | Per Incident |
| IT/Network Operations | Infrastructure Threat Advisories | Encrypted Reports, Jira | Weekly |
| CISO / Risk Leadership | Strategic Briefs, One-Pagers | Secure PDF via Exec Channel | Monthly / On-Demand |
| Red/Blue Teams | Threat Actor Profiles, TTP Trends | Internal Wiki, PDF Reports | Quarterly |
| GRC / Compliance | Regulatory Updates, FS-ISAC Syncs | Policy Memos, Secure Share | Event-driven |

### 6.2 Emergency Distribution Protocol

For critical threats requiring immediate action:
- High-confidence TLP:RED/AMBER alerts escalated directly to SOC Manager and CISO
- Real-time IOC packages pushed to SIEM and endpoint controls **within 30 minutes** of confirmation
- All urgent communications logged with timestamp, recipients, and acknowledgment status

---

## 7. Tools and Platforms

### Core CTI Stack

| Category | Tool | Purpose |
|---|---|---|
| Threat Intelligence Platform | MISP | Central hub for IOC storage, correlation, and sharing (STIX/TAXII) |
| OSINT Collection | AlienVault OTX, Abuse.ch, ThreatFox, blocklist.de | External IOC feeds |
| Enrichment | VirusTotal, Shodan, AbuseIPDB, CIRCL Passive DNS | IOC context and reputation |
| Analysis | MITRE ATT&CK Navigator, Elastic Stack, Maltego | TTP mapping, correlation, visualization |
| Malware Analysis | Any.Run / CAPEv2, Intezer Analyze, Hybrid Analysis | Dynamic sandboxing and classification |
| SIEM Integration | Elastic Security, Splunk ES | Direct IOC and rule injection |
| Endpoint | Microsoft Defender, EDR/XDR | IOC upload for detection/prevention |
| Dissemination | Jira/ServiceNow, Confluence, TAXII Server | Ticket routing, report delivery, partner feeds |

### Access Controls
- RBAC enforced for all TIP access (analysts, viewers, contributors)
- All indicator updates, sharing actions, and user accesses are logged
- TLP enforcement mandatory in all tools
- IOC data retention: 30–90 days for C2s; 12 months for structured intelligence

---

## 8. KPI Framework

| Metric | Definition | Target |
|---|---|---|
| Indicator Action Rate (IAR) | % of IOCs used in detections or blocks | ≥ 70% |
| False Positive Rate (FPR) | % of IOCs triggering incorrect/irrelevant alerts | ≤ 10% |
| Threat Actor Coverage | Number of tracked actors relevant to financial sector | Updated quarterly |
| Report Consumption Rate | % of intelligence products accessed by recipients | ≥ 80% monthly |
| Time-to-Dissemination (TTD) | Avg time from IOC creation to SOC delivery | ≤ 60 minutes (tactical) |
| Feedback Turnaround Time | Avg time for recipients to respond to intelligence | ≤ 3 days |
| Redundancy Ratio | % of duplicate indicators across feeds | ≤ 5% |

---

## 9. Governance

### 9.1 Governance Structure

| Role | Responsibility |
|---|---|
| CTI Program Owner | Overall accountability; alignment with CISO, risk, and SOC leadership |
| CTI Lead Analyst | Day-to-day operations, reporting, cross-team integration |
| Threat Intel Analysts | Collection, analysis, enrichment, report production |
| Red Team Liaison | Intelligence validation via adversary simulation |
| GRC / Legal Advisor | Compliance implications of intelligence sharing and TLP enforcement |
| CTI Review Board | Quarterly review — approves PIR updates, new tools, sharing partnerships |

### 9.2 Policy Review Schedule

| Document | Review Frequency |
|---|---|
| Threat Intelligence Policy | Annual (or post-incident) |
| CTI Program Framework | Annual (or post-incident) |
| Information Sharing Policy | Annual (or post-incident) |
| Standard Operating Procedures | Every 6 months |
| TLP Tag Audits | Monthly |

### 9.3 Regulatory Alignment

| Framework | Application |
|---|---|
| NIST 800-53 / CSF | Continuous monitoring, incident response integration |
| ISO/IEC 27001 | Policy control, access governance, documentation |
| GDPR / Data Privacy | PII redaction and anonymization in shared reports |
| FFIEC CAT | Threat intelligence maturity and situational awareness |

---

## 10. References

- [MITRE ATT&CK](https://attack.mitre.org/)
- [FIRST TLP v2.0](https://www.first.org/tlp/)
- [NIST SP 800-150](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-150.pdf)
- [STIX/TAXII 2.1](https://oasis-open.github.io/cti-documentation/)
- [MISP Project](https://www.misp-project.org/)
- [AlienVault OTX](https://otx.alienvault.com/)
- [Abuse.ch](https://abuse.ch/)
- [FS-ISAC](https://www.fsisac.com/)
