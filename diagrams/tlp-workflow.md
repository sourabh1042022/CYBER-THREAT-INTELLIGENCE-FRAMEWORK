# TLP Classification and Dissemination Workflow

A reference guide for applying Traffic Light Protocol (TLP) v2.0 to cyber threat intelligence sharing decisions.

---

## TLP Decision Flowchart

```
Is the intelligence being shared?
              │
              ▼
    Does it contain active incident details,
    law enforcement data, or named individuals?
         │              │
        YES             NO
         │              │
         ▼              ▼
     TLP:RED     Does it contain operational
     (Named       threat data for sector use?
    individuals        │         │
       only)          YES         NO
                       │          │
                       ▼          ▼
                   TLP:AMBER   Is it suitable for
                 (Org + clients) trusted community
                                sharing?
                                  │         │
                                 YES         NO
                                  │          │
                                  ▼          ▼
                              TLP:GREEN  TLP:CLEAR
                             (Community) (Unrestricted)
```

---

## TLP Reference Card

| Label | Color | Permitted Sharing | Forbidden |
|---|---|---|---|
| **TLP:RED** | Red | Named individuals in the conversation only | Any forwarding, storage, or redistribution |
| **TLP:AMBER** | Amber | Recipient organization and their direct clients | Sharing beyond client boundary |
| **TLP:AMBER+STRICT** | Amber | Recipient organization internal only | Any client forwarding |
| **TLP:GREEN** | Green | Trusted community (ISACs, sector peers) | Public platforms, open internet |
| **TLP:CLEAR** | White | Anyone, including public | Subject to brand/reputational review only |

---

## Internal Dissemination Flow

```
CTI Analyst produces intelligence
              │
              ▼
     Assign TLP label
     based on content sensitivity
              │
     ┌────────┼────────┐
     ▼        ▼        ▼
  TLP:RED  TLP:AMBER TLP:GREEN
     │        │        │
     ▼        ▼        ▼
  Direct    TIP/MISP  Internal
  encrypted with RBAC  wiki or
  channel   access    community
  only      groups    channel
     │        │        │
     └────────┴────────┘
              │
              ▼
    Log dissemination event
    (recipient, timestamp, TLP level)
              │
              ▼
    Collect feedback from consumers
```

---

## External Sharing Trust Tiers

```
Trust Tier 1 — Government CERTs / Law Enforcement
  Max TLP: RED (case-by-case basis)
  Examples: CERT-IN, NCIIPC, INTERPOL
  Requires: MOU + secure channel + CISO approval

Trust Tier 2 — Sector ISACs / Regulatory Bodies
  Max TLP: AMBER
  Examples: FS-ISAC, RBI, SEBI
  Requires: Membership + NDA + TLP enforcement capability

Trust Tier 3 — Contracted Threat Intel Vendors
  Max TLP: AMBER+STRICT
  Examples: Group-IB, Recorded Future, Mandiant
  Requires: Contract + API key restrictions

Trust Tier 4 — Peer Financial Institutions (with MOU)
  Max TLP: GREEN
  Examples: Partner banks, insurance providers
  Requires: MOU + verified identity + secure channel

Trust Tier 5 — Public OSINT Feeds
  Max TLP: CLEAR only
  Examples: Abuse.ch, AlienVault OTX, blocklist.de
  No additional controls required
```

---

## Pre-Sharing Checklist

Before sharing any intelligence externally:

- [ ] TLP label assigned and embedded in document header and filename
- [ ] PII redacted or removed
- [ ] Technical accuracy validated and confidence score assigned
- [ ] Source attribution labeled (if available)
- [ ] Recipient trust tier confirmed
- [ ] Authorized by CTI Program Lead or Tier-2 Analyst
- [ ] NDA or MOU on file for external recipients
- [ ] Secure communication channel established
- [ ] Dissemination logged with timestamp and recipient

---

## Violation Quick Reference

| Violation | Severity | Immediate Action |
|---|---|---|
| TLP:RED shared with unauthorized party | Critical | Block comms, revoke access, notify CISO within 1 hour |
| TLP:AMBER shared outside organization | High | Contain dissemination, notify CTI Lead and Legal |
| TLP label removed before sharing | High | Quarantine content, investigate user activity |
| Sharing via unapproved channel | Medium | Retroactive logging, mandatory retraining |
| Failure to log dissemination | Low | Retraining, process audit |

---

## References

- [FIRST TLP v2.0 Official Specification](https://www.first.org/tlp/)
- [MISP TLP Tagging Guide](https://www.misp-project.org/taxonomies/)
- [NIST SP 800-150](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-150.pdf)
