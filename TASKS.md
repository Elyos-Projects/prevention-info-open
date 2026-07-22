# Prevention-Info-Open — TASKS.md

> Status: Draft · Version: 0.1.0 · Last updated: 2026-06-28 · Owner: TBD (maintainer) · Lane: donated

Backlog for **Prevention-Info-Open** (slug: `prevention-info-open`): plain-language, primary-source-
cited public education on the three highest-impact **modifiable** cancer-risk areas — **tobacco, HPV,
and UV/sun** — built **only** from license-verified authoritative sources, with **provenance on every
assertion**, an explicit **"not medical advice"** stance, and **credentialed expert + patient-advocate
sign-off** before publication. See `PLAN.md` for full context.

This sits inside the Hee-Lee Oss **cancer track** and is bound by its **guardrails**: **open-access /
aggregate / de-identified data only** (no controlled-access / patient-level / genomic data); **per-
source license verification before reuse**; **no medical advice** (education-only + "not medical
advice" + expert/advocate review); **provenance on every assertion**. **All public-facing content is
treated as `high` risk-tier** even though the portfolio lists the project `medium`. No distribution
partner, pilot audience, or credentialed reviewer is yet secured, so all delivery-dependent tasks carry
`requestor: TO BE SECURED` and `verifiedNeed: false`.

## How these tasks map to Hee-Lee Oss

Each task below becomes a Hee-Lee Oss **Task JSON** validated against `packages/schema/src/schemas.ts`.
Field mapping:

- **id** — stable slug `prevention-info-open-<area>-NNN` (e.g. `prevention-info-open-compliance-001`).
- **title** — the task title in the milestone table.
- **project** — `prevention-info-open`.
- **type** — one of `code | research | writing | data | design-spec | maintenance`.
- **lane** — `donated` (default; no funded tasks planned. Any `funded` task must add `fundedBudgetUsd`
  with a hard cap).
- **priority** — `high | medium | low`.
- **domain** — array, e.g. `["health","cancer-prevention","public-health","content"]`.
- **riskTier** — `low | medium | high`. **Any public-facing health content = `high`** (mandatory
  expert + advocate sign-off). Source-vetting/claim-extraction that informs health content = `high`.
  Pure platform/schema/CI/infra = `low`–`medium`.
- **urgent** — boolean (no urgent tasks at cold-start; education content is not time-critical).
- **deliverable** — `pr | dataset | document | translation`.
- **tokenEstimate** — `small | medium | large` (maps to the Size column).
- **status** — `open | in-progress | review | delivered | done` (all start `open`).
- **context / objective / acceptanceCriteria[] / resources[] / output** — per task.
- **requestor** — partner/steward/expert; `TO BE SECURED` where unknown (currently everywhere).
- **verifiedNeed** — `true` only once a specific partner/need is confirmed; otherwise `false`
  (currently `false` everywhere — no partner secured).
- **outputLicense** — code/tooling: **MIT**; content/data/translations: **CC-BY-4.0**.

Size legend: small ≈ tokenEstimate `small`, med ≈ `medium`, large ≈ `large`.
Reviewer "Expert" = credentialed preventive-medicine/oncology physician **+** the vertical specialist
(e.g., dermatologist for UV) — HIGH-tier sign-off, **TO BE SECURED**. "Advocate" = patient-advocate
reviewer, **TO BE SECURED**.

---

## Milestone M0 — Compliance foundation & cold-start

| ID | Title | Type | Size | Risk | Deliverable | Depends on | Reviewer |
|---|---|---|---|---|---|---|---|
| prevention-info-open-topic-000 | Pilot vertical + distribution-partner-profile selection (scored; gates M2+) | research | small | medium | document | — | Maintainer |
| prevention-info-open-compliance-001 | Source-license, provenance & "not medical advice" editorial policy spec | design-spec | medium | high | document | — | Expert + Advocate + Maintainer |
| prevention-info-open-schema-002 | Source / Claim / Article / Review content model + JSON Schema | code | medium | medium | pr | 001 | Maintainer |
| prevention-info-open-repo-003 | Repo + pnpm/TS/ESM + CI (build/test/lint) + static-site scaffolding | code | small | low | pr | — | Maintainer |
| prevention-info-open-ci-004 | CI quality gates: license-compatibility, citation-coverage, link-check, staleness, readability, a11y | code | large | high | pr | 002, 003 | Maintainer + License reviewer |
| prevention-info-open-reviewgate-005 | Expert + patient-advocate review workflow + signoff ledger spec | design-spec | small | high | document | 001 | Expert + Advocate + Maintainer |

**Acceptance criteria — key tasks**

- **prevention-info-open-topic-000** (pilot + partner selection)
  - Scores candidate verticals (UV/sun, tobacco, HPV) against: strength/availability of **public-domain**
    source base, controversy/misinformation load, and reviewer availability. Records UV as the
    recommended pilot (or a shortlist + a **fixed decision date of 2026-08-31**) with rationale.
  - Scores candidate distribution-partner profiles (FQHC / library system / advocacy org / public-health
    dept) on speed to a real audience, willing steward, and ability to run an aggregate/anonymous
    outcome measure.
  - Records the dated partner-acquisition plan (expert by 2026-10-31; partner by 2027-01-31) and the
    build-vs-mothball/pivot decision rule. The chosen vertical becomes a dependency for M1–M2.

- **prevention-info-open-compliance-001** (editorial / license / provenance policy spec)
  - Encodes the **cancer-track guardrails verbatim**: open-access/aggregate/de-identified only; no
    controlled-access/patient-level/genomic data; per-source license verification before reuse; no
    medical advice; provenance on every assertion.
  - Defines the **per-source `reuse` flag** (`text | facts-only | cite-only`) and the rule that
    **public-domain federal sources are the basis for reusable prose**, while **WHO/IARC (CC BY-NC-SA
    3.0 IGO) and society/ARR sources are facts-only/cite-only — their text is never reproduced** in the
    CC-BY output.
  - Specifies the **provenance record** per assertion (`sourceId, citation, retrievalDate, license,
    lastVerified, validUntil, consensusNote, causationScope`) and the **"not medical advice" + "see a
    clinician/local authority"** templated framing.
  - Defines the **reading-level target** (FK grade ≤ 8), the **government-endorsement disclaimer**, the
    **embedded-third-party-media exclusion** rule, and the **causation-scope** constraint (no over-
    claiming beyond the source).
  - Mandates the **expert + patient-advocate sign-off gate** (and the HPV vaccine-confidence framing
    check). Reviewed + signed off by a credentialed expert and a patient advocate (recorded).

- **prevention-info-open-ci-004** (CI quality gates)
  - **License-compatibility linter:** build **fails** if any claim derived from an NC/SA/ARR source is
    marked as reused text (vs. extracted-fact-with-citation); reports per-source reuse compliance.
  - **Citation-coverage:** build **fails** on any assertion lacking ≥ 1 attached, resolvable `Source`
    (target 100% coverage).
  - **Staleness/currency:** build **flags/withholds** any claim past `validUntil`; reports in-window %.
  - **Link-check:** flags dead/redirected authority links; retrieval dates + archived snapshots
    recorded.
  - **Readability:** scores each article (Flesch–Kincaid); fails if grade > 8.
  - **Accessibility:** automated WCAG 2.2 AA checks on rendered output.

- **prevention-info-open-reviewgate-005** (review workflow + ledger)
  - Defines the two-signature gate (credentialed expert + patient advocate) required **before any
    public-facing content publishes**, the reviewer-credential record, and the **signoff ledger** schema
    (reviewer, credential, role, date, decision, notes — no PII beyond consented professional identity).
  - Defines the **re-verification cadence** trigger (interval + on-guidance-change) feeding M6.

**M0 Definition of Done:** editorial/license/provenance policy spec (expert + advocate signed-off);
content model + JSON Schema merged; repo + TS/ESM + CI skeleton green; the six CI quality gates
(license-compatibility, citation-coverage, link-check, staleness, readability, a11y) running and
enforcing; review workflow + signoff-ledger spec in place; pilot vertical (UV) + partner profile
selected (or shortlisted with the fixed 2026-08-31 decision). No health content authored yet.

---

## Milestone M1 — Evidence base (UV pilot)

| ID | Title | Type | Size | Risk | Deliverable | Depends on | Reviewer |
|---|---|---|---|---|---|---|---|
| prevention-info-open-sources-006 | UV/sun source vetting: verify each source license + record provenance | data | medium | high | dataset | 001, 002, 004 | Maintainer + License reviewer |
| prevention-info-open-claims-007 | UV/sun evidence extraction: provenanced claim set (facts-only-safe) | data | medium | high | dataset | 006 | Maintainer + Expert |

**Acceptance criteria — key tasks**

- **prevention-info-open-sources-006** (UV source vetting)
  - Every UV/sun source recorded in the registry with publisher, title, URL, retrieval date,
    jurisdiction, **license + legal status**, and the `reuse` flag (`text` for PD federal; `facts-only`/
    `cite-only` for WHO/IARC/society). Only license-cleared sources are enabled.
  - Aggregate-only statistics (e.g., SEER/CDC USCS for melanoma incidence context) recorded with
    version + retrieval date; **no patient-level data**.
  - License linter passes; provenance complete; recorded before any claim is drawn.

- **prevention-info-open-claims-007** (UV claim set)
  - Atomic assertions extracted with `sourceIds[]`, citation, retrieval date, `validUntil`, and
    `consensusNote`; **facts-only** for WHO/IARC (no verbatim text); causation language constrained to
    source.
  - 100% of claims carry resolvable provenance (citation-coverage check passes); license linter passes
    (no NC/SA/ARR text reuse). Expert spot-checks accuracy of the claim set.

**M1 Definition of Done:** a license-verified, fully-provenanced UV/sun **evidence base** (vetted source
registry + extracted claim set) that passes the license-compatibility and citation-coverage gates, with
WHO/IARC handled facts-only — ready for authoring, **before** any English prose is written.

---

## Milestone M2 — Author + review UV (expert-gated)

| ID | Title | Type | Size | Risk | Deliverable | Depends on | Reviewer |
|---|---|---|---|---|---|---|---|
| prevention-info-open-author-008 | UV/sun plain-language explainer set (cited, FK ≤ 8, "not medical advice") | writing | medium | high | document | 007 | Expert + Advocate |
| prevention-info-open-review-009 | UV/sun expert (preventive-med + dermatology) + advocate review & sign-off | maintenance | medium | high | document | 008 | Expert + Advocate |
| prevention-info-open-a11y-010 | Accessibility + plain-language QA (WCAG 2.2 AA, readability, plain-language checklist) | code | small | medium | pr | 008 | Maintainer |

**Acceptance criteria — key tasks**

- **prevention-info-open-author-008** (UV explainers)
  - Each explainer is written **only** from the M1 provenanced claim set; **every sentence ties to a
    claim/source ID** (100% citation coverage); no claim beyond the sourced causation scope.
  - Meets the reading-level target (FK grade ≤ 8); persistent **"not medical advice / talk to a
    clinician"** framing; government-endorsement disclaimer present.
  - Contains **no** personalized risk/screening recommendation, symptom checker, or product/brand
    endorsement (non-goals enforced).

- **prevention-info-open-review-009** (UV expert + advocate sign-off)
  - A credentialed **preventive-medicine/oncology physician and a dermatologist** review for accuracy,
    safety, and causation scope; a **patient advocate** reviews framing, dignity, and clarity. **Both
    sign off** (recorded in the ledger) before publication.
  - Any requested changes are applied and re-reviewed; the signoff ledger records reviewer credential,
    date, and decision.

**M2 Definition of Done:** the UV/sun vertical is **published**: explainers authored from the
provenanced claim set, 100% citation coverage, FK ≤ 8, WCAG 2.2 AA, "not medical advice" framing, and
**both expert and advocate sign-offs recorded**. **Gated on a secured credentialed expert + advocate**
(if not secured by the M2 entry date, the project holds at M1 per the decision rule).

---

## Milestone M3 — Expand to tobacco + HPV (expert-gated)

| ID | Title | Type | Size | Risk | Deliverable | Depends on | Reviewer |
|---|---|---|---|---|---|---|---|
| prevention-info-open-tobacco-011 | Tobacco: source vetting + provenanced claims + plain-language explainer set | writing | large | high | document | 004, 009 | Expert + Advocate |
| prevention-info-open-tobacco-review-012 | Tobacco expert + advocate review & sign-off | maintenance | medium | high | document | 011 | Expert + Advocate |
| prevention-info-open-hpv-013 | HPV: source vetting + claims + explainer set (evidence-based, vaccine-confident) | writing | large | high | document | 004, 009 | Expert + Advocate |
| prevention-info-open-hpv-review-014 | HPV expert + advocate review & sign-off (incl. vaccine-confidence framing check) | maintenance | medium | high | document | 013 | Expert + Advocate |

**Acceptance criteria — key tasks**

- **prevention-info-open-hpv-013** (HPV explainers)
  - Built from license-verified sources (CDC/ACIP, NCI, USPSTF cervical-screening context as PD basis;
    WHO position papers / IARC facts-only); 100% citation coverage; causation scope respected.
  - Reflects the **evidence-based public-health consensus**; is **vaccine-confident** and **does not
    platform debunked claims**; may **name-and-correct** common misconceptions with sources.
  - Currency-sensitive items (vaccination age/dosing, screening intervals) carry tight `validUntil`
    windows; meets FK ≤ 8 and "not medical advice" framing.

- **prevention-info-open-hpv-review-014** (HPV sign-off)
  - Expert + advocate sign off; review includes an explicit **vaccine-confidence / non-hesitancy framing
    check** (does the content build confidence and avoid amplifying myths?).
  - Recorded in the signoff ledger; changes applied and re-reviewed before publication.

**M3 Definition of Done:** tobacco and HPV verticals authored from license-verified, provenanced claim
sets, all CI gates green, and **expert + advocate signed-off** (HPV with the vaccine-confidence framing
check) — all three verticals now published and compliant.

---

## Milestone M4 — Eval, i18n & hardening

| ID | Title | Type | Size | Risk | Deliverable | Depends on | Reviewer |
|---|---|---|---|---|---|---|---|
| prevention-info-open-eval-015 | Eval harness: citation-coverage, source-faithfulness, readability, currency (go/no-go) | code | medium | high | pr | 009, 012, 014 | Maintainer + Expert |
| prevention-info-open-i18n-016 | Translation pipeline + first localization with bilingual expert review | translation | medium | high | translation | 015 | Bilingual reviewer + Advocate |

**Acceptance criteria — key tasks**

- **prevention-info-open-eval-015** (eval harness)
  - Reports, across all published content: **100% citation coverage**, **source-faithfulness** (sampled
    claims checked against cited source; no over-claim beyond causation scope), **readability** (FK ≤ 8),
    and **currency** (0 claims past `validUntil`).
  - Acts as a **go/no-go**: any failing bar blocks distribution (M5) until fixed.

- **prevention-info-open-i18n-016** (translation)
  - Translation pipeline produces a localized version preserving every citation/provenance link;
    **no machine-only translation ships** — a **bilingual expert reviews** for fidelity and a patient
    advocate for clarity; both recorded.
  - Localized output re-passes citation-coverage, readability (per-language target), and a11y gates.

**M4 Definition of Done:** the eval proves all four quality bars across the three verticals; a
translation pipeline exists and **≥ 1 bilingually-reviewed localization** is published; content is
distribution-ready.

---

## Milestone M5 — Partner adoption & handoff (the deed)

| ID | Title | Type | Size | Risk | Deliverable | Depends on | Reviewer |
|---|---|---|---|---|---|---|---|
| prevention-info-open-partner-017 | Secure distribution partner + steward + aggregate/anonymous outcome instrument | research | medium | high | document | 015 | Steward + Maintainer |
| prevention-info-open-handoff-018 | Partner distributes to a real audience; aggregate outcome recorded (the deed) | maintenance | medium | high | document | 017 | Steward + Expert + Advocate |

**Acceptance criteria — key tasks**

- **prevention-info-open-partner-017** (secure partner + steward)
  - A real distribution partner (FQHC / library / advocacy org / public-health dept) and a **steward**
    are secured; `verifiedNeed` flips to **true**; a lightweight **aggregate/anonymous** outcome
    instrument (pre/post comprehension, referral, or uptake signal) is agreed (no PII to the repo).
  - Driven by the **dated partner-acquisition plan** (partner by 2027-01-31). If no partner is secured
    by **~2027-03-31**, apply the **build-vs-mothball/pivot decision rule** (donate the reviewed,
    license-clean content to an OER/health-literacy library as a reference deed, or mothball) — recorded
    in governance — rather than ship to no real beneficiary.

- **prevention-info-open-handoff-018** (closed loop — the deed)
  - The partner distributes the reviewed content to a defined real audience; **≥ 1 aggregate/anonymous
    beneficiary-outcome signal is recorded** (comprehension gain, referral, or behavior/uptake signal).
  - Content remains expert- + advocate-signed-off, provenance complete, CI gates green; outcome logged
    in the governance/outcomes record.

**M5 Definition of Done:** project-level **Definition of Shipped** met — a real partner puts the
reviewed, license-clean, accessible content in front of a real audience and an aggregate/anonymous
beneficiary-outcome signal is recorded, with content signed-off and provenance complete. *(Gated on a
secured partner — TO BE SECURED.)*

---

## Milestone M6 — Sustain & scale (post-delivery)

| ID | Title | Type | Size | Risk | Deliverable | Depends on | Reviewer |
|---|---|---|---|---|---|---|---|
| prevention-info-open-ops-019 | Re-verification cadence + link/staleness monitoring + maintenance rotation + gated-expansion process | maintenance | medium | medium | document | 018 | Maintainer + Expert |

**Acceptance criteria — prevention-info-open-ops-019**
- Defines the **re-verification cadence** (interval + on-guidance-change) where content is re-checked
  against current authority guidance and **re-signed-off**; stale content is withheld until re-verified.
- Stands up link/staleness monitoring and a **named maintenance rotation**; outcomes tracked with the
  partner as aggregate/anonymous.
- Documents the **gated expansion process** for adding a vertical (alcohol/radon/diet/etc.) or a
  language — same source-vetting → claims → authoring → expert + advocate (or bilingual) sign-off path.

**M6 Definition of Done:** the project is sustainably maintained — content kept current via a re-
verification cadence + re-sign-off, link/staleness monitored, a rotation owning it, outcomes tracked
with the partner, and a gated path for new verticals/languages.

---

## Backlog / future

| ID | Title | Type | Size | Risk | Deliverable | Notes |
|---|---|---|---|---|---|---|
| prevention-info-open-vertical-020 | Alcohol & cancer-risk explainer set | writing | large | high | document | New vertical; full source-vetting + expert + advocate sign-off |
| prevention-info-open-vertical-021 | Radon / indoor-air & lung-cancer explainer set | writing | medium | high | document | New vertical; gated process |
| prevention-info-open-vertical-022 | Diet/obesity & physical-activity prevention explainers | writing | large | high | document | New vertical; consensus-only framing |
| prevention-info-open-vertical-023 | Hepatitis B/C & liver-cancer prevention explainers | writing | medium | high | document | New vertical; vaccine-confident framing |
| prevention-info-open-i18n-024 | Additional language localizations | translation | large | high | translation | Each gated on bilingual expert review |
| prevention-info-open-audio-025 | Read-aloud audio + text-aligned narration (accessibility) | code | medium | medium | pr | Health-literacy + low-vision benefit |
| prevention-info-open-print-026 | Printable, clinic/library-ready handouts (accessible PDFs) | design-spec | small | medium | document | Derived from signed-off content; CC-BY-4.0 |
| prevention-info-open-feed-027 | Guidance-change watch feed (authority-update monitoring) | code | medium | low | pr | Feeds the re-verification cadence |

---

## Generated task index

> Auto-generated by Hee-Lee Oss task-decomposition agent on 2026-06-29. All files in `tasks/` are schema-valid per `packages/schema/src/schemas.ts`.

| File | ID | Title | Type | Deliverable | riskTier | tokenEstimate | status |
|---|---|---|---|---|---|---|---|
| tasks/prevention-info-open-topic-000.json | prevention-info-open-topic-000 | Pilot vertical + distribution-partner-profile selection (scored; gates M2+) | research | document | medium | small | open |
| tasks/prevention-info-open-compliance-001.json | prevention-info-open-compliance-001 | Source-license, provenance & "not medical advice" editorial policy specification | design-spec | document | high | medium | open |
| tasks/prevention-info-open-schema-002.json | prevention-info-open-schema-002 | Source / Claim / Article / Review content model + JSON Schema | code | pr | medium | medium | open |
| tasks/prevention-info-open-repo-003.json | prevention-info-open-repo-003 | Repo + pnpm/TS/ESM + CI (build/test/lint) + static-site scaffolding | code | pr | low | small | open |
| tasks/prevention-info-open-ci-004.json | prevention-info-open-ci-004 | CI quality gates: license-compatibility, citation-coverage, link-check, staleness, readability, a11y | code | pr | high | large | open |
| tasks/prevention-info-open-reviewgate-005.json | prevention-info-open-reviewgate-005 | Expert + patient-advocate review workflow + signoff ledger spec | design-spec | document | high | small | open |
| tasks/prevention-info-open-sources-006.json | prevention-info-open-sources-006 | UV/sun source vetting: verify each source license + record provenance | data | dataset | high | medium | open |
| tasks/prevention-info-open-claims-007.json | prevention-info-open-claims-007 | UV/sun evidence extraction: provenanced claim set (facts-only-safe) | data | dataset | high | medium | open |
| tasks/prevention-info-open-author-008.json | prevention-info-open-author-008 | UV/sun plain-language explainer set (cited, FK <= 8, "not medical advice") | writing | document | high | medium | open |
| tasks/prevention-info-open-review-009.json | prevention-info-open-review-009 | UV/sun expert (preventive-med + dermatology) + advocate review & sign-off | maintenance | document | high | medium | open |
| tasks/prevention-info-open-a11y-010.json | prevention-info-open-a11y-010 | Accessibility + plain-language QA (WCAG 2.2 AA, readability, plain-language checklist) | code | pr | medium | small | open |
| tasks/prevention-info-open-tobacco-011.json | prevention-info-open-tobacco-011 | Tobacco: source vetting + provenanced claims + plain-language explainer set | writing | document | high | large | open |
| tasks/prevention-info-open-tobacco-review-012.json | prevention-info-open-tobacco-review-012 | Tobacco expert + advocate review & sign-off | maintenance | document | high | medium | open |
| tasks/prevention-info-open-hpv-013.json | prevention-info-open-hpv-013 | HPV: source vetting + claims + explainer set (evidence-based, vaccine-confident) | writing | document | high | large | open |
| tasks/prevention-info-open-hpv-review-014.json | prevention-info-open-hpv-review-014 | HPV expert + advocate review & sign-off (incl. vaccine-confidence framing check) | maintenance | document | high | medium | open |
| tasks/prevention-info-open-eval-015.json | prevention-info-open-eval-015 | Eval harness: citation-coverage, source-faithfulness, readability, currency (go/no-go) | code | pr | high | medium | open |
| tasks/prevention-info-open-i18n-016.json | prevention-info-open-i18n-016 | Translation pipeline + first localization with bilingual expert review | writing | translation | high | medium | open |
| tasks/prevention-info-open-partner-017.json | prevention-info-open-partner-017 | Secure distribution partner + steward + aggregate/anonymous outcome instrument | research | document | high | medium | open |
| tasks/prevention-info-open-handoff-018.json | prevention-info-open-handoff-018 | Partner distributes to a real audience; aggregate outcome recorded (the deed) | maintenance | document | high | medium | open |
| tasks/prevention-info-open-ops-019.json | prevention-info-open-ops-019 | Re-verification cadence + link/staleness monitoring + maintenance rotation + gated-expansion process | maintenance | document | medium | medium | open |
| tasks/prevention-info-open-vertical-020.json | prevention-info-open-vertical-020 | Alcohol & cancer-risk explainer set | writing | document | high | large | open |
| tasks/prevention-info-open-vertical-021.json | prevention-info-open-vertical-021 | Radon / indoor-air & lung-cancer explainer set | writing | document | high | medium | open |
| tasks/prevention-info-open-vertical-022.json | prevention-info-open-vertical-022 | Diet/obesity & physical-activity prevention explainers | writing | document | high | large | open |
| tasks/prevention-info-open-vertical-023.json | prevention-info-open-vertical-023 | Hepatitis B/C & liver-cancer prevention explainers | writing | document | high | medium | open |
| tasks/prevention-info-open-i18n-024.json | prevention-info-open-i18n-024 | Additional language localizations | writing | translation | high | large | open |
| tasks/prevention-info-open-audio-025.json | prevention-info-open-audio-025 | Read-aloud audio + text-aligned narration (accessibility) | code | pr | medium | medium | open |
| tasks/prevention-info-open-print-026.json | prevention-info-open-print-026 | Printable, clinic/library-ready handouts (accessible PDFs) | design-spec | document | medium | small | open |
| tasks/prevention-info-open-feed-027.json | prevention-info-open-feed-027 | Guidance-change watch feed (authority-update monitoring) | code | pr | low | medium | open |

**Notes:**
- Seed file (`prevention-info-open-compliance-001.json`) was present in the repo before decomposition; 27 new files added.
- No fan-out dimensions were explicitly enumerated in TASKS.md; each backlog row maps 1:1 to one task JSON.
- All patient-facing health content tasks carry `riskTier: high` with clinician sign-off in acceptanceCriteria, per the cancer-track guardrails.
- Translation tasks use `type: writing` + `deliverable: translation` per schema (no `translation` type enum exists).
- All tasks: `lane: donated`, `verifiedNeed: false`, `requestor: TO BE SECURED` (no partner secured at cold-start).

---

## Example task JSON

Complete, schema-valid Task JSON for the first M0 task (`prevention-info-open-compliance-001`):

```json
{
  "id": "prevention-info-open-compliance-001",
  "title": "Source-license, provenance & \"not medical advice\" editorial policy specification",
  "project": "prevention-info-open",
  "type": "design-spec",
  "lane": "donated",
  "priority": "high",
  "domain": ["health", "cancer-prevention", "public-health", "licensing", "content"],
  "riskTier": "high",
  "urgent": false,
  "deliverable": "document",
  "tokenEstimate": "medium",
  "status": "open",
  "context": "Prevention-Info-Open produces plain-language, primary-source-cited public education on the three highest-impact modifiable cancer-risk areas (tobacco, HPV, UV/sun). It sits inside the Hee-Lee Oss cancer track and is bound by its guardrails: open-access/aggregate/de-identified data only (no controlled-access, patient-level, or genomic data); per-source license verification before any reuse; no medical advice (education-only + 'not medical advice' + credentialed expert and patient-advocate review); and provenance on every assertion. The most reusable sources are U.S. federal works (public domain), while the most globally authoritative (WHO/IARC) are CC BY-NC-SA 3.0 IGO and therefore incompatible with this project's CC-BY-4.0 output if their text is reproduced. This cold-start task writes the authoritative policy that every later source-vetting, authoring, and review task must implement and be tested against, BEFORE any health content is created. No distribution partner or credentialed reviewer is yet secured.",
  "objective": "Write the binding editorial / source-license / provenance policy specification: the verbatim cancer-track guardrails, the per-source reuse model (text vs facts-only vs cite-only) with public-domain-first prose and WHO/IARC handled facts-only/cite-only, the per-assertion provenance record, the 'not medical advice' framing, the reading-level and accessibility targets, the causation-scope and government-endorsement rules, and the credentialed-expert + patient-advocate sign-off gate (including the HPV vaccine-confidence framing check) that all later tasks and CI gates enforce.",
  "acceptanceCriteria": [
    "Encodes the cancer-track guardrails verbatim: open-access/aggregate/de-identified data only; no controlled-access, patient-level, or genomic data (TCGA/CPTAC/COSMIC/OncoKB out of scope); per-source license verification before reuse; no medical advice; provenance on every assertion",
    "Defines the per-source reuse flag (text | facts-only | cite-only) and the rule that public-domain federal sources are the basis for reusable prose while WHO/IARC (CC BY-NC-SA 3.0 IGO) and all-rights-reserved society sources are facts-only/cite-only and never reproduced as text in the CC-BY-4.0 output",
    "Specifies the per-assertion provenance record (sourceId(s), citation, retrievalDate, license, lastVerified, validUntil, consensusNote, causationScope) that CI citation-coverage and staleness gates will enforce",
    "Mandates the persistent 'not medical advice / talk to a clinician or local authority' framing, the government-endorsement disclaimer, the embedded-third-party-media exclusion, and the causation-scope constraint (no claim beyond what the source states)",
    "Sets the reading-level target (Flesch-Kincaid grade <= 8) and accessibility target (WCAG 2.2 AA) as enforceable gates",
    "Requires credentialed-expert (preventive-medicine/oncology physician + vertical specialist such as a dermatologist for UV) AND patient-advocate sign-off before any public-facing content publishes, including an explicit HPV vaccine-confidence / non-hesitancy framing check",
    "Reviewed and signed off by a credentialed expert and a patient advocate (recorded in the signoff ledger)"
  ],
  "resources": [
    "planning/projects/prevention-info-open/PLAN.md",
    "planning/ROADMAP.md",
    "CLAUDE.md",
    "docs/good-deed-definition.md",
    "packages/schema/src/schemas.ts"
  ],
  "output": "A reviewed policy-specification document (the editorial / source-license / provenance charter) defining the cancer-track guardrails, the per-source reuse model, the per-assertion provenance record, the 'not medical advice' framing, the reading-level/accessibility targets, and the expert + advocate sign-off gate - the contract that the content schema (prevention-info-open-schema-002), the CI gates (prevention-info-open-ci-004), and all source-vetting/authoring/review tasks implement and are verified against.",
  "requestor": "TO BE SECURED",
  "verifiedNeed": false,
  "outputLicense": "CC-BY-4.0"
}
```
</content>
