# Prevention-Info-Open — PLAN.md

> Status: Draft · Version: 0.1.0 · Last updated: 2026-06-28 · Owner: TBD (maintainer) · Lane: donated

Plain-language, primary-source-cited public education on the three highest-impact **modifiable**
cancer-risk areas — **tobacco, HPV, and ultraviolet (sun/UV) exposure** — built **only** from
authoritative public-health sources whose licenses permit reuse, with **provenance on every
assertion**, an explicit **"not medical advice"** stance, and **credentialed expert + patient-advocate
review** before anything reaches the public.

This is a **content/data** good-deed project, not a clinical tool. It tells people, in language they
can actually read, what the world's public-health authorities already agree on about reducing their
own cancer risk — and it makes the receipts (sources, dates, licenses) part of the product, not an
afterthought.

---

## Executive summary

Roughly a large share of cancer cases are attributable to **modifiable** exposures, and three of the
biggest and best-established are tobacco use, persistent HPV infection (vaccine-preventable), and
ultraviolet radiation. Authoritative, evidence-based guidance on all three already exists — from the
U.S. Surgeon General, CDC, the National Cancer Institute (NCI), the U.S. Preventive Services Task
Force (USPSTF), the World Health Organization (WHO), and the International Agency for Research on
Cancer (IARC). The problem is **not** a lack of knowledge; it is that the knowledge is fragmented,
written at a reading level most adults find hard, scattered across dozens of pages and PDFs,
sometimes out of date in third-party reproductions, and frequently drowned out by commercial or
ideological misinformation (e.g., vaccine hesitancy, tanning-industry messaging). Prevention-Info-Open
turns that authoritative-but-inaccessible corpus into **clear, sourced, openly-licensed, accessible,
translatable** explainers a non-expert can trust and act on.

**The single most important design fact is that health accuracy and source-license discipline are
safety-critical, not editorial niceties.** This project sits inside Hee-Lee Oss's **cancer track**, whose
**binding guardrails** (see *Data, licensing & compliance*) govern every task: **open-access /
aggregate / de-identified data only** (no controlled-access or identifiable patient data ever);
**per-source license verification** before any reuse; **no medical advice** — all output is
**education-only**, carries a persistent **"not medical advice"** label, and is **reviewed and signed
off by a credentialed expert (preventive-medicine/oncology physician, plus the relevant specialist —
e.g., a dermatologist for the UV vertical) and a patient advocate** before publication; and
**provenance on every assertion**. The project is **HIGH risk-tier on all public-facing content**
(it is health information), even though the portfolio lists the project at *medium* — we treat the
content surface as `high` and gate it accordingly. The accuracy of a claim and the legality of the
source it came from are tested in CI and signed off by humans; neither ships on trust.

**The headline license gate.** The most reusable sources are **U.S. federal works** (CDC, NCI,
USPSTF, Surgeon General, SEER), which are **public domain** under 17 U.S.C. §105. The most globally
authoritative sources — **WHO and IARC** — are typically licensed **CC BY-NC-SA 3.0 IGO** (non-
commercial, share-alike), which is **incompatible** with this project's **CC-BY-4.0** output if their
copyrightable text is reproduced. The project's conservative resolution (detailed in §7) is to **base
reusable prose on public-domain federal sources, extract only non-copyrightable facts from WHO/IARC
and cite them, and never paste NC/SA-licensed text into a CC-BY output.** This rule is enforced by a
**license-compatibility linter in CI**, not left to author judgment.

**Honesty note: no distribution partner, pilot audience, or credentialed reviewer is yet secured.**
Every delivery-dependent task is marked `requestor: TO BE SECURED` with `verifiedNeed: false`. The
project is **not "shipped" on merge**; per Hee-Lee Oss's "delivered, not merged" bar it is shipped only when
a real partner puts the reviewed content in front of a real audience and an outcome is recorded
(§4, §8). Outreach is **time-boxed, not open-ended** (below), with a **build-vs-mothball/pivot
decision rule** if the dates slip — so we never ship unreviewed or unwanted health content to no one.

**Partner-acquisition plan (dated) + decision rule.** By **2026-08-31**: pilot topic-vertical
selected (criteria in *Open questions*) and ≥ 3 candidate distribution partners (an FQHC / community
health center, a public-library system, a cancer patient-advocacy org, or a local/state public-health
department) in active conversation. By **2026-10-31**: credentialed expert reviewer(s) + a patient
advocate secured (this **gates all content authoring/review in M2+**). By **2027-01-31**: a
distribution partner + steward secured (M5 gate). **Decision rule:** if no credentialed expert is
secured by the M2 entry date, content authoring does **not** start — the project holds at M1 (compliant
platform + license-verified evidence base). If no distribution partner is secured by **~2027-03-31**,
the project does **not** ship blindly: it either **(a) pivots** the last-mile beneficiary (e.g., hands
the reviewed, openly-licensed content to an existing OER/health-literacy library such as MedlinePlus-
adjacent community channels or Wikipedia/Wikiversity as a reference deed) or **(b) mothballs** to
maintenance-only, with the decision recorded in governance.

---

## Problem & beneficiaries

**Who is helped (directly):** members of the general public who want to reduce their own (or their
family's) modifiable cancer risk but cannot easily parse primary public-health guidance — with a
deliberate priority on **lower-health-literacy and underserved audiences**, for whom the reading-level
and language barriers are highest and the misinformation exposure is often greatest. Secondary direct
users: **community health workers, patient-advocate organizations, health educators, librarians,
small clinics/FQHCs, school nurses, and translators**, who need ready-to-use, trustworthy, openly-
licensed material they can hand out, localize, and adapt without legal risk.

**Who is helped (ultimately):** people who, because the information was finally clear and credible,
**quit or never start tobacco, complete HPV vaccination (and appropriate screening), and adopt sun-
safe behavior** — and thereby lower their lifetime cancer risk. These are the real beneficiary
outcomes the project is measured against (§4), not page views.

**The need.** The evidence base is settled and authoritative, but:
- **Readability gap.** Federal and WHO guidance is frequently written well above the average adult
  reading level; health-literacy research consistently finds consumer health text too hard for the
  audiences who need it most.
- **Fragmentation + staleness.** Guidance is spread across many pages/PDFs and changes over time
  (e.g., HPV vaccination age/dosing guidance and cervical-screening intervals have been revised).
  Third-party reproductions go stale and are rarely re-verified.
- **Misinformation pressure.** Tobacco/vaping marketing, the tanning industry, and organized vaccine
  hesitancy actively contest this space. Clear, sourced, neutral material is a countermeasure.
- **License fog.** Well-meaning reusers copy WHO/IARC (NC/SA) or copyrighted society text (ACS, AAD)
  into "open" materials, creating downstream licensing landmines. A rigorously license-clean corpus is
  itself a public good.

**Verified need / partner:** **TO BE SECURED.** No specific distribution partner, pilot audience, or
sponsoring organization has yet committed, and no credentialed reviewer is yet engaged. Target
partner profiles to pursue: an FQHC or community health center; a public-library system; a cancer
patient-advocacy organization (e.g., a prevention-focused nonprofit); a local/state public-health
department; or a university preventive-medicine / public-health program willing to provide
credentialed review. Until one is secured, the project builds the agent-neutral content platform, the
license-verified evidence base, and **one illustrative topic-vertical** for review, and marks all
delivery/adoption work `TO BE SECURED`. Outreach is **dated** (see executive summary) and governed by
the **build-vs-mothball/pivot decision rule** — rather than shipping unreviewed or unwanted health
content.

---

## Goals and non-goals

**Goals**

- Produce **plain-language, primary-source-cited** explainers on tobacco, HPV, and UV/sun cancer
  prevention that a non-expert can read and act on, at a defined **reading-level target** (Flesch–
  Kincaid grade ≤ 8; aim 6–8).
- Make **provenance a first-class part of the product**: every assertion carries `sourceId(s)`,
  citation, retrieval date, source license, `lastVerified`, and `validUntil`.
- Build the corpus **only** from sources whose licenses permit the intended reuse, with **per-source
  license verification recorded** and a **CC-BY-4.0** output that is **license-clean** (no NC/SA
  contamination).
- Ensure **no medical advice**: persistent "not medical advice / talk to a clinician" framing, and
  **credentialed-expert + patient-advocate sign-off** on every public-facing piece before publication.
- Ship **accessible** (WCAG 2.2 AA), **translation-ready**, and **freely reusable** material that
  partners can distribute and localize.
- Prove, via an eval, that the content meets its **citation-coverage (100%), source-faithfulness,
  readability, and currency** bars — and is measurably clearer than the source guidance it derives
  from.

**Non-goals**

- **Not medical advice, diagnosis, triage, or treatment guidance.** No symptom checker, no "should I
  get screened?" personalized recommender, no dosing advice. It points people **to** clinicians and
  authorities; it does not replace them.
- **Not personalized risk assessment.** No individual risk calculators, no tailored screening-
  eligibility tools (those are higher-risk, separate projects).
- **No patient-level, identifiable, or controlled-access data**, ever. No genomic datasets (TCGA/
  CPTAC/COSMIC/OncoKB are **out of scope** for this content project; only **aggregate** statistics —
  SEER/CDC/GLOBOCAN — may be cited for context).
- **Not anti-vaccine, vaccine-hesitant, or "both-sides" on settled science.** HPV content reflects the
  evidence-based public-health consensus; it does not platform debunked claims (it may *name and
  correct* common misconceptions, with sources).
- **Not partisan, not commercial, not promotional.** No product/brand recommendations (e.g., specific
  sunscreens or cessation products beyond naming authority-endorsed *categories*); no for-profit
  primary benefit.
- **Not a comprehensive cancer-prevention encyclopedia (yet).** Scope is the three named verticals;
  alcohol, diet/obesity, physical activity, radon, hepatitis B/liver, and occupational exposures are
  **backlog**, not v1.
- **Not a live clinical reference.** Content carries currency windows and a re-verification cadence; it
  is education, explicitly time-stamped.

---

## Success metrics (outcomes)

Outcome-based and beneficiary-centric. Vanity metrics (raw page views) are explicitly **not** success.

| # | Outcome metric | Baseline | Target | How measured |
|---|---|---|---|---|
| 1 | **Reviewed, published explainers** across the 3 verticals, each expert + advocate signed-off | 0 | ≥ 3 verticals fully published (UV pilot first) | Signoff ledger; published content count |
| 2 | **Citation coverage** — share of assertions with attached, verifiable source | n/a | **100%** (hard gate; 0 uncited claims ship) | CI citation-coverage check + eval |
| 3 | **Readability** — share of published pieces meeting reading-level target | n/a | 100% at FK grade ≤ 8 | Automated readability scorer in CI |
| 4 | **Source-license cleanliness** — published output contains zero NC/SA-contaminated text | n/a | 100% clean (hard gate) | License-compatibility linter + human review |
| 5 | **Currency** — share of live assertions within their `validUntil` window | n/a | 100% in-window (stale auto-flagged/withheld) | Staleness check in CI + review cadence |
| 6 | **Reach via a real partner** (the deed) — a partner distributes the content to a defined audience | 0 | ≥ 1 partner distributing to a real audience | Partner confirmation + distribution record |
| 7 | **Beneficiary outcome signal** (with partner) — e.g., HPV-vaccine intent/uptake, quit-line referrals, sun-safe behavior change, or comprehension gain | none | ≥ 1 documented outcome (pre/post comprehension or a referral/uptake signal) | Partner-collected, **aggregate/anonymous** eval (§14) |
| 8 | **Accessibility** — published pieces meeting WCAG 2.2 AA | n/a | 100% | Automated + manual a11y audit |
| 9 | **Translation fidelity** (once i18n) — bilingual-expert-approved localizations | 0 | ≥ 1 language, reviewer-approved | Bilingual review signoff |

Note on metric #7: any outcome measurement is **aggregate and de-identified**, owned by the partner,
and must clear the project's no-PII stance (§14). We measure *whether the information helped*, not
*who read it*.

---

## Scope

**In scope**
- Plain-language explainers for **tobacco** (smoking + smokeless + secondhand + vaping where authority
  guidance exists), **HPV** (vaccine-preventable cancers, vaccination, and the role of cervical
  screening as public-health context), and **UV/sun** (sun-safe behavior, indoor tanning, skin-cancer
  prevention).
- A **machine-readable source registry** (each source license-tagged + provenance-stamped) and a
  **provenanced claim/assertion model**.
- A **content model + static publishing** pipeline (structured Markdown + JSON provenance sidecars).
- **CI quality gates**: license-compatibility lint, citation-coverage, link-check, staleness/currency,
  readability, and accessibility.
- A **human review workflow** (credentialed expert + patient advocate) with a recorded signoff ledger.
- **Accessibility** (WCAG 2.2 AA) and **translation-readiness**; at least one reviewed translation.
- Citing **aggregate** statistics (SEER, CDC USCS/WONDER, GLOBOCAN/IARC GCO) for context only.

**Out of scope**
- Any **medical advice, diagnosis, triage, treatment, or dosing**; any **personalized** risk or
  screening recommendation; any symptom checker.
- Any **identifiable, patient-level, or controlled-access** data (dbGaP/EGA/biobanks) and any
  **genomic** datasets (TCGA/CPTAC/COSMIC/OncoKB) — out of scope for this project.
- **Reproducing copyrighted text** from WHO/IARC (NC/SA) or from professional societies (ACS, AAD,
  Mayo, etc.) into the open output. (Facts may be extracted and cited; text may not be copied.)
- **Brand/product promotion**, commercial endorsement, or any for-profit-primary deliverable.
- Languages/verticals **beyond v1** (backlog): alcohol, diet/obesity, physical activity, radon,
  hepatitis B/liver, occupational/environmental carcinogens; additional translations.
- A **live, real-time** clinical reference (the product is time-stamped, periodically re-verified
  education).

---

## Solution approach & architecture

A **source-to-publication content pipeline** with provenance and license discipline wired through
every stage, plus automated CI gates and a human expert-review gate.

**Pipeline (stages)**

1. **Source registry & license vetting.** Each candidate source is recorded in a machine-readable
   registry with: publisher, title, URL, retrieval date, jurisdiction, **license + legal-status note**
   (public-domain federal / CC BY-NC-SA 3.0 IGO / all-rights-reserved), an explicit
   `reuse: text | facts-only | cite-only` flag, and `lastVerified` / `validUntil`. **No source is
   usable until vetted and recorded.**
2. **Evidence extraction (provenanced claims).** Authors extract atomic **assertions** as structured
   records (`claim`, `sourceIds[]`, `citation`, `retrievalDate`, `confidence/consensus note`). For
   `facts-only` sources (WHO/IARC), only **non-copyrightable facts** are captured — never verbatim
   prose. Causation language is constrained to what the source states (no over-claiming).
3. **Plain-language authoring.** Explainers are written from the provenanced claim set at the
   reading-level target, every sentence tied to claim/source IDs. Persistent "not medical advice" +
   "talk to a clinician/your local authority" framing is templated in.
4. **Automated QA (CI).** License-compatibility lint, citation-coverage (no claim without a source),
   link-check, staleness/currency, readability scoring, and accessibility checks run on every PR.
5. **Human review & sign-off.** A **credentialed expert** (preventive-medicine/oncology physician +
   the vertical's specialist, e.g., dermatology for UV) and a **patient advocate** review for accuracy,
   safety, framing (incl. vaccine-confidence framing for HPV), and plain-language clarity; sign-off is
   recorded in a ledger. **Nothing publishes without both.**
6. **Publish & localize.** Static, accessible site/artifacts; translation pipeline produces localized
   versions, each **bilingually reviewed**.
7. **Maintain.** Scheduled re-verification against current authority guidance; stale content is
   flagged/withheld until re-verified and **re-signed-off**.

**Tech stack** (agent-neutral, per CLAUDE.md): **TypeScript + ESM, pnpm** workspaces. Content as
**structured Markdown (frontmatter) + JSON provenance sidecars**, validated against a JSON Schema.
A small TS toolchain provides the registry/claim schemas and the CI checkers (license-lint, citation-
coverage, staleness, readability via a Flesch–Kincaid implementation, link-check). Static site
generation for publication; no server, no user accounts, **no data collection**. Code: **MIT**;
content/data: **CC-BY-4.0**.

**Data model (core records)**
- **Source** — `id, publisher, title, url, retrievalDate, jurisdiction, license, legalStatus,
  reuse(text|facts-only|cite-only), lastVerified, validUntil, notes`.
- **Claim/Assertion** — `id, text, sourceIds[], citation, retrievalDate, consensusNote,
  causationScope`.
- **Article/Explainer** — `id, vertical(tobacco|hpv|uv), title, readingLevel, claimRefs[],
  notMedicalAdvice:true, lastReviewed, reviewers[], translations[]`.
- **Review** — `articleId, reviewerName, credential, role(expert|advocate|bilingual), date,
  decision(approved|changes), notes` (no PII beyond reviewer's professional identity, by consent).
- **Translation** — `articleId, lang, translator, reviewer, date, status`.

**Key decisions**
- **Public-domain-first sourcing** for reusable prose; WHO/IARC are **facts-only/cite-only**.
- **Provenance is enforced in CI**, not by convention ("no source, no claim").
- **Content surface treated as `high` risk** regardless of the portfolio's `medium` label.
- **No telemetry / no PII** — outcome measurement is delegated to partners as aggregate/anonymous.
- **Currency windows** on every claim with an automated staleness fail-safe.

---

## Data, licensing & compliance

> **THIS SECTION IS BINDING AND LEADS THE PLAN.** It encodes the Hee-Lee Oss **cancer-track guardrails**.
> Any conflict between this section and a convenience elsewhere is resolved in favor of this section.

**Cancer-track guardrails (binding, non-negotiable):**
1. **Open-access / aggregate / de-identified data ONLY.** Controlled-access (dbGaP, EGA, individual-
   level biobanks) and **any identifiable, patient-level data are OUT OF SCOPE.** Genomic datasets
   (TCGA/CPTAC/COSMIC/OncoKB) are **out of scope** for this content project; only **aggregate**
   cancer statistics may be cited for context.
2. **Per-source license verification before any reuse.** Every source is vetted and recorded
   (license + legal status + permitted reuse) before a single claim is drawn from it. *(Cancer-track
   note: COSMIC/OncoKB are non-commercial and open TCGA/CPTAC imaging is open — not used here, but the
   same verify-before-use discipline applies to every source.)*
3. **No medical advice.** All output is **education-only**, carries a persistent **"not medical
   advice"** label, and directs people to a clinician / local authority. Patient/public-facing content
   is **`high` risk-tier** and ships only after **oncologist/preventive-medicine + relevant-specialist
   and patient-advocate review** (recorded sign-off).
4. **Provenance on every assertion.** No claim is published without `sourceId(s)`, citation, retrieval
   date, source license, `lastVerified`, and `validUntil`.

**Source inventory + license stance (conservative).**

| Source class | Examples | License / status | Permitted use here |
|---|---|---|---|
| **U.S. federal works** | Surgeon General reports; CDC (tobacco, HPV/ACIP, skin cancer); NCI (PDQ, tobacco-control & HPV pages); USPSTF recommendations; SEER, CDC USCS/WONDER (aggregate stats) | **Public domain** (17 U.S.C. §105) — *but* may embed third-party copyrighted images/figures | **Primary basis for reusable prose** + aggregate stats. Attribute; do **not** imply endorsement; exclude embedded 3rd-party copyrighted media unless separately cleared |
| **WHO / IARC** | WHO position papers (HPV vaccine), WHO INTERSUN/UV, IARC Monographs (tobacco, UV, HPV), GLOBOCAN / Global Cancer Observatory (aggregate) | Typically **CC BY-NC-SA 3.0 IGO** (non-commercial, share-alike) | **facts-only / cite-only.** Extract **non-copyrightable facts** and **cite**; **never reproduce their text** into the CC-BY output (NC + SA are incompatible with CC-BY-4.0). Short attributed quotation only if strictly necessary and clearly fair-dealing — default is paraphrase-of-fact + citation |
| **Professional societies / commercial** | American Cancer Society (ACS), American Academy of Dermatology (AAD), Mayo Clinic, etc. | **All rights reserved** (copyrighted) | **cite-only** for corroboration; **no text reuse**. Prefer not to depend on these for substance |
| **Aggregate statistics** | SEER, CDC USCS/WONDER (PD); GLOBOCAN/IARC GCO (IGO terms) | PD (US) / IGO terms (IARC) | Cite aggregate figures for context with retrieval date + version; **no patient-level data** |

**The headline gate — license contamination.** Because the output is **CC-BY-4.0**, the project
**must not** absorb **NC** (non-commercial) or **SA** (share-alike) text from WHO/IARC, nor any all-
rights-reserved society text. Mitigation, enforced by a **CI license-compatibility linter** + human
review:
- Reusable **prose** derives from **public-domain federal** sources.
- WHO/IARC/society sources are flagged `facts-only` or `cite-only`; the linter **fails the build** if a
  claim derived from an NC/SA/ARR source is marked as reused text rather than extracted-fact-with-
  citation.
- **Facts are not copyrightable**; the *expression* is. Authors restate facts in original plain
  language and cite the authority — this is both a clarity and a licensing requirement.

**Attribution & endorsement.** All sources are cited (publisher, title, URL, retrieval date, version/
date). Use of U.S. government material **must not** imply official endorsement of this project; an
explicit "derived from public sources; not affiliated with or endorsed by [agency]" note is included.

**Privacy / PII.** The product **collects no personal data** — no accounts, no telemetry, no analytics
that identify individuals. Any beneficiary-outcome measurement is **delegated to the partner** and must
be **aggregate and de-identified** (§14). Reviewer identities appear only by professional consent.

**Provenance record (per assertion).** `sourceId(s)`, exact citation, retrieval date, source license,
`lastVerified`, `validUntil`, and a `consensusNote` (whether the claim is settled consensus vs.
qualified). Stored in the JSON sidecar and enforced by CI.

---

## Quality, review & risk gates

**Risk tier.** The portfolio lists `prevention-info-open` at **medium**, but **all public-facing
content is health information and is treated as `high` risk-tier**: it requires **credentialed expert
sign-off before publication**. Platform/tooling/schema tasks (no health claims) are `low`–`medium`.

**Required review before a deed is "done":**
- **Automated gates (CI, must be green):** license-compatibility lint (no NC/SA/ARR text reuse),
  citation-coverage (100% — no uncited claim), link-check (no dead/changed authority links),
  staleness/currency (no claim past `validUntil`), readability (FK grade ≤ 8), accessibility (WCAG
  2.2 AA).
- **Human gates (recorded sign-off, must pass):** **credentialed expert** (preventive-medicine /
  oncology physician + the vertical specialist — e.g., dermatology for UV) **and** **patient advocate**
  approve accuracy, safety, framing, and clarity. For **HPV**, an explicit **vaccine-confidence /
  non-hesitancy framing check** is part of review. **No content publishes without both human sign-offs.**

**Definition of Shipped (project level):** a real **distribution partner** puts the reviewed, license-
clean, accessible content in front of a **real audience**, and **≥ 1 beneficiary-outcome signal**
(comprehension gain, referral/uptake, or behavior-change indicator) is recorded **aggregate/anonymous**
— with content expert- and advocate-signed-off, provenance complete, and CI gates green. *(Gated on a
secured partner — TO BE SECURED.)*

---

## Roadmap & milestones

Phased M0..M6; each phase has a goal and measurable **exit criteria**. M0 is a thin compliance
foundation/cold-start; later phases scale. The pilot vertical is **UV/sun** (lowest controversy,
strong public-domain source base) to prove the pipeline before tobacco and HPV.

- **M0 — Compliance foundation & cold-start.** *Goal:* make it impossible to ship a non-compliant
  claim. *Exit:* source/claim/review **schema** + content model merged; **license-compatibility,
  citation-coverage, link-check, staleness, readability, a11y** gates running in CI; **editorial /
  "not medical advice" + review-gate policy spec** written; repo + TS/ESM + CI skeleton green;
  **pilot vertical (UV) + partner-profile selection** recorded (or shortlisted with a fixed
  decision date).
- **M1 — Evidence base (UV pilot).** *Goal:* a license-verified, provenanced evidence base for UV.
  *Exit:* every UV source vetted + recorded (license + reuse flag + provenance); provenanced UV claim
  set extracted (facts-only-safe for WHO/IARC); license linter passes on the claim set.
- **M2 — Author + review UV (expert-gated).** *Goal:* the first published, signed-off vertical.
  *Exit:* UV explainers authored at reading-level target with 100% citation coverage; **expert +
  advocate sign-off recorded**; WCAG 2.2 AA + readability gates pass; "not medical advice" framing in
  place. **Gated on a secured credentialed expert.**
- **M3 — Expand to tobacco + HPV.** *Goal:* all three verticals authored + reviewed. *Exit:* tobacco
  and HPV sources vetted, claims extracted, explainers authored + **expert + advocate signed-off**
  (HPV incl. vaccine-confidence framing check); all CI gates green.
- **M4 — Eval, i18n & hardening.** *Goal:* prove quality bars + reach beyond English. *Exit:* eval
  reports 100% citation coverage, source-faithfulness pass, readability target met, 0 stale claims;
  translation pipeline + **≥ 1 bilingually-reviewed** localization shipped.
- **M5 — Partner adoption & handoff (the deed).** *Goal:* real distribution to a real audience.
  *Exit:* partner + steward secured (`verifiedNeed` flips true); content distributed; **≥ 1 aggregate/
  anonymous beneficiary-outcome signal recorded**. **Gated on a secured partner.**
- **M6 — Sustain & scale (post-delivery).** *Goal:* keep it accurate over time. *Exit:* re-
  verification cadence (guidance-change re-check + re-sign-off) + link/staleness monitoring +
  maintenance rotation in place; documented, expert-gated process for adding a vertical/language.

**Sequencing & dependencies.** M0 gates everything. M1→M2 is the UV vertical slice that proves the
pipeline before M3 scales it. M2+ is **blocked** until a credentialed expert is secured (decision
rule, executive summary). M5 is **blocked** until a distribution partner is secured.

---

## Work breakdown

The itemized, schema-mapped backlog lives in **`TASKS.md`** — ~20 tasks across M0–M6, each mapped to
the Hee-Lee Oss Task JSON schema, with per-milestone task tables, acceptance criteria for the key tasks, a
Definition of Done per milestone, a backlog of future verticals/languages, and a complete schema-valid
example Task JSON for the first M0 task. Highlights: M0 stands up the **compliance/CI/schema/policy**
foundation; M1–M3 build the **license-verified, expert-reviewed** content vertical-by-vertical; M4
adds **eval + i18n**; M5 is the **partner handoff (the deed)**; M6 **sustains**.

---

## Governance, roles & stakeholders

- **Maintainer (Owner):** TBD — owns the repo, schema, CI gates, and license discipline; final
  merge authority on platform/tooling.
- **Content editor / lead author:** TBD — owns plain-language authoring and the claim/provenance map.
- **Credentialed expert reviewer(s):** **TO BE SECURED** — a preventive-medicine/oncology physician
  plus the vertical specialist (e.g., **dermatologist** for UV); **mandatory `high`-tier sign-off**
  before any content publishes.
- **Patient-advocate reviewer:** **TO BE SECURED** — reviews framing, clarity, dignity, and
  usefulness from the beneficiary's perspective; co-signs every public-facing piece.
- **License/compliance reviewer:** Maintainer (+ a second reviewer on the license-linter rules);
  responsible for the NC/SA contamination gate.
- **Distribution partner / requestor:** **TO BE SECURED** — FQHC / library system / advocacy org /
  public-health dept that distributes the content to a real audience.
- **Steward (last-mile owner):** **TO BE SECURED** — owns the actual handoff to beneficiaries and the
  outcome record (the deed).
- **Bilingual reviewer(s):** **TO BE SECURED** — per language, for translation fidelity.
- **Governance/board:** ratifies risk-tier handling and any edge-case decisions per
  `docs/good-deed-definition.md`.

Reviewer rotation and the signoff ledger are defined in M0 (review-gate spec) and operated from M2.

---

## Dependencies & integrations

- **Authoritative sources** (read-only, cited): Surgeon General, CDC, NCI/PDQ, USPSTF, WHO, IARC
  Monographs; aggregate stats from SEER, CDC USCS/WONDER, GLOBOCAN/IARC GCO. *(External; subject to
  per-source license verification.)*
- **Credentialed reviewers + patient advocate** — **TO BE SECURED** (hard dependency for M2+).
- **Distribution partner + steward** — **TO BE SECURED** (hard dependency for M5).
- **Hee-Lee Oss pieces:** Task schema (`packages/schema`), CLAUDE.md work rules, good-deed definition + risk
  tiers, governance/proposals, the registry. Reuses Hee-Lee Oss CI/governance conventions.
- **Tooling:** pnpm/TS/ESM toolchain; a readability scorer (Flesch–Kincaid), link-checker, JSON-Schema
  validator, and the custom license-compatibility/citation-coverage/staleness linters (built in M0).
- **Translation:** community/bilingual reviewers + the i18n pipeline (M4); no machine-only translation
  ships without bilingual expert review.

---

## Risks & mitigations

| Risk | Likelihood | Impact | Mitigation | Owner |
|---|---|---|---|---|
| **License contamination** (NC/SA WHO/IARC or ARR society text in CC-BY output) | Medium | High | Public-domain-first sourcing; `facts-only`/`cite-only` flags; **CI license-compatibility linter fails the build**; human license review | Maintainer / License reviewer |
| **Inaccurate or over-claimed health information** | Medium | High | 100% citation coverage; causation-scope constrained to source; **credentialed expert + advocate sign-off** before publish; eval source-faithfulness check | Expert reviewer |
| **Guidance drift / staleness** (e.g., HPV age/dosing, screening intervals change) | High | High | `validUntil` on every claim; **CI staleness gate** flags/withholds; M6 re-verification cadence + re-sign-off | Maintainer / Expert |
| **"Medical advice" creep** (personalized/triage framing) | Medium | High | Hard non-goals; persistent "not medical advice" + "see a clinician"; review checklist rejects personalized recommendations | Expert / Editor |
| **HPV content weaponized for hesitancy** (or perceived as anti-vax) | Medium | High | Evidence-consensus framing only; explicit **vaccine-confidence framing check** in review; name-and-correct misconceptions with sources; no "both-sides" on settled science | Expert / Advocate |
| **No credentialed expert secured** | Medium | High | Dated outreach (expert by 2026-10-31); **decision rule:** hold at M1, do not author `high`-tier content without an expert | Maintainer |
| **No distribution partner secured** | Medium | High | Dated outreach (partner by 2027-01-31); **pivot** (donate to OER/health-literacy library) or **mothball** by ~2027-03-31 — recorded in governance | Maintainer / Steward |
| **Translation introduces errors** | Medium | High | No translation ships without **bilingual expert review**; source-faithfulness re-checked per language | Bilingual reviewer |
| **Accessibility/readability shortfall** (audience can't use it) | Medium | Medium | WCAG 2.2 AA + FK ≤ 8 as **CI gates**; plain-language checklist; advocate review | Maintainer / Editor |
| **Scope creep into screening/treatment/other carcinogens** | Medium | Medium | Explicit non-goals; backlog gating; new verticals require their own source-vetting + expert sign-off | Maintainer |
| **Authority source link rot / silent revision** | High | Medium | Link-check in CI; archived snapshots + retrieval dates; staleness cadence | Maintainer |
| **Implied government endorsement** | Low | Medium | Explicit "not affiliated/endorsed" notice; attribution rules in §7 | Maintainer |
| **Content collects PII inadvertently** (feedback/analytics) | Low | High | No accounts/telemetry; outcome measurement delegated to partner as aggregate/anonymous | Maintainer |

---

## Security & privacy

- **Threat surface.** Static content + a build toolchain; **no server, no accounts, no user data**, so
  the classic data-breach surface is near-zero. Principal risks are **content integrity** (a malicious
  edit injecting wrong/harmful health claims or a bad source link), **supply-chain** (source URLs /
  build dependencies), and **misappropriation** (the open content quoted out of context to support
  misinformation).
- **Content-integrity controls.** All changes via reviewed PRs; the expert + advocate sign-off gate and
  CI citation/license/staleness gates make a harmful claim hard to land; provenance + retrieval dates
  make every claim auditable; signed commits (DCO, `git commit -s`).
- **Secrets handling.** Per CLAUDE.md, **never** write secrets/tokens/keys into logs, sidecars, or
  committed files. The pipeline needs none for the donated lane.
- **PII / privacy.** **No PII is collected.** No analytics that identify users. Reviewer identities are
  professional and consented. Any partner-side outcome measurement must be **aggregate and de-
  identified** and must not flow back into the repo as identifiable data.
- **Abuse/misuse prevention.** Clear "not medical advice" framing; refusal to host personalized/triage
  features; HPV vaccine-confidence framing guard; an explicit license + attribution notice that the
  content may be reused but **not** misrepresented as official agency guidance. Misuse for harm (anti-
  vax repackaging) is mitigated by framing + sourcing, and flagged per Hee-Lee Oss refusal guardrails.
- **Out-of-bounds data.** Hard prohibition on ingesting controlled-access, patient-level, identifiable,
  or genomic data — enforced by scope and review.

---

## Sustainability & maintenance

- **Who maintains.** A named **maintenance rotation** (M6) owns CI gates, link/staleness monitoring,
  and the source registry. The **credentialed expert + advocate** remain on call for the **re-
  verification cadence** (re-check content against current authority guidance on a defined interval —
  e.g., every 6–12 months and on any known major guidance change — and **re-sign-off**).
- **How outcomes are tracked.** Beneficiary outcomes (metric #7) are tracked **with the partner**, as
  aggregate/anonymous comprehension or referral/uptake signals, recorded in the governance/outcomes
  log — not as repo telemetry.
- **Staleness as a first-class state.** Claims past `validUntil` are auto-flagged/withheld until re-
  verified; the site shows each piece's `lastReviewed` date. Stale > fixed grace period → content is
  withheld rather than served as current.
- **Expansion.** Adding a vertical (alcohol, radon, etc.) or a language follows the **same gated
  process**: source-vetting → provenanced claims → authoring → expert + advocate (or bilingual) sign-
  off. No shortcut path exists.

---

## Open questions

1. **Pilot vertical confirmation.** UV/sun is proposed first (lowest controversy, strong PD source
   base). Confirm vs. tobacco (largest impact) — *decision by 2026-08-31*.
2. **Partner profile priority.** FQHC vs. library system vs. advocacy org vs. public-health dept — which
   yields the fastest real audience + a willing steward and outcome measurement?
3. **Reviewer sourcing.** Where do the credentialed expert(s) + patient advocate come from (academic
   preventive-medicine program? advocacy org's medical board? professional society volunteers?).
4. **HPV framing depth.** How far to go in *naming and correcting* specific misconceptions vs. simply
   stating the evidence — reviewed for both accuracy and not amplifying the myth.
5. **Vaping/e-cigarettes.** How much to cover given evolving and sometimes contested authority guidance
   — scope to what CDC/SG explicitly state, flagged with currency windows.
6. **First translation language.** Driven by partner audience need (e.g., Spanish for many U.S. FQHCs).
7. **Output license confirmation.** CC-BY-4.0 assumed for content; confirm no partner requires a
   different open license, and confirm code is MIT.
8. **Beneficiary-outcome instrument.** What lightweight, anonymous pre/post comprehension or referral
   instrument can the partner realistically run?

---

## References

- `C:\code\hee-lee-oss\CLAUDE.md` — Hee-Lee Oss work rules, lanes, quality bar, refusal guardrails.
- `C:\code\hee-lee-oss\docs\good-deed-definition.md` — the 5 criteria + risk tiers.
- `C:\code\hee-lee-oss\packages\schema\src\schemas.ts` — the Task JSON schema (TASKS.md maps to it).
- `C:\code\hee-lee-oss\planning\ROADMAP.md` — portfolio + **Track 8 cancer-track binding guardrails**.
- Authoritative source families (to be per-source license-verified in M1/M3): U.S. Surgeon General
  reports; CDC (tobacco, HPV/ACIP, skin cancer); NCI / PDQ; USPSTF recommendations; WHO position
  papers + INTERSUN/UV; IARC Monographs (tobacco, UV, HPV); aggregate statistics from SEER, CDC
  USCS/WONDER, and GLOBOCAN / IARC Global Cancer Observatory.
- Output licenses: code **MIT**; content/data **CC-BY-4.0**. WHO/IARC reuse stance: **CC BY-NC-SA
  3.0 IGO → facts-only/cite-only** (see §7).

---

## Appendix A — Improvements applied

The following 25 specific improvements were identified during drafting and have been **applied** to
this plan (and to `TASKS.md`). Each is concrete and reflected in the text above.

1. **Risk-tier override made explicit.** Stated that although the portfolio lists the project
   `medium`, all public-facing content is treated as **`high`** with mandatory expert sign-off (§ Exec,
   §8). Reflected in every content task's `riskTier: high` in TASKS.md.
2. **NC/SA license-contamination gate elevated to the headline.** §7 leads with the WHO/IARC
   `CC BY-NC-SA 3.0 IGO` vs. CC-BY-4.0 incompatibility and the public-domain-first resolution, enforced
   by a **CI license-compatibility linter** (task `ci-004`).
3. **Per-source `reuse` flag added** (`text | facts-only | cite-only`) to the Source model so the linter
   can mechanically block NC/SA/ARR text reuse (§6, §7).
4. **Provenance fields fully specified** per assertion (`sourceId, citation, retrievalDate, license,
   lastVerified, validUntil, consensusNote`) — satisfying the "provenance on every assertion" guardrail
   (§6, §7).
5. **Staleness/currency made a first-class, automated state** with `validUntil` + a CI staleness gate +
   M6 re-verification cadence — addressing guidance drift (HPV dosing, screening intervals) (§6, §9,
   §15, Risks).
6. **Pilot vertical chosen as UV** (lowest controversy, strong PD base) to de-risk the pipeline before
   tobacco/HPV (§9; M1–M2 in TASKS).
7. **HPV vaccine-confidence framing check** added as an explicit review-gate item, plus a non-goal
   against vaccine-hesitant "both-sides" framing (§3, §8, Risks, task `hpv-review-014`).
8. **Outcome metrics rewritten to be beneficiary-centric** (uptake/referral/comprehension), with raw
   page views explicitly rejected (§4).
9. **No-PII / no-telemetry stance** made explicit; outcome measurement delegated to partners as
   aggregate/anonymous (§4 note, §7, §14).
10. **Dated partner-acquisition plan + build-vs-mothball/pivot decision rule** added so the project
    never ships unreviewed/unwanted health content to no one (§ Exec, §2).
11. **`verifiedNeed: false` + `requestor: TO BE SECURED`** applied honestly to all delivery-dependent
    tasks (§2, TASKS).
12. **Reading-level target quantified** (Flesch–Kincaid grade ≤ 8, aim 6–8) and made a CI gate (§3,
    §4, §6, §8).
13. **Accessibility target set** (WCAG 2.2 AA) as a CI + manual gate and a success metric (§4, §6, §8).
14. **Aggregate-only statistics clarified** (SEER/CDC USCS/GLOBOCAN for context); genomic/patient-level
    data hard-excluded (§3, §5, §7).
15. **Government-endorsement disclaimer** required (use of federal PD material must not imply endorsement)
    (§7, Risks).
16. **Embedded third-party media caveat** added — federal PD pages can contain copyrighted figures that
    must be excluded unless separately cleared (§7).
17. **Causation-scope constraint** on claims (don't over-claim beyond what the source states) added to
    the extraction stage and eval (§6, Risks, eval task).
18. **Vertical-specialist reviewers named** (e.g., dermatologist for UV) beyond a generic oncologist
    (§ Exec, §8, §11).
19. **Link-rot / silent-revision risk** mitigated with CI link-check + archived snapshots + retrieval
    dates (§12, Risks, `ci-004`).
20. **Definition of Shipped** written at the project level (real partner + real audience + recorded
    aggregate outcome), distinct from "merged" (§8).
21. **Eval task** added (M4) asserting 100% citation coverage, source-faithfulness, readability, and
    currency as a measurable go/no-go (§9, task `eval-015`).
22. **Translation gated on bilingual expert review** (no machine-only translation ships) (§3, §12, §15,
    task `i18n-016`).
23. **Scope-creep guard** — explicit non-goals against screening/treatment/personalized risk and a
    backlog (alcohol/radon/diet/etc.) requiring its own gated process (§3, §5, §15).
24. **Cold-start vertical slice** structured M0→M1→M2 (compliance → UV evidence base → UV authored +
    reviewed) so the pipeline is proven on one vertical before scaling (§9, TASKS).
25. **Decision-rule dates wired into M2 and M5 gates** in TASKS (expert-by-date gates content; partner-
    by-date gates the deed), so the schedule enforces the honesty stance, not just prose (§9, TASKS).

---

## Review sign-off

**Reviewer:** Drafting engineer/TPM (self-review pass) · **Date:** 2026-06-28 · **Scope:** completeness
against the 17-section spec, correctness against Hee-Lee Oss rules + cancer-track guardrails, schema-validity
of TASKS.md.

**Completeness check.** All 17 required H2 sections present and in spec order (Executive summary →
References), plus Appendix A and this sign-off. Data/licensing & compliance (§7) leads with the binding
cancer-track guardrails as instructed and is the most detailed section. TASKS.md present with schema
mapping, per-milestone tables, key-task acceptance criteria, per-milestone Definition of Done, backlog,
and a complete schema-valid example Task JSON.

**Correctness check + fixes applied during review.**
- Verified every content task carries `riskTier: high` and dual human sign-off (expert + advocate);
  platform/schema tasks correctly `low`/`medium`. *(Confirmed consistent across PLAN §8 and TASKS.)*
- Verified the license stance is conservative: public-domain-first prose; WHO/IARC **facts-only/cite-
  only**; no NC/SA/ARR text in CC-BY output; enforced in CI. *(Confirmed §7 + task `ci-004`.)*
- Verified `verifiedNeed: false` and `TO BE SECURED` are applied honestly to all delivery-dependent
  roles/tasks; no partner/need invented. *(Confirmed §2, §11, TASKS.)*
- Verified the example Task JSON validates against `packages/schema/src/schemas.ts`: all 16 required
  fields present, enums correct (`type`, `lane`, `priority`, `riskTier`, `deliverable`, `tokenEstimate`,
  `status`), `acceptanceCriteria` non-empty, `output` non-empty, no `additionalProperties`; donated lane
  so no `fundedBudgetUsd` required. *(Confirmed.)*
- Fixed during review: ensured the staleness/currency gate and the `validUntil` field appear
  consistently across §6, §7, §9, §15, and the eval/ops tasks (initial draft mentioned currency only in
  Risks).
- Fixed during review: added the explicit "no genomic/patient-level data" exclusion to both §5 and §7
  (initially only in §3) so the guardrail is unambiguous in the binding section.

**Outstanding items requiring a human decision (surfaced, not resolved):** secure credentialed
expert(s) + patient advocate (gates M2); secure a distribution partner + steward (gates M5); confirm
pilot vertical (UV vs. tobacco) and first translation language; confirm CC-BY-4.0 output license with
the eventual partner. These are tracked in §16 (Open questions) and as `TO BE SECURED` in TASKS.

**Verdict:** Plan is internally consistent, compliant with CLAUDE.md and the cancer-track guardrails,
and ready for maintainer review. Status remains **Draft v0.1.0** pending the human decisions above.
</content>
</invoke>
