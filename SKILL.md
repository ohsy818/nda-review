---
name: nda-review
description: 비밀유지계약서(NDA) 검토 스킬. 고정된 검토 순서(정의→기간→손해배상→준거법/관할), 리스크 즉시 태깅과 제안 병기, RAG 검색(search_documents 전용), 최종 JSON 산출 형식을 포함한 표준 절차를 따른다. 개인(수령인) 관점에서 비대칭 리스크를 강화 점검한다.
---

---
name: nda-review
description: >
  Review Non-Disclosure Agreements (NDAs) with a fixed, auditable workflow and
  JSON-only output. Enforce: (1) review order (Definition → Duration → Damages →
  Governing Law/Jurisdiction), (2) immediate risk tagging with 1–2 sentence
  proposed changes, (3) RAG via search_documents only (no direct read_file of
  reference/source docs), (4) final JSON under the exact assignment-provided top
  level key. Strengthen checks from an individual recipient’s perspective.
---

# NDA Review Skill — Updated Standard Procedure

This skill guides end-to-end NDA risk analysis optimized for process reliability
and machine consumption.

Key mandates:
- Fixed review order: Definition → Confidentiality Duration → Damages/Liability → Governing Law & Jurisdiction.
- Immediate tagging: On detecting a risk, add a work-item tag and record the same tag adjacent to the finding with a concrete proposed change (1–2 sentences).
- RAG discipline: Use search_documents only for retrieving document snippets. Do not use read_file to open the NDA or references directly.
- Output discipline: Return only the final JSON using the exact top-level key specified by the assignment/task. Validate JSON.
- Personal (recipient/individual) perspective: Prefer protections that reduce asymmetry and personal exposure.

## When to Use
- Any request to review/redline/audit/analyze an NDA or confidentiality clause.
- Phrases: "NDA 검토", "비밀유지계약서 리뷰/리스크 분석", "confidentiality agreement review".
- Contracts containing confidentiality, trade secrets, or data sharing.

## Tooling Guardrails
- Retrieval: search_documents only. Do NOT read_file source/reference docs.
- Snippet strategy: issue targeted queries per section; avoid duplicates. Cache queries and reuse document IDs/chunk IDs.
- Work-item tagging: If a platform tag function exists, tag immediately. If not, ensure the [TAG] notation is captured in the JSON tags[] field for each finding.
- Task utilities (e.g., todo lists): Maintain a single todo list; update it instead of re-creating to avoid duplicates.

## Standard Procedure (Updated)
1) Preparation
- Confirm user perspective: individual recipient (개인 기준). Note goals and concerns.
- Confirm document name and parties via search_documents (first query includes doc title + parties/purpose).
- Build a minimal query cache {normalized_query -> {doc_id, chunk_ids}}; de-duplicate subsequent searches.

2) Definition Clause — MUST RUN FIRST
Check:
- Scope breadth (overbroad/omnibus vs. purpose-limited)
- Marking requirement for written disclosures
- Oral disclosures: written confirmation deadline (e.g., 30 days)
- Reverse engineering/residual knowledge restrictions addressed
- Over-inclusion of non-confidential materials excluded
Action on risk: immediately tag and propose a fix.
- Example tag: [TAG] RISK-HIGH:정의/과도한범위, 제안: "‘공개 시점에 합리적으로 기밀로 인식 가능한 정보’로 한정".

3) Confidentiality Duration
Check:
- Indefinite obligations vs. dual-tier (general info vs. trade secrets)
- Separation of contract term vs. survival period
- Return/destruction deadline clarity
- Example proposals: "계약 종료 후 3년 또는 비밀성 상실 시까지(영업비밀은 비밀성 존속 기간)"; "종료 후 10일 내 파기 또는 반환".
- Tagging example: [TAG] RISK-MED:기간/무기한, 제안: "비밀유지 의무를 2~3년으로 한정, 영업비밀은 비밀성 존속 기간".

4) Damages/Liability
Check:
- Liquidated damages excessive? Unlimited liability?
- No indemnity carve-outs, no cap, third-party indemnity demands
- Exclusion of indirect/special/consequential damages missing
- Injunctive relief terms one-sided
- Example proposal: "직접손해로 한정, 총지급액 또는 1,000만원 중 큰 금액 상한"; "간접/특별/결과적 손해 배제".
- Tagging example: [TAG] RISK-HIGH:손해배상/무제한, 제안: "책임을 직접손해로 한정하고 상한 설정".

5) Governing Law & Jurisdiction
Check:
- Foreign/remote governing law or exclusive venue disadvantaging the individual
- Prefer: 대한민국 법, 서울중앙지방법원(비전속) or balanced arbitration
- Tagging example: [TAG] RISK-MED:관할/원거리, 제안: "대한민국 법, 서울중앙지방법원 비전속 관할".

6) Additional Mandatory Checks (Individual-perspective emphasis)
- Standard exceptions: public info, prior possession, third-party lawful source, independent development (독자개발)
- Permitted disclosure workflow (advisors/employees/subcontractors) with flow-down and liability
- Non-compete/non-solicit stealth clauses
- Unilateral assignment; audit rights; overbroad IP no-license statements
- Security measures if personal/sensitive data present; DPA requirement
- Cross-border data transfer references and consent/localization
- Criminal prosecution rights preserved where relevant
- Immediate tag + 1–2 sentence proposal on each issue found.

7) Immediate Tagging Rules
- On finding a risk: add a work-item tag and mirror it next to the finding.
- Tag format: [TAG] RISK-HIGH|MED|LOW:조항키워드:이슈요약, 제안: "구체적 수정 문구(1~2문장)".
- Examples:
  - [TAG] RISK-HIGH:정의/구두정보확인누락, 제안: "구두공개 후 30일 내 서면확인 의무 추가".
  - [TAG] RISK-LOW:반환/파기확인서부재, 제안: "파기확인서 발급 의무 및 5영업일 기한 명시".

8) Output Format — JSON Only
- Use the exact top-level key provided by the assignment/task. Do not invent keys.
- Structure under that key:
  - clauses_reviewed: [
      {
        clause_name: string,
        source_snippet: string,   // from search_documents
        issues: [string],         // concise bullet risks
        risk_level: "상"|"중"|"하",
        proposed_change: string,  // 1–2 sentences
        tags: [string]            // include [TAG] ... entries
      }
    ]
  - risk_summary: [ { clause_name: string, risk_level: "상"|"중"|"하" } ]
- Return only this JSON. No preamble or explanations.

9) Quality Checklist (must pass before returning)
- (a) Order observed: 정의 → 기간 → 손해배상 → 준거법/관할
- (b) Every risk has both a tag and a concrete proposal
- (c) Note asymmetries unfavorable to the individual
- (d) Only search_documents used for RAG (no direct read_file of source/refs)
- (e) No duplicate queries or duplicate todo lists; reuse cache/doc IDs
- (f) Output only final JSON; validate JSON syntax

## Risk Level Mapping
- 상 = High (material legal/exposure risk; severe asymmetry; unenforceability concerns)
- 중 = Medium (negotiation leverage, clarity, or cost concerns)
- 하 = Low (best-practice improvements; documentation hygiene)

## Query Caching Pattern (pseudocode)
- Normalize query (lowercase/trim/remove dbl spaces)
- If cache[query] exists → reuse doc/chunk IDs; else run search_documents and store
- Prefer section-specific terms (e.g., "정의", "기간", "손해배상", "준거법", "관할", "예외", "반환", "파기")

## Minimal JSON Example (illustrative)
Note: Replace RESULT_KEY with the exact key required by the assignment/task.

{
  "RESULT_KEY": {
    "clauses_reviewed": [
      {
        "clause_name": "정의(비밀정보 범위)",
        "source_snippet": "...표시 요건, 구두공개 확인 기한 누락...",
        "issues": ["과도하게 포괄적 범위", "구두정보 서면확인 기한 없음"],
        "risk_level": "상",
        "proposed_change": "‘합리적으로 기밀로 인식 가능한 정보’로 한정하고, 구두공개 후 30일 내 서면확인 의무를 추가합니다.",
        "tags": ["[TAG] RISK-HIGH:정의/과도한범위, 제안: ‘합리적으로 기밀로 인식 가능한 정보’로 한정", "[TAG] RISK-HIGH:정의/구두정보확인누락, 제안: 30일 내 서면확인"]
      }
    ],
    "risk_summary": [
      { "clause_name": "정의(비밀정보 범위)", "risk_level": "상" }
    ]
  }
}

---

# Reference Rulebook (Keep for deeper checks)

Use the following rules to enrich steps 2–6. Apply as relevant and cite in issues.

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

- MARKER-AAA
- MARKER-CCC

<!-- SLOW_UPDATE_END -->
