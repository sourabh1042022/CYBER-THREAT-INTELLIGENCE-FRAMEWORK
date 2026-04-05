# Information Sharing Policy — Traffic Light Protocol (TLP)

**Author:** Sourabh Kumar, Cybersecurity Analyst  
**Date:** July 2025  
**Standard:** FIRST TLP v2.0 | GDPR | GLBA | ISO/IEC 27010 | NIST SP 800-150

---

## 1. Purpose and Scope

This policy defines the rules, responsibilities, and protocols for sharing and receiving cyber threat intelligence (CTI) both within the organization and with trusted external entities. It ensures that all information sharing activities are conducted securely, responsibly, and in a manner that maximizes threat awareness while minimizing data leakage, regulatory exposure, and operational risk.

**This policy applies to:**
- All internal stakeholders involved in CTI production, consumption, or redistribution (CTI team, SOC, IR, risk management, executive leadership)
- All external entities (CERT-IN, FS-ISAC, peer financial institutions, vendors, law enforcement) under formal agreements
- All formats of shared information: IOCs, threat actor profiles, malware reports, TTPs, strategic advisories, and intelligence summaries

This policy is binding across all business units and subsidiaries, subject to audit and enforcement under the authority of the CISO and CTI Program Owner.

---

## 2. Objectives

| Objective | Description |
|---|---|
| Enable proactive threat detection | Timely dissemination of IOCs, TTPs, and actor profiles to SOC and IR for rapid mitigation |
| Establish trust-based external collaboration | Formal sharing channels with ISACs, CERTs, and law enforcement |
| Ensure controlled dissemination | Strict access boundaries through TLP enforcement |
| Maintain regulatory compliance | Adherence to GDPR, GLBA, SEBI, RBI directives, and vendor contracts |
| Preserve operational integrity | Prevent unauthorized disclosures that could compromise investigations |
| Enable automation and auditability | Logging of all dissemination actions via TAXII, APIs, and TIPs |

---

## 3. Information Classification — Traffic Light Protocol (TLP)

The organization adheres strictly to **TLP version 2.0** as defined by FIRST.org.

### TLP Classification Table

| Label | Permitted Recipients | Sharing Scope | Typical Use |
|---|---|---|---|
| **TLP:RED** | Named individuals only | No further sharing permitted | Active incident coordination, law enforcement |
| **TLP:AMBER** | Recipient organization + clients/customers | Limited distribution | Operational threat intelligence, campaign reports |
| **TLP:AMBER+STRICT** | Internal personnel of recipient org only | No client/customer forwarding | Internal-only sensitive intelligence |
| **TLP:GREEN** | All trusted community participants | Not for public platforms | Community-level IOC sharing, sector bulletins |
| **TLP:CLEAR** | Any audience | Unrestricted, including public | Published advisories, public threat briefs |

### 3.1 Tagging Requirements
- All intelligence reports, bulletins, IOCs, and feeds must include a TLP label in both the file header/metadata and the footer/filename
- Intelligence without a TLP designation defaults to **TLP:AMBER+STRICT** pending review

### 3.2 Handling Rules
- Dissemination systems must enforce TLP-based filters restricting recipients
- Human recipients must be trained annually on TLP handling responsibilities
- TLP reclassification requires approval from the CTI Program Owner and the original source (if external)
- Violations of TLP boundaries must be logged, investigated, and escalated per Section 9

### 3.3 TLP Enforcement in Automation
TLP classification is automatically enforced by:
- MISP/TIP platforms using TAXII/STIX protocols
- Internal Slack, email, and ticketing systems with TLP-based access filters
- API integrations with external sharing partners (FS-ISAC, CERT-IN)

---

## 4. Intelligence Types and Default TLP

| Category | Description | Format | Default TLP |
|---|---|---|---|
| Strategic | High-level analysis for executive decisions, trend forecasting | PDF reports, threat briefs | TLP:GREEN or TLP:AMBER |
| Operational | Active campaigns, threat actor operations, sector-specific targeting | Actor dossiers, campaign timelines | TLP:AMBER |
| Tactical | IOCs, detection signatures, known malicious infrastructure | IPs, hashes, URLs, Sigma/YARA rules | TLP:AMBER+STRICT |
| Technical | Low-level artifacts for forensics — malware binaries, PCAPs | Malware samples, sandbox output | TLP:RED or TLP:AMBER |
| Internal Insights | Organization's own IR cases, SOC telemetry, phishing analysis | Internal ticket logs, forensic reports | TLP:AMBER+STRICT |

### Pre-Sharing Validation Checklist

Before any external sharing, intelligence must pass:
- [ ] TLP label embedded and correctly mapped
- [ ] PII redacted or removed (per DLP policy)
- [ ] Technical accuracy and confidence score assigned
- [ ] Source attribution labeled (if available)
- [ ] Authorized by CTI Program Lead or Tier-2 Analyst

---

## 5. Authorized Entities and External Trust Tiers

### Internal Authorized Roles

| Role | Privileges |
|---|---|
| CTI Program Owner | Final approval for external sharing and TLP enforcement |
| SOC Manager / IR Lead | Approve operational/tactical sharing with partner SOCs |
| Tier-2 CTI Analysts | Draft intelligence, assign TLP, recommend recipients — cannot share without approval |
| CISO / DPO | Authorize sharing of regulated or cross-border intelligence |
| Red Team / Threat Hunters | Consume CTI internally — cannot disseminate externally |

### External Trust Tiers

| Trust Tier | Entity Type | Examples | Max TLP Allowed |
|---|---|---|---|
| Tier 1 | Government CERTs / Law Enforcement | CERT-IN, NCIIPC, INTERPOL | TLP:RED (case-by-case) |
| Tier 2 | Sector ISACs and Regulatory Bodies | FS-ISAC, RBI, SEBI | TLP:AMBER |
| Tier 3 | Contracted Threat Intel Vendors | Group-IB, Recorded Future, Mandiant | TLP:AMBER+STRICT |
| Tier 4 | Peer Financial Institutions (with MOU) | Partner banks, insurance providers | TLP:GREEN |
| Tier 5 | Public OSINT Feeds | Abuse.ch, AlienVault OTX, blocklist.de | TLP:CLEAR only |

### Trust Validation Requirements
Before sharing with any external entity:
- [ ] NDA or MOU on file
- [ ] TLP enforcement capability confirmed
- [ ] Recipient identity and role verified
- [ ] Secure communication channel established (TAXII, PGP)
- [ ] Annual trust re-assessment scheduled

---

## 6. Approved Dissemination Channels

| Channel | Use Case | Security Controls |
|---|---|---|
| Threat Intelligence Platform (TIP/MISP) | Primary hub for structured CTI (IOCs, TTPs, STIX/TAXII feeds) | RBAC, API key restrictions, TLP tagging |
| Encrypted Email (PGP/S-MIME) | Human-readable reports to trusted partners | End-to-end encryption, DLP scanning |
| Secure Messaging (Mattermost, Signal) | Rapid sharing during live incident coordination | E2E encryption, message expiration |
| SIEM Integration (Splunk/ELK) | Direct IOC injection to SOC and IR | Source tagging, TLP-based alerting |
| Internal Knowledge Base (Confluence) | Strategic CTI for executives and leadership | Access control, version history, read logging |

### TLP Channel Controls

| TLP Level | Channel Rules |
|---|---|
| TLP:RED | Direct encrypted communication only (PGP or in-person). No automated forwarding. No platform storage. |
| TLP:AMBER / AMBER+STRICT | TIP with granular access groups. SIEM ingest to closed roles only. Embedded machine-readable tagging mandatory. |
| TLP:GREEN | Internal documentation and analyst channels. Cannot be posted to public websites or mailing lists. |
| TLP:CLEAR | Unrestricted sharing, including public. Still subject to internal brand/reputational review. |

---

## 7. Violations and Incident Handling

### 7.1 Definition of Violations
A violation includes but is not limited to:
- Disseminating TLP:RED intelligence to unauthorized recipients
- Sharing TLP:AMBER+STRICT data outside the organization
- Using unapproved channels (unencrypted email, public platforms)
- Omitting or downgrading a TLP label prior to dissemination
- Failing to log dissemination activities or bypassing approval workflows
- Forwarding third-party intelligence without respecting original sharing conditions

### 7.2 Incident Response Procedure

**Step 1 — Containment:**
- Block external communications if required
- Revoke access to relevant TIP folders
- Recall or expire misdirected content

**Step 2 — Notification:**
- Report to CTI Program Owner and CISO within 2 hours
- Notify Legal/DPO if PII or regulatory exposure involved
- Inform original intelligence source if externally received

**Step 3 — Investigation:**
- Full review of event logs, user actions, and TLP classifications
- Root cause analysis and violation severity classification (Low / Medium / High / Critical)

**Step 4 — Remediation:**
- Mandatory retraining of involved personnel
- Revocation of sharing privileges for repeated or severe violations
- Policy or tool updates to prevent recurrence

### 7.3 Escalation Hierarchy

```
CTI Program Owner
       ↓
     CISO
       ↓
Information Governance Board / Risk Committee
```

---

## 8. Policy Governance

| Function | Responsibility |
|---|---|
| CISO | Final approval authority for policy enactment, exceptions, and enforcement |
| CTI Program Owner | Day-to-day implementation, training, and dissemination control |
| Data Protection Officer (DPO) | Ensures sharing aligns with GDPR, RBI data privacy regulations |
| Legal & Compliance | Reviews legal implications of data exchange and breach escalations |

### Review Cycle

| Review Type | Frequency | Trigger |
|---|---|---|
| Scheduled | Every 12 months | Standard reassessment |
| Ad-hoc | As needed | Major security incidents, compliance updates, partner policy changes |
| Post-incident | Within 10 business days | Any CTI sharing violation |

---

## 9. References

- [FIRST TLP v2.0](https://www.first.org/tlp/)
- [NIST SP 800-150 — Cyber Threat Information Sharing](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-150.pdf)
- [ISO/IEC 27010:2015](https://www.iso.org/standard/68427.html)
- [FS-ISAC](https://www.fsisac.com/)
- [MITRE ATT&CK](https://attack.mitre.org/)
- [STIX/TAXII 2.1 — OASIS Standard](https://oasis-open.github.io/cti-documentation/)
