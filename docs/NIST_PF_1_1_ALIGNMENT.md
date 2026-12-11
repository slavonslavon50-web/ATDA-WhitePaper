# ATDA alignment with NIST Privacy Framework 1.1

**Document status:** project-authored standards mapping / 11 December 2026  
**ATDA status:** public research reference; not field-deployable; not NIST-certified.  
**NIST baseline:** NIST Privacy Framework 1.1, NIST CSWP 40, published 8 December 2026.

## 1. Purpose and claim boundary

This document maps the existing ATDA privacy architecture to the final NIST Privacy Framework 1.1 (PF 1.1). It does not assert certification, endorsement, legal compliance, GDPR anonymisation, or completion of any NIST assessment.

PF 1.1 is a voluntary privacy-risk-management framework. ATDA therefore uses the wording **"designed to align with"** rather than **"NIST compliant"** or **"NIST certified."**

As of 11 December 2026, NIST's PF 1.1 news release and PF 1.1 Roadmap describe a dedicated PF 1.1-to-CSF 2.0 mapping as forthcoming material for FY27. Any ATDA cross-framework relationships documented before that official mapping is published are project-authored and provisional.

## 2. Why PF 1.1 matters to ATDA

ATDA's central privacy claim is architectural rather than contractual: Path B should be structurally unable to receive payment identifiers before local buffering. PF 1.1 strengthens the engineering discipline around that claim by requiring explicit inventory, mapping, purpose definition, risk assessment, governance, disassociated processing, protection and monitoring.

The highest-security / lowest-complexity improvement is therefore not a new cryptographic primitive. It is an auditable data-processing map plus a release-by-release privacy requirements traceability record proving what data can cross each trust boundary.

## 3. PF 1.1 category mapping

| PF 1.1 category | ATDA implementation or design intent | Current state | Evidence still required |
|---|---|---|---|
| **ID.IM-P — Inventory and Mapping** | Dual Path A/B data-flow model; explicit forbidden PII ingress; fixed Path B export schema | Documented design | Hardware bus/DMA/debug-path evidence; deployed data inventory |
| **ID.BE-P — Business Environment** | Separate urgent-safety and statistical-analytics purposes; no person-level enforcement | Documented design | Deployment-specific mission owner, legal basis and stakeholder record |
| **ID.RA-P — Risk Assessment** | Gate-timing leakage, sparse geography, external joins, insider, sabotage and supply-chain risks are documented | Partial | Quantified privacy-risk assessment, field evidence and DPIA |
| **GV.PO-P — Governance Policies, Processes, and Procedures** | Public specification, machine-readable manifest, purpose limits, k=50 policy and negative assurance claims | Partial | Operational policy owners, approval workflow and contractual tailoring |
| **GV.RM-P — Risk Management Strategy** | Production no-go until hardware isolation, sensor validation, DPIA and security evidence exist | Documented | Organization-level risk appetite and acceptance authority |
| **GV.OV-P — Oversight** | Independent review requested; acceptance gates defined | Planned | Independent audit, DPO/privacy review, executive acceptance record |
| **GV.RR-P — Roles, Responsibilities, and Authorities** | Separation of Path A, Path B, platform security and privacy functions is proposed | Partial | Named deployment roles, segregation-of-duties matrix and escalation authority |
| **GV.DE-P — Data Processing Ecosystem Risk Management** | Supplier risk, SBOM/CBOM, firmware provenance and third-party risk are in scope | Partial | Vendor contracts, component attestations and supply-chain evidence |
| **GV.AT-P — Awareness and Training** | Operators must distinguish maintenance interferents from security alerts and respect Path B purpose limits | Proposed | Role-based training package and training records |
| **GV.MT-P — Monitoring and Review** | Release gates, privacy assumptions and standards references are reviewable | New requirement strengthened by this update | Formal periodic review cadence and standards-change trigger |
| **CT.PO-P — Data Processing Policies, Processes, and Procedures** | Purpose limitation, fixed schemas, bounded retention and no ad-hoc Path B queries | Documented design | Deployment-specific authorization and retention procedure |
| **CT.DM-P — Data Processing Management** | Data minimisation, coarse zones, fixed categories, one aggregate per disjoint epoch | Implemented in synthetic reference / design elsewhere | Hardware and operational verification |
| **CT.DP-P — Disassociated Processing** | Hardware PII stripping before buffering; random ephemeral interaction tokens; no person-level identity semantics | Core architectural requirement | Independent proof that PII cannot enter Path B memory, logs, DMA or debug channels |
| **CM.PO-P — Communication Policies, Processes, and Procedures** | Public documentation and explicit negative assurances | Partial | Deployment notices, complaint/contact process and incident communications |
| **CM.AW-P — Data Processing Awareness** | Public explanation of Path B purpose and limitations | Partial | Site/operator/end-user communication appropriate to jurisdiction |
| **PR.PO-P — Data Protection Policies, Processes, and Procedures** | Security baseline, secure update, key separation and logging rules | Partial | Operational procedures and accredited implementation evidence |
| **PR.AA-P — Identity Management, Authentication, and Access Control** | Separate device/operator identities, least privilege, TPM-rooted trust and independent Path A/B credentials | Design only | Integrated IAM, attestation and revocation tests |
| **PR.DS-P — Data Security** | Restricted schemas, protected local memory, authenticated egress and separate key domains | Partial | Validated cryptographic modules and storage/transport test evidence |
| **PR.PS-P — Platform Security** | Secure boot, signed firmware, anti-rollback and measured configuration are required | Design only | Hardware platform integration and bench validation |
| **PR.IR-P — Technology Infrastructure Resilience** | Fail-closed clock/buffer behavior, bounded retention and recovery requirements | Partial | Power-loss, network-loss, recovery and availability validation |

## 4. ATDA privacy requirements added by this alignment

The following requirements are normative for future production-oriented ATDA specifications. They do not retroactively change the historical 2025 white paper or the 27 October 2026 v1.2.0 reference package.

### PF-REQ-01 — Data-processing inventory
Every deployable build SHALL maintain a version-controlled inventory of data elements, data actions, purposes, owners/operators, storage locations, external recipients and retention periods for Path A and Path B.

### PF-REQ-02 — Verifiable data map
Every release candidate SHALL contain a data-flow map that identifies trust boundaries and explicitly marks forbidden flows from payment/access identity domains into Path B. The map SHALL include maintenance, logging, crash-dump, DMA, debug and firmware-update paths.

### PF-REQ-03 — Privacy-risk register
Each release SHALL review at minimum: hard-gate timing leakage, sparse-geography inference, external join risk, insider access, covert channels, repeated-interaction abuse, debug/log leakage, supplier compromise and configuration drift.

### PF-REQ-04 — Privacy requirements traceability
Each privacy requirement SHALL map to a technical or procedural control, an evidence artifact, an owner and a test or review method. "Designed to" language without an evidence target is insufficient for production acceptance.

### PF-REQ-05 — Signed and versioned privacy policy
Parameters that materially change privacy behavior — including k threshold, window schedule, category schema, geography granularity, retention and export fields — SHALL be versioned and protected against unauthorized runtime modification. A policy change SHALL trigger privacy-impact review.

### PF-REQ-06 — Control-plane token protection
Where identity/access tokens or assertions are used for operator, gateway, API, cloud or workload access, the implementation SHALL apply lifecycle, verification, key-protection, rotation, audience/scope restriction and revocation controls consistent with NIST IR 8587.

**Scope warning:** NIST IR 8587 concerns identity/access tokens and assertions. ATDA's random Path B interaction token is a local deduplication primitive, not an identity token, and SHALL NOT be described as covered by IR 8587 merely because both use the word "token."

### PF-REQ-07 — Standards-change review
When NIST publishes the dedicated PF 1.1-to-CSF 2.0 mapping or later PF 1.1 implementation examples, ATDA SHALL perform a documented delta review and update project-authored mappings where necessary. No silent substitution of a project-authored mapping for an official NIST crosswalk is allowed.

### PF-REQ-08 — No certification inflation
Public documentation SHALL distinguish alignment intent, implemented control, tested control, independently validated control, and certified/accredited control.

ATDA SHALL NOT claim NIST certification, GDPR anonymisation, FIPS 140-3 validation, ISO/IEC 27001 certification or IEC 62443 certification without specific evidence for the deployed implementation.

## 5. Relationship to existing ATDA controls

- **NIST SP 800-53 Rev. 5.1.1:** PT-2 Authority to Process PII; PT-3 PII Processing Purposes; RA-3 Risk Assessment; IA-3 Device Identification and Authentication; SC-7 Boundary Protection; SC-12/SC-13 key establishment and cryptographic protection; SI-7 software/firmware integrity; SI-12 information management and retention; AU-9 audit protection; SR-11 component authenticity.
- **ISO/IEC 27001:2022 Annex A:** 5.31 legal/statutory/regulatory/contractual requirements; 5.34 privacy and protection of PII; 8.9 configuration management; 8.10 information deletion; 8.11 data masking; 8.15 logging; 8.24 use of cryptography.
- **IEC 62443-3-3:** SR 1.1 identification/authentication, SR 3.4 software and information integrity, SR 4.3 use of cryptography. Security-level allocation remains a deployment/integrator decision.
- **GDPR:** Articles 5, 25 and 35 remain relevant to EU deployments. PF 1.1 alignment is not a substitute for legal analysis or a DPIA.

## 6. ATDA Current Profile versus Target Profile

### Current Profile — research reference
- Path B synthetic aggregation kernel exists and is unit tested.
- Hardware PII isolation is specified but unverified.
- Path A detection/classification is not implemented in the public reference.
- Privacy risks and limitations are documented.
- No production authorization, NIST certification, FIPS validation, GDPR anonymisation finding, ISO/IEC 27001 certification or IEC 62443 certification exists.

### Target Profile — production candidate
A production candidate should have, at minimum:
1. independently verified hardware identity isolation before Path B buffering;
2. a complete PF 1.1 data inventory and data map;
3. privacy requirements traceability to evidence;
4. site-specific DPIA/legal analysis;
5. independently tested secure boot, attestation, update and access-control stack;
6. validated cryptographic modules where required by procurement policy;
7. laboratory-validated chemical detection and interferent behavior;
8. operational monitoring for privacy and security drift;
9. an auditable release/approval record.

No PF Implementation Tier is assigned at this research stage because the organization, deployment environment and operating governance required to justify a Tier are not yet established.

## 7. Primary references

- NIST, **NIST Privacy Framework 1.1**, CSWP 40, 8 December 2026: https://csrc.nist.gov/pubs/cswp/40/nist-privacy-framework-11/final
- NIST, **Privacy Framework 1.1 Core**, 8 December 2026: https://www.nist.gov/privacy-framework/privacy-framework
- NIST, **PF 1.1 Roadmap**, December 2026: https://www.nist.gov/privacy-framework/privacy-framework-11-development
- NIST, **Privacy Framework 1.1 news release**, 8 December 2026: https://www.nist.gov/news-events/news/2026/12/nist-finalizes-update-privacy-framework-releases-version-11
- NIST, **SP 800-53 Rev. 5 / Release 5.1.1**: https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final
- NIST/CISA, **NIST IR 8587**, final September 2026: https://csrc.nist.gov/pubs/ir/8587/final
- ISO/IEC 27001:2022.
- IEC 62443-3-3.

## 8. Engineering conclusion

PF 1.1 does not validate ATDA. It gives ATDA a stronger way to demonstrate whether privacy promises are connected to evidence.

For ATDA, the decisive production question remains unchanged: **can an independent evaluator prove that identity-bearing payment/access data cannot enter Path B before aggregation, including through maintenance, logs, debug, DMA and failure paths?** Until that is demonstrated on hardware, the strongest privacy claim remains architectural intent plus tested synthetic reference behavior — not deployed anonymisation.
