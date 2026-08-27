---
name: nda-review
description: >
  Review Non-Disclosure Agreements (NDAs) against industry-standard rules to
  identify missing clauses, problematic language, and improvement opportunities.
  Use whenever the user mentions reviewing, redlining, auditing, or analyzing
  an NDA, confidentiality agreement, or non-disclosure contract. Also use for
  phrases like "NDA 검토", "비밀유지계약 검토", "contract review", "legal review"
  when the contract involves confidentiality, trade secrets, or data sharing.
  Trigger early — if a contract has confidentiality provisions, use this skill.
---

# NDA Review Skill

Review Non-Disclosure Agreements (NDAs) for completeness, risk exposure, and
missing standard protections. This skill codifies 19 rules distilled from
annotated legal review comments across manufacturing, SaaS/API, and medical AI
NDAs.

## When to Use

- User asks to review, redline, audit, or analyze an NDA or confidentiality agreement
- User provides a draft NDA or NDA clauses for review
- User mentions "NDA 검토", "비밀유지계약 검토", or similar
- Any contract contains confidentiality obligations, trade secret provisions, or data-sharing terms

## Workflow

1. **Identify NDA type and context**
   - Determine whether unilateral or mutual NDA is appropriate
   - Map the expected information flow
   - Identify the industry context (manufacturing, SaaS, research, medical AI, etc.)

2. **Check each rule against the contract**
   - Go through the rules in this skill sequentially
   - For each rule, verify whether the contract addresses it
   - Flag issues at the appropriate severity (High / Medium / Low)

3. **Produce a structured review report**
   - Group findings by rule category (Universal / Industry-Specific)
   - Include severity, rule number, finding, and recommended language
   - Prioritize High-severity findings in the executive summary

## Core Rules

<!-- SLOW_UPDATE_START -->

### Universal Rules (Apply to All NDAs)

#### R1 — Contract Purpose Must Be Specific
The purpose clause must name the specific project, initiative, or use case — not generic phrases like "cooperation," "any business discussion," or "collaboration."

- [ ] Purpose identifies the project by name?
- [ ] Scope limited to specific activity (e.g., "prototype fabrication," "PoC/API integration review")?
- [ ] Avoid open-ended phrases like "양 당사자 간 제반 협력"?
- [ ] **Recommended:** "...[project name, part number, specific initiative]의 수행을 위하여"
- **Severity:** Medium

#### R2 — Four Standard Exceptions for Confidential Information
All NDA exception clauses must include **all four** standard exclusions:
1. Publicly known at disclosure or thereafter through no fault of the receiving party
2. Already lawfully possessed prior to disclosure
3. Lawfully obtained from a third party without confidentiality obligation
4. **Independently developed** without use of or reference to the disclosing party's confidential information

- [ ] All 4 exceptions present?
- [ ] "Independent development" (독자개발) explicitly mentioned?
- [ **Severity:** **High** — missing in all 3 training docs

#### R3 — Dual-Tier Confidentiality Period
Distinguish between general confidential information and trade secrets (영업비밀):
- **General info:** Fixed term (commonly 3 years)
- **Trade secrets:** No time limit (or until information ceases to be confidential)

- [ ] Period differentiated by information type?
- [ ] Trade secrets protected indefinitely?
- [ **Severity:** **High** — missing in all 3 training docs
- [ **Recommended:** "본 계약 종료일로부터 3년간 비밀유지 의무가 존속하나, 영업비밀에 해당하는 정보에 대해서는 비밀성을 유지하는 기간 동안 비밀유지 의무가 존속한다."

#### R4 — Employee/Authorized Recipient Access Controls
When allowing disclosure to employees or authorized parties:
- Restrict recipients to those **directly involved** in the project
- Require a **separate confidentiality agreement** from each recipient
- Maintaining liability for any breach by authorized recipients

- [ ] Access limited to project-involved personnel?
- [ ] Recipients required to sign separate confidentiality agreements?
- [ ] Disclosing party retains liability for authorized recipient breaches?
- **Severity:** High

#### R5 — Subcontracting / Re-disclosure Controls with Flow-down Obligations
When receiving party may disclose to subcontractors or downstream parties:
- Prior **written consent** from disclosing party required
- Subcontractor bound by confidentiality obligations **equal to or greater than** the main NDA
- Receiving party bears **full responsibility** for subcontractors' actions

- [ ] Prior written consent required for re-disclosure?
- [ ] Flow-down confidentiality obligations specified?
- [ ] Responsibility succession clause present?
- [ ] Covers second-tier subcontracting (2차 하도급)?
- **Severity:** High — missing in all 3 training docs

#### R6 — Confidentiality Marking + Oral Disclosure Follow-up
For written disclosures: require "Confidential" watermark/stamp.
For oral disclosures: receiving party must confirm in writing within a specified period (e.g., 30 days).

- [ ] Written marking required for document-based disclosures?
- [ ] Oral disclosure follow-up procedure present?
- **Severity:** High

#### R7 — Residuals Clause Must Be Addressed
The NDA must explicitly address the **residuals doctrine** (메모리에 잔존하는 일반 지식):
- **Option A (Startup/tech-friendly):** Allow use of general knowledge retained in memory
- **Option B (Conservative):** Explicit prohibition of residuals-based use

- [ ] NDA addresses residuals/general knowledge?
- [ ] Position clear and aligned with business needs?
- **Severity:** Medium

#### R8 — Damage Liability: Cap, Estimation, and Injunctive Relief
- Specify whether there is a **liability cap** (common: amount paid in 12 months, or fixed USD)
- Reference applicable **legal provisions for damage estimation** (e.g., Korea Unfair Competition Prevention Act Article 14-2)
- Preserve right to seek **injunctive relief** (가처분: production prohibition, return of goods)

- [ ] Liability cap defined or intentionally omitted?
- [ ] Legal damage estimation provisions referenced?
- [ ] Injunctive relief explicitly preserved?
- [ ] Cross-border NDAs: consider mutual caps?
- **Severity:** High

#### R9 — Return or Destruction Must Include Written Certification
When confidential info must be returned or destroyed:
- Require a **written certificate** signed by an authorized officer
- Certificate details: date of destruction, method, media-by-media itemization
- Specific timeline for completion (e.g., 5 business days)

- [ ] Destruction certificate required?
- [ ] Certificate signed by officer (not staff)?
- [ ] Certificate contents specified (date, method, media items)?
- [ ] Completion timeline specified?
- **Severity:** Medium

#### R10 — Breach Notification Timeline Quantified
- A **quantified deadline** (e.g., "within 72 hours of discovery")
- Form: written notice + initial report
- Reference to applicable statutory notification requirements

- [ ] Breach notification timeline quantified (not just "promptly")?
- [ ] Form of notification specified?
- [ ] Statutory notification obligations referenced?
- **Severity:** Medium

#### R11 — Governing Law and Jurisdiction Evaluation
- **Foreign governing law** (e.g., California law) significantly increases dispute resolution costs
- Negotiate for domestic law and court, **or** international arbitration (e.g., SIAC)

- [ ] Governing law creates disproportionate cost for either party?
- [ ] More cost-effective alternative available (domestic law + court, or arbitration)?
- **Severity:** High

#### R12 — Mutual vs. Unilateral NDA Selection
Before signing a mutual NDA:
- Evaluate the **asymmetry of information disclosure**
- If one party shares significantly more, a **unilateral NDA** may be more appropriate
- Map expected information flow before choosing the NDA type

- [ ] Information flow mapped before choosing mutual vs. unilateral?
- [ ] If asymmetry expected, unilateral NDA considered?
- **Severity:** Medium

#### R13 — No-Assignment with Change of Control
In the no-assignment clause:
- Add provisions for **Change of Control** (M&A, merger, acquisition)
- Specify whether NDA terminates automatically upon change of control or requires consent

- [ ] No-assignment clause addresses M&A / change of control?
- [ ] Automatic termination or consent mechanism present?
- **Severity:** Medium

#### R14 — Criminal Prosecution Rights Preserved
Explicitly preserve right to pursue **criminal prosecution** under applicable laws
(e.g., Korea's Unfair Competition Prevention Act Article 18, up to 10 years imprisonment).

- [ ] Right to criminal prosecution preserved?
- [ ] Relevant criminal law provisions referenced?
- **Severity:** Low

### Domain-Specific Rules

#### R15 — IP Ownership in R&D NDAs
In research collaboration NDAs, IP ownership of project outputs must be explicit:
- **Avoid vague "joint ownership" (공동 소유)** without commercialization/licensing terms
- **Recommended split:** Data provider retains data rights; technology provider owns model/algorithm; data provider receives free, non-exclusive license for internal use

- [ ] IP ownership of project outputs explicitly allocated?
- [ ] Joint ownership accompanied by commercialization/licensing terms?
- [ ] Clear split between data rights and technology/IP rights?
- **Severity:** High

#### R16 — Data Protection Agreement (DPA) for Sensitive Data
When confidential information includes sensitive regulated data (medical records, personal information):
- Standalone NDA is **insufficient** — a separate **Data Processing Agreement (DPA)** is required
- Specify anonymization/pseudonymization standards (K-anonymity, differential privacy)
- Address cross-border data transfer requirements
- Specify data breach notification obligations per applicable law

- [ ] Separate DPA required for sensitive data?
- [ ] Anonymization standards specified?
- [ ] Cross-border transfer requirements addressed?
- [ ] Insurance (e.g., 개인정보보호배상책임보험) required?
- **Severity:** High

#### R17 — Cross-Border Data Transfer Consent and Localization
For NDAs involving data processed in foreign cloud environments:
- Reference applicable cross-border transfer provisions (e.g., Korea PIPA Article 28-8)
- Require prior consent or notification
- Specify domestic-only data processing as default unless explicitly agreed

- [ ] Cross-border transfer requirements referenced?
- [ ] Prior consent/notification required?
- [ ] Domestic data processing default position?
- **Severity:** High

#### R18 — Security Measures Specificity for High-Risk Data
For sensitive data (medical, financial, personal), security requirements must be **specific**, not merely "reasonable measures":
- Reference specific standards (ISMS-P, ISO 27701)
- Network segregation (망분리)
- Access control logging (minimum 3 years retention)
- Encryption at rest and in transit

- [ ] Security measures specified with concrete standards?
- [ ] For medical data: ISMS-P, ISO 27701, network separation, encryption?
- [ ] Access log retention period specified (>= 3 years)?
- **Severity:** High

#### R19 — Insurance Requirements for Data Handlers
For NDAs involving data processing (especially personal/medical data):
- Require data recipient to maintain appropriate insurance
- Type specified (e.g., 개인정보보호배상책임보험)
- Market standard for technology companies handling sensitive data

- [ ] Insurance required for data recipient?
- [ ] Type of insurance specified?
- **Severity:** Low

- MARKER-SRV-B

<!-- SLOW_UPDATE_END -->

## Review Report Template

Produce a structured review following this format:

```markdown
# NDA Review Report

## Executive Summary
[Brief overview of key findings, prioritized by severity]

## NDA Context
- Type: [Unilateral / Mutual]
- Industry: [Manufacturing / SaaS / Medical AI / etc.]
- Parties: [Party A] / [Party B]

## Findings

### High Severity
| # | Rule | Finding | Recommendation |
|---|------|---------|----------------|
| R2 | ... | ... | ... |

### Medium Severity
| # | Rule | Finding | Recommendation |

### Low Severity
| # | Rule | Finding | Recommendation |

## Missing Critical Clauses
[List any entirely missing clauses]

## Recommended Language Samples
[Provide specific language suggestions for key issues]
```

## Severity Definitions

| Severity | Meaning |
|----------|---------|
| **High** | Major risk — could lead to disputes, loss of IP, or unenforceability |
| **Medium** | Moderate concern — affects clarity, negotiation position, or enforceability |
| **Low** | Minor or best-practice — improves documentation but low practical impact |

## 주의사항

- 데이터 국외이전 조항 점검

## Reference

- Full rule details with sources: `references/extracted-rules.md`
- Holdout eval manifest: `evals/split-manifest.json`
