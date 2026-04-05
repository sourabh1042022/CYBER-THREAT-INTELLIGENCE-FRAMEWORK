# CTI Intelligence Lifecycle

A reference diagram and description of the six-phase Cyber Threat Intelligence lifecycle used in this framework.

---

## The Six-Phase Intelligence Lifecycle

```
┌─────────────────────────────────────────────────────────────┐
│                                                             │
│   ┌──────────┐     ┌────────────┐     ┌───────────────┐    │
│   │  1.       │────▶│  2.        │────▶│  3.           │    │
│   │ Planning  │     │ Collection │     │  Processing   │    │
│   │& Direction│     │            │     │& Normalization│    │
│   └──────────┘     └────────────┘     └───────────────┘    │
│         ▲                                      │            │
│         │                                      ▼            │
│   ┌──────────┐     ┌────────────┐     ┌───────────────┐    │
│   │  6.       │◀────│  5.        │◀────│  4.           │    │
│   │ Feedback  │     │Dissemination│    │   Analysis    │    │
│   │           │     │            │     │& Production   │    │
│   └──────────┘     └────────────┘     └───────────────┘    │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## Phase Descriptions

### Phase 1 — Planning & Direction
**Purpose:** Define what intelligence the organization needs.

**Activities:**
- Establish and maintain Priority Intelligence Requirements (PIRs)
- Consult with SOC, IR, risk management, and executive stakeholders
- Define intelligence collection priorities aligned to threat landscape
- Review and update PIRs quarterly or post-incident

**Output:** Active PIR register with mapped consumers and intelligence types

---

### Phase 2 — Collection
**Purpose:** Gather raw data from validated sources based on PIRs.

**Activities:**
- Ingest OSINT feeds (AlienVault OTX, Abuse.ch, blocklist.de, URLHaus)
- Pull internal telemetry from SIEM, EDR, and firewall logs
- Access community feeds (FS-ISAC, CERT-IN, government advisories)
- Automate collection via API scripts and MISP connectors

**Output:** Raw threat data streams from multiple source types

---

### Phase 3 — Processing & Normalization
**Purpose:** Convert raw data into clean, structured, enriched intelligence.

**Activities:**
- Normalize formats to STIX 2.1 / JSON
- Deduplicate indicators across feeds using hash comparison
- Apply whitelist filtering (remove known-good infrastructure)
- Enrich with VirusTotal, Shodan, AbuseIPDB, WHOIS
- Assign confidence scores, TTL, TLP labels, and ATT&CK tags

**Output:** Enriched, normalized indicator store ready for analysis

---

### Phase 4 — Analysis & Production
**Purpose:** Transform enriched data into actionable intelligence products.

**Activities:**
- Map TTPs to MITRE ATT&CK tactics and techniques
- Apply Diamond Model for intrusion analysis
- Build threat actor profiles with historical context and attribution
- Correlate campaigns across time periods and data sources
- Produce intelligence products at tactical, operational, and strategic levels

**Output:** IOC Bulletins, Campaign Reports, Actor Profiles, Strategic Briefs

---

### Phase 5 — Dissemination
**Purpose:** Deliver the right intelligence to the right audience at the right time.

**Activities:**
- Route intelligence to consumers by role and urgency
- Apply TLP classification controls on all outputs
- Push IOCs directly to SIEM and endpoint platforms (automated)
- Deliver strategic briefs to executive leadership
- Log all dissemination actions for auditability

**Output:** Actionable intelligence delivered to SOC, IR, IT Ops, and Leadership

---

### Phase 6 — Feedback
**Purpose:** Continuously improve intelligence quality and program effectiveness.

**Activities:**
- Collect structured feedback from all consumer groups
- Track KPIs (IAR, FPR, TTD, Consumption Rate)
- Run quarterly PIR review meetings
- Update collection sources, enrichment logic, and detection rules
- Benchmark against external frameworks (FS-ISAC, MITRE CTID)

**Output:** Updated PIRs, refined sources, improved detection quality

---

## Feedback Loop

The intelligence lifecycle is not linear — it is a continuous loop. Feedback from Phase 6 directly informs Phase 1, ensuring PIRs remain aligned to the evolving threat landscape, organizational changes, and post-incident findings.

**Key feedback triggers:**
- High false positive rate → refine collection filters or whitelist
- Low Indicator Action Rate → improve IOC relevance or source quality
- Consumer dissatisfaction → adjust intelligence format or cadence
- New threat campaign → add new PIR or update existing collection priorities
