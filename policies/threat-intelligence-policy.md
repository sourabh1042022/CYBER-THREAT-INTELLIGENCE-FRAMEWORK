# Threat Intelligence Policy

**Author:** Sourabh Kumar, Cybersecurity Analyst  
**Date:** July 2025  
**Sector:** Financial Services  
**Standards:** NIST SP 800-150 | MITRE ATT&CK | FIRST TLP v2.0 | ISO/IEC 27010 | FS-ISAC

---

## 1. Purpose

This policy establishes a formal framework for the collection, analysis, dissemination, and utilization of Cyber Threat Intelligence (CTI) to proactively defend the organization's digital assets, customer data, and financial operations.

By institutionalizing a structured CTI capability, the organization aims to transition from a reactive to a proactive security posture — enabling informed decision-making, tactical defensive enhancements, and operational readiness in response to evolving cyber threats targeting the financial sector.

---

## 2. Scope

This policy applies to all CTI activities conducted within the organization, including those performed by internal security teams, third-party service providers, and authorized intelligence partners. It governs the end-to-end intelligence lifecycle: Planning → Collection → Processing → Analysis → Dissemination → Feedback.

**Applicable roles:**
- Threat Intelligence Analysts
- Security Operations Center (SOC) personnel
- Incident Response Team members
- IT and Network Security teams
- CISO and senior risk stakeholders

**Applicable environments:**
- Cloud platforms (IaaS, PaaS, SaaS)
- On-premises infrastructure
- Hybrid and third-party hosted systems
- Any infrastructure linked to critical financial operations or customer data

**Out of scope:** Physical security intelligence, geopolitical threat tracking, or unrelated business intelligence unless explicitly included by the CISO.

---

## 3. Definitions

| Term | Definition |
|---|---|
| Cyber Threat Intelligence (CTI) | Evidence-based knowledge — including context, mechanisms, indicators, implications, and actionable advice — regarding existing or emerging threats targeting digital systems |
| Threat Intelligence Lifecycle | Six-phase process: Planning, Collection, Processing, Analysis, Dissemination, Feedback |
| Strategic Intelligence | High-level analysis for executive/board-level decisions — long-term trends and adversary motivations |
| Tactical Intelligence | Attacker TTPs relevant to defenders — improves detection and prevention |
| Operational Intelligence | Timely intelligence on active campaigns or specific threat actor activity |
| Technical Intelligence | Machine-readable IOCs (IPs, domains, hashes, URLs, malware signatures) |
| Indicator of Compromise (IOC) | Forensic artifact used to identify malicious activity (malicious IP, domain, file hash) |
| Threat Actor | Individual, group, or organization engaged in cyber operations against a target |
| Priority Intelligence Requirement (PIR) | Predefined intelligence question guiding collection and analysis |
| Traffic Light Protocol (TLP) | Standardized system (FIRST.org) for controlling information sharing sensitivity |

---

## 4. Roles and Responsibilities

| Role | Responsibilities |
|---|---|
| CISO | Oversees CTI program; approves intelligence requirements, policies, and risk communication; ensures strategic alignment |
| Threat Intelligence Analyst | Executes CTI lifecycle: collection, processing, analysis, report production, feedback integration |
| SOC Team | Ingests tactical/technical intelligence into detection systems; validates against real-time telemetry; raises CTI-driven alerts |
| IR Team | Consumes operational intelligence during active incidents to identify adversary behavior and accelerate containment |
| IT/Network Teams | Implements defensive controls based on CTI outputs (blocking, patching, configuration changes) |
| Risk/Compliance Team | Integrates strategic threat reports into enterprise risk models and regulatory audits |
| CTI Program Lead | Manages day-to-day CTI operations; maintains PIR register; ensures policy compliance |

---

## 5. Policy Statements

### 5.1 Intelligence Objectives
- The organization shall maintain a CTI capability that proactively identifies, analyzes, and communicates threats relevant to its financial assets, operations, and customers
- The CTI function shall directly support security monitoring, risk analysis, incident response, and executive decision-making

### 5.2 Threat Intelligence Lifecycle Adherence
- All CTI activities shall align with the standardized six-phase intelligence lifecycle
- Each phase shall be documented and periodically reviewed for process maturity and effectiveness

### 5.3 Intelligence Requirements Management
- A formal set of PIRs shall be maintained by the CTI team in coordination with the CISO and SOC Manager
- PIRs shall reflect threats targeting the financial industry: APT groups, ransomware, banking trojans, credential theft, and supply chain risks

### 5.4 Intelligence Source Validation and Collection
CTI analysts shall collect intelligence from:
- Reputable OSINT feeds (Abuse.ch, AlienVault OTX, blocklist.de, Spamhaus)
- Internal telemetry (firewall logs, SIEM events, EDR alerts)
- Trusted industry sharing communities (FS-ISAC)
- Threat research vendors and government CERT advisories

All sources must be evaluated for credibility, relevance, and timeliness.

### 5.5 Intelligence Analysis and Production
- Collected data shall be enriched, correlated, and transformed into actionable intelligence reports tailored for tactical, operational, or strategic use
- Intelligence products must include context, potential impact, confidence level, and recommended actions
- Technical IOCs shall be validated against internal infrastructure before dissemination

### 5.6 Internal Dissemination of Intelligence
Intelligence shall be shared on a need-to-know basis by role:

| Format | Audience | Frequency |
|---|---|---|
| Tactical alerts | SOC and IR teams | Real-time |
| Strategic briefs | Executives and risk managers | Monthly |
| Weekly threat bulletins | IT and security engineering | Weekly |

### 5.7 Feedback and Continuous Improvement
- Feedback from intelligence consumers shall be systematically collected after each dissemination cycle
- CTI workflows shall be refined quarterly based on relevance, accuracy, detection effectiveness, and consumer satisfaction

### 5.8 Integration with Incident Response
- CTI analysts shall support IR teams during active investigations by providing threat actor profiles, TTP analysis, and external correlations
- Strategic intelligence reports shall feed into formal risk assessment and threat modeling processes

### 5.9 Approved Tools and Platforms
- Only security-approved tools (MISP, approved TIPs, internal data lakes) may be used to collect, store, or process threat intelligence
- CTI data must be protected per internal data classification and handling policies

---

## 6. Enforcement and Compliance

- **Mandatory Compliance:** All personnel engaged in CTI operations must comply fully with this policy
- **Access Restrictions:** Misuse of CTI platforms, improper sharing, or bypassing dissemination protocols may result in immediate access revocation pending investigation
- **Audit and Oversight:** Security Governance or Internal Audit shall conduct quarterly audits of CTI activities
- **Violation Consequences:** Unauthorized disclosure, TLP mishandling, or failure to act on critical intelligence may result in disciplinary action up to and including termination
- **Incident Reporting:** Suspected violations or intelligence leaks must be reported immediately to the CISO or CTI Program Lead

---

## 7. Review and Update Cycle

| Review Type | Frequency | Trigger |
|---|---|---|
| Scheduled review | Bi-annually | Standard policy effectiveness assessment |
| Trigger-based review | As needed | Major incident, regulatory change, organizational change, toolset update |

All updates shall be version-controlled with a clear changelog. Revised versions require CISO approval before enforcement. Changes impacting workflows require stakeholder communication and training.

---

## 8. References

- [FIRST TLP v2.0](https://www.first.org/tlp/)
- [NIST SP 800-150 — Guide to Cyber Threat Information Sharing](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-150.pdf)
- [MITRE ATT&CK Framework](https://attack.mitre.org/)
- [FS-ISAC Intelligence Sharing Guidelines](https://www.fsisac.com/)
- [ISO/IEC 27010:2015 — Information Security Management for Inter-sector Communications](https://www.iso.org/standard/68427.html)
