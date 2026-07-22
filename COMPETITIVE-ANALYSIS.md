# Competitive + Improvement Analysis — `prevention-info-open`

Scope: plain-language, primary-source-cited cancer-PREVENTION explainers on tobacco, HPV, and UV/sun,
built only from authoritative public-health sources, openly licensed (CC-BY-4.0 content), with
per-assertion provenance, a persistent "not medical advice" stance, and credentialed expert +
patient-advocate sign-off. Cancer-track guardrails apply: vetted/aggregate sources only, evidence-based
only, no medical advice, expert review on health-guidance content, provenance on every claim.

---

## 1. Correctness & completeness review of PLAN.md

The plan is unusually rigorous: it correctly elevates the project to `high` risk-tier (overriding the
portfolio's `medium`), leads with a binding licensing/compliance section, makes provenance a CI gate
(100% citation coverage), gates on credentialed expert + advocate sign-off, sets a readability target
(FK grade ≤ 8), bakes in currency windows (`validUntil`) with a staleness gate, and honestly marks all
delivery-dependent work `TO BE SECURED` with a dated build-vs-mothball/pivot decision rule. These are
the right instincts. The findings below are refinements, plus two material gaps.

**Source authority + currency.** Source families chosen (Surgeon General, CDC, NCI/PDQ, USPSTF, WHO,
IARC, SEER/USCS/GLOBOCAN) are the correct authoritative set. Currency handling is structurally sound but
the plan names guidance-drift only generically ("HPV age/dosing, screening intervals"). It should anchor
to the *specific, live* changes that will date content fastest:
- **WHO 2022 single-dose HPV schedule** (off-label single dose, ages 9–20) — a major, recent shift
  ([WHO, Dec 2022](https://www.who.int/news/item/20-12-2022-WHO-updates-recommendations-on-HPV-vaccination-schedule)).
- **Gender-neutral HPV vaccination** — ACIP recommends routine vaccination for *all* genders (boys and
  girls, 11–12; catch-up to 26; shared decision 27–45)
  ([CDC/ACIP harmonization](https://www.cdc.gov/acip/evidence-to-recommendations/HPV-harmonization-etr.html)).
  This is a **correctness risk**: the European Code Against Cancer 4th ed. (2014) still phrases HPV
  vaccination as "for girls," and many third-party reproductions copy that framing. The plan's HPV
  vertical must use gender-neutral language and not inherit the dated "girls only" model.
- **USPSTF behavioral-counseling** recommendations (skin-cancer/UV; tobacco) are versioned and should be
  pinned with retrieval dates.

**HPV accuracy + countering hesitancy without overclaiming.** The plan's stance — evidence-consensus
only, explicit vaccine-confidence framing check, "name and correct misconceptions with sources," no
"both-sides" on settled science — is well-judged and matches inoculation/prebunking best practice. Two
guardrails to add: (a) a **precise efficacy claim ceiling** — CDC's defensible phrasing is the vaccine
"can prevent over 90% of cancers caused by HPV"; the plan should template the *exact* sourced figure and
forbid rounding to "prevents cervical cancer" or "100%"; (b) Open Question #4 (how far to go in naming
myths) is correctly flagged but should resolve toward **prebunking with the myth de-emphasized** (state
the fact first, name the misconception second, never lead with or repeat the myth as a headline).

**Evidence-grading for prevention claims (the biggest substantive gap).** The plan has `consensusNote`
and `causationScope` fields but **no formal, controlled evidence-strength vocabulary**. Every serious
competitor uses one: IARC Monographs (Group 1 / 2A / 2B), WCRF/AICR ("strong–convincing,"
"strong–probable," "limited–suggestive"), USPSTF (A–D, I). Free-text consensus notes invite drift and
overclaiming ("this prevents cancer" vs. "reduces risk of"). Recommendation: adopt a closed enum
(e.g., `evidenceStrength: established | probable | limited | insufficient`) mapped to the source's own
grade, and a `riskLanguage` constraint that forbids deterministic verbs ("prevents," "causes you to")
where the source says "reduces risk." This should be a CI lint, not just review judgment.

**The not-advice boundary.** Strong: persistent "not medical advice," hard non-goals against symptom
checkers / personalized risk / "should I get screened?" recommenders, no dosing. One addition: an
explicit **"points to, not substitutes for" pattern** — every actionable statement should end at
"talk to your clinician / call your quit-line / see your local program," never at an imperative the
reader executes unsupervised.

**Equity/access framing.** Good: deliberate priority on low-health-literacy and underserved audiences,
FQHC/library/advocacy partner profiles, multilingual. Missing: **risk-communication numeracy** — absolute
vs. relative risk, natural frequencies over percentages — which is itself an overclaiming/equity trap
(relative-risk statements mislead low-numeracy readers). Add a numeracy rule to the plain-language spec.

**Reading level.** FK grade ≤ 8 is a reasonable bar but **FK alone is a weak proxy** (it scores sentence
length and syllables, not comprehension). Add a second measure (SMOG or Gunning-Fog) and, where a partner
exists, a teach-back / cloze comprehension check (ties to metric #7). The plan already promises content
"measurably clearer than the source" — operationalize that as a delta, not just an absolute threshold.

**Multilingual.** Strong: no machine-only translation ships; bilingual expert sign-off gates each
language. One licensing nuance to capture (see §1 licensing): **WHO-derived translations** carry a
mandatory WHO disclaimer ("This translation was not created by WHO…") under CC BY-NC-SA 3.0 IGO — but
since the plan keeps WHO as facts-only, this only bites if any WHO text is ever adapted.

**Licensing correctness (one nuance to fix).** The plan states WHO/IARC `CC BY-NC-SA 3.0 IGO` is
"incompatible with CC-BY-4.0" and therefore facts-only/cite-only. The *conclusion* is correct for a
uniformly CC-BY output, but the *framing slightly overstates*: CC BY-NC-SA 3.0 IGO **does permit
non-commercial adaptation and translation** under the same/similar license
([WHO copyright policy](https://www.who.int/about/policies/publishing/copyright)). So WHO text is reusable
— just not under CC-BY. The plan should say so explicitly and record the **deliberate trade-off** (it
forgoes WHO/IARC prose reuse to keep a single permissive, commercially-reusable CC-BY license) rather than
implying WHO text is categorically unusable. This matters because the strongest *model* competitor (the
European Code Against Cancer) is an **IARC product** likely under IGO terms — see §3.

**Review-process completeness.** Dual human sign-off + recorded ledger + reviewer rotation is excellent.
Two additions: (a) a **conflict-of-interest disclosure** for reviewers (esp. relevant given tobacco/
tanning/vaccine-adjacent industries); (b) a **re-sign-off trigger list** tied to the specific currency
events above, so a WHO/ACIP/USPSTF change mechanically forces re-review, not just a calendar cadence.

**Minor:** "Roughly a large share of cancer cases are attributable to modifiable exposures" (Exec
summary) is itself an unsourced quantitative-ish claim in a plan that demands sourcing — bind it to a
specific figure (e.g., CRUK's UK estimate or the CDC/NCI attributable-fraction language) or soften it.

---

## 2. Competitive landscape

**NCI — Cancer Prevention (incl. HPV and tobacco).** Authoritative, US-federal, **public domain**
(17 U.S.C. §105), deep PDQ patient/health-professional dual versions.
[Prevention overview](https://www.cancer.gov/about-cancer/causes-prevention/patient-prevention-overview-pdq),
[HPV and cancer](https://www.cancer.gov/about-cancer/causes-prevention/risk/infectious-agents/hpv-and-cancer),
[fact sheets](https://www.cancer.gov/publications/fact-sheets).
*Strengths:* unimpeachable authority; freely reusable; dual reading levels. *Weaknesses:* fragmented
across many pages/PDFs; reading level often above average adult; not packaged as ready-to-distribute
plain-language leaflets; limited non-English depth; no machine-readable per-claim provenance.

**CDC — Cancer Prevention / HPV / Skin Cancer.** Public domain; strong **ready-to-print** clinic
materials and **Spanish** fact sheets; VIS in many languages.
[HPV educational resources](https://www.cdc.gov/hpv/hcp/educational-resources/index.html),
[HPV VIS](https://www.cdc.gov/vaccines/hcp/current-vis/hpv.html).
*Strengths:* reusable; clinician-distributable; multilingual VIS; trusted by Hispanic parents (47.8%
cite CDC). *Weaknesses:* provider-channeled rather than direct-to-public plain-language explainers;
scattered; no openly-structured corpus; coverage of contested areas (vaping) cautious/uneven.

**WHO / IARC — incl. European Code Against Cancer (the model).** The **European Code Against Cancer**
(4th ed., "12 ways") is the gold standard for *public-facing, evidence-graded* prevention messaging.
[cancer-code-europe.iarc.who.int](https://cancer-code-europe.iarc.who.int/),
[IARC 4th edition](https://www.iarc.who.int/grouppublication/european-code-against-cancer-4th-edition-12-ways-to-reduce-your-cancer-risk/).
WHO 2022 single-dose HPV schedule shows currency cadence.
*Strengths:* globally authoritative; evidence-graded; multilingual; explicitly consumer-facing.
*Weaknesses:* **CC BY-NC-SA 3.0 IGO** (non-commercial, share-alike) blocks commercial/CC-BY reuse;
4th-ed. HPV framing ("girls") is dated vs. gender-neutral consensus; long-form/PDF, not granularly
machine-readable; revision cadence is slow (4th ed. dates to 2014).

**WCRF / AICR — Diet, Nutrition, Physical Activity and Cancer.** Best-in-class **formal evidence
grading** ("strong–convincing/probable," "limited–suggestive") and a standardized scoring system.
[AICR recommendations](https://www.aicr.org/), [WCRF research](https://www.wcrf.org/).
*Strengths:* rigorous evidence-strength taxonomy; periodic CUP updates. *Weaknesses:* **out of this
project's v1 scope** (diet/weight/activity, not tobacco/HPV/UV); copyrighted; technical register, not
plain-language; not a tobacco/HPV/UV competitor but the **template for evidence grading**.

**American Cancer Society (ACS).** Comprehensive consumer-facing prevention/risk content
([cancer.org risk-prevention](https://www.cancer.org/cancer/risk-prevention.html)).
*Strengths:* readable, well-organized, trusted brand. *Weaknesses:* **all-rights-reserved / copyrighted**
(Content Usage Policy) — cite-only, no reuse; closed corpus; US-centric.

**Cancer Research UK (CRUK).** Excellent plain-language + easy-read prevention content
([CRUK causes of cancer](https://www.cancerresearchuk.org/about-cancer/causes-of-cancer),
[can cancer be prevented](https://www.cancerresearchuk.org/about-cancer/causes-of-cancer/can-cancer-be-prevented)).
*Strengths:* genuinely plain-language, easy-read leaflets, strong risk-communication. *Weaknesses:*
copyrighted; UK-centric guidance/figures; not openly licensed; limited non-English.

**Adjacent:** **MedlinePlus / NLM** (health-literacy, easy-to-read, trusted, US-gov but mixed licensing),
**Prevent Cancer Foundation** ([preventcancer.org](https://preventcancer.org/)) — advocacy, copyrighted.

**The white space:** *no incumbent offers openly-licensed (CC-BY), per-claim-provenanced,
plain-language (FK ≤ 8), multilingual, currency-windowed prevention content that partners can legally
reuse, localize, and adapt.* Authority + openness + plain-language + reusability do not co-occur anywhere.

---

## 3. Gaps we can fill

1. **License-clean reusable prose.** ACS/CRUK are copyrighted; WHO/IARC are NC/SA. NCI/CDC are public
   domain but fragmented. A **CC-BY corpus partners can legally redistribute and localize** is itself a
   public good — exactly the "license fog" pain the plan names.
2. **Plain-language at a guaranteed grade.** Authority sources skew above average reading level; we can
   guarantee FK ≤ 8 (+ second measure + comprehension delta).
3. **Per-claim machine-readable provenance + currency.** No incumbent ships structured
   claim→source→license→`validUntil` records. This makes staleness/over-claim auditable and enables
   downstream reuse (search, MCP, partner sites).
4. **Myth-resistant framing as a first-class feature.** Prebunking misinformation (tobacco/vaping,
   tanning industry, vaccine hesitancy) with sourced corrections — operationalized, reviewed, and
   de-amplifying the myth.
5. **Multilingual with expert sign-off** beyond what NCI/CRUK offer in non-English depth.
6. **European Code Against Cancer as the model, re-expressed openly.** ECAC proves the format
   (short, ranked, evidence-graded, consumer-facing) but is NC/SA and dated; we can build an
   **openly-licensed, current, US-applicable, plain-language analogue** for our three verticals,
   citing ECAC as a *fact* source and adopting its structure (not its text).

---

## 4. Differentiators to win

1. **Openly licensed + legally reusable (CC-BY-4.0) — the single strongest moat.** No authoritative
   competitor lets partners reuse, translate, and adapt prevention prose without legal risk.
2. **Receipts as product.** Per-assertion provenance, source license, retrieval date, `validUntil`, and
   evidence-strength grade — verifiable, not asserted; the trust layer incumbents lack.
3. **Guaranteed plain-language + measured comprehension gain** vs. the source it derives from.
4. **Currency as a live state.** Auto-flag/withhold stale claims; mechanical re-review on WHO/ACIP/USPSTF
   changes — vs. ECAC's multi-year cadence.
5. **Myth-resistant, vaccine-confidence-checked framing** as a reviewed, sourced feature.
6. **Compliance-and-license discipline in CI** (license-contamination linter, citation-coverage gate) —
   a reusable safety asset other Hee-Lee Oss health deeds can adopt.

---

## 5. Claude API leverage

The funded lane runs only via `packages/runner` on an Anthropic API key with a hard per-task budget cap;
none of the below removes a human gate. **Where Claude helps (always human-verified):**

1. **Plain-language synthesis from public-domain federal sources** with per-sentence binding to
   `claimId`/`sourceId`, hitting FK ≤ 8 — draft only, expert + advocate verify against source.
2. **Translation drafting + back-translation QA** to prep material for bilingual reviewers (faster, but
   no machine-only translation ships).
3. **Myth-vs-evidence / prebunking framing** generated strictly from the vetted claim set (fact-first,
   myth de-amplified), then expert/advocate-reviewed for non-amplification.
4. **Readability rewriting + numeracy normalization** (relative→absolute risk, natural frequencies).
5. **Source-faithfulness eval (LLM-as-judge)** comparing each authored claim to its cited source span —
   feeds metric #2 and the source-faithfulness gate.
6. **License-contamination detection** — flag authored prose that is suspiciously close to NC/SA/ARR
   source text (possible copied expression), supporting the CI license linter.
7. **Currency triage** — monitor authority pages and surface candidate changes (WHO/ACIP/USPSTF) for
   human re-verification.

**Where Claude must NOT decide (hard lines, enforced by gates):**
- **No medical advice / personalization / triage** — ever; structurally out of scope.
- **No evidence grade or causal claim without an explicit source grade behind it** — Claude may *propose*
  a grade from the cited source; the human assigns it. No model-invented "this prevents cancer."
- **No final source-vetting or license determination** — license/legal status is a recorded human
  decision; Claude can pre-fill, not adjudicate.
- **No anti-vax/"both-sides"/misinformation** — and no counter-messaging ships without
  vaccine-confidence-framing sign-off.
- **No fabricated citations or figures** — citation-coverage + source-faithfulness gates fail the build;
  an unsupported number never ships.
- **No publication without expert + advocate human sign-off** — Claude output is always a draft.

---

## 6. Ten concrete optimizations

1. **Adopt a controlled evidence-strength enum** (`established | probable | limited | insufficient`)
   mapped to source grades (IARC Group, WCRF, USPSTF) and lint it — close the overclaiming gap.
2. **Add a deterministic-verb / risk-language linter** ("prevents," "causes," "100%" forbidden unless the
   source states it) so "reduces risk of" is the default register.
3. **Pin HPV content to current consensus:** gender-neutral vaccination, WHO 2022 single-dose schedule,
   and the exact sourced efficacy ceiling (>90% of HPV-caused cancers) — with `validUntil`.
4. **Add a second readability measure (SMOG/Gunning-Fog) + a comprehension-gain delta** vs. source;
   don't rely on FK alone.
5. **Add a numeracy/risk-communication rule** (absolute risk + natural frequencies) to the plain-language
   spec and review checklist.
6. **State the WHO/IARC licensing trade-off explicitly** (NC/SA *is* reusable, just not under CC-BY) and
   record it as a deliberate decision; verify the European Code Against Cancer's own license before using
   it even as a structural model.
7. **Mechanical re-sign-off triggers** keyed to WHO/ACIP/USPSTF/Surgeon-General updates, not only a
   6–12 month calendar.
8. **Reviewer conflict-of-interest disclosure** in the signoff ledger (tobacco/tanning/vaccine-adjacent).
9. **Prebunking pattern spec for myths** (fact-first, myth named once, never headlined) reviewed for
   non-amplification — resolves Open Question #4.
10. **Ship a structured, queryable export** (JSON-LD / schema.org `MedicalWebPage` + claim sidecars) so
    partners and an MCP server can consume the corpus, not just read HTML.

---

## 7. Parallel & perpendicular spin-offs

**Reusable engine (the big one): a "vetted-health-info engine."** The source-registry +
license-compatibility linter + citation-coverage gate + provenance/claim schema + currency/staleness gate
+ readability/a11y gates are **domain-agnostic**. Factor them into a shared Hee-Lee Oss package so any
health/public-information deed inherits "no source, no claim; no NC/SA contamination; no stale claim;
expert-gated." This is the highest-leverage perpendicular outcome.

**MCP server.** Expose the provenanced, license-tagged claim corpus as an **MCP server** (`get_claim`,
`get_sources_for_claim`, `check_currency`, `search_prevention_topic`) so other agents/partner tools can
consume *vetted, cited, in-currency* prevention facts instead of scraping the open web — a myth-resistant,
machine-readable trust layer.

**Parallel deeds (same engine, adjacent content):**
- **screening-coverage-trends** — aggregate SEER/USCS/GLOBOCAN screening uptake; ties to HPV/cervical and
  the "screening as public-health context" the plan already cites.
- **incidence-explorers** — plain-language aggregate-incidence explainers (SEER/GCO) reusing the
  provenance + a11y stack.
- **nutrition-during-treatment** — adjacent content vertical; reuses the engine but is higher-risk
  (closer to advice) — strong candidate for the *next* gated vertical, with WCRF/AICR's evidence-grading
  taxonomy directly applicable.
- **vital-info-translations** — the bilingual-review + translation pipeline generalized into a standalone
  multilingual public-health translation deed.
- **media-literacy-curriculum** — the prebunking/myth-vs-evidence framing generalized into a
  misinformation-resilience curriculum (open, sourced, reviewed).

**Perpendicular backlog verticals** already named in the plan (alcohol, radon, hepatitis B/liver,
diet/obesity, physical activity, occupational) each become a gated content slice on the same engine —
WCRF/AICR and ECAC supply the evidence base for the diet/lifestyle ones.

---

## 8. Open questions

1. **European Code Against Cancer license** — confirm ECAC/IARC terms; even as a *structural* model,
   verify we cite facts and don't inherit NC/SA expression or the dated "girls" HPV framing.
2. **Evidence-grading taxonomy choice** — adopt WCRF-style, USPSTF-style, or a custom enum? Must map
   cleanly to all source grades and be reviewer-legible.
3. **Vaping/e-cigarettes depth** — authority guidance is evolving/contested; how tightly to scope to
   explicit CDC/Surgeon-General statements with currency windows (plan flags this; needs a bright line).
4. **Myth-handling depth** — how many misconceptions to prebunk per vertical without amplification; needs
   the review-tested pattern from optimization #9.
5. **Comprehension instrument** — what lightweight, anonymous pre/post or teach-back measure can a partner
   realistically run for metric #7?
6. **First translation language** — Spanish is the likely FQHC default; confirm against secured partner
   audience need.
7. **Structured-export schema** — JSON-LD/schema.org now (cheap, enables MCP) or defer to M6?
8. **CC-BY vs. dual-license** — would any partner want WHO/IARC-derived translations under CC BY-NC-SA?
   If so, a dual-license track could unlock WHO reuse — but complicates the "one clean license" story.
