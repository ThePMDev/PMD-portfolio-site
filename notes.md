# PMD — Open Items & Technical Debt
_Last updated: Session 10 · May 2026_

---

## Naming Convention — Locked Session 10

| Identifier | Refers to | Example |
|---|---|---|
| Phase 1 – Phase 9 | The nine PMD process phases (fixed, universal — never abbreviated P1–P9) | Phase 3 — Strategy |
| LP-### | Learning Project — internal roadmap, skill-building only | LP-001 |
| PP-### | Portfolio Project — evaluator-facing, showcased on thepmdev.com | PP-001 — Project Pivot Point |
| PP-000 | thepmdev.com portfolio site — permanently reserved | PP-000 v2 = next site iteration |
| AM-### | Acumen & Merit Revenue Project — numbered in build order | AM-001 — Project Pivot Point |
| BC-[year]-[name] | Bootcamp project — paired with PMD/AM ID where applicable | BC-2026-PivotPoint |
| [ID] v2, v3 | Evidence-driven iteration of a shipped product | PP-001 v2 |

Dual-identifier rule: when a project appears in both the PMD roadmap and the A&M revenue list, it carries both identifiers.
PP-001 / AM-001 / BC-2026-PivotPoint = Project Pivot Point.

---

## Responsive pass (after all desktop zones complete)
- [ ] Logo size 160px — reassess at mobile breakpoints
- [ ] Blockquote font-size 1.25rem — check legibility at 375px width
- [ ] sketch-prd and sketch-roadmap height calc() — check distortion on non-standard screens
- [ ] Nav spans — become anchor tags at P1 — check touch target size (WCAG 2.5.5 — 44x44px min)
- [x] All zones — tested at 375px · 768px — COMPLETE
- [ ] All zones — test at 1280px · 1440px — spot check recommended

---

## P1 — Introduce at start of PP-001 (Project Pivot Point)
- [ ] Notion — PRD documentation
- [ ] Figma — wireframing
- [ ] Jira — sprint planning and story points
- [ ] Nav spans → proper anchor href tags when pages exist
- [ ] GitHub Issues — replace NOTES.md as flag system

---

## WCAG — ongoing
- [ ] SC 2.4.5 — multiple ways to reach pages — required once About page exists
- [ ] Touch target audit at responsive pass
- [ ] Full WCAG 2.2 AA audit before site is shared with evaluators

---

## Deferred decisions
- [ ] About page — content and design TBD
- [ ] Projects page — single page or dropdown TBD
- [ ] GA4 measurement ID — replace placeholder at deploy config
- [ ] TOS / Privacy — footer placeholders — legal copy deferred
- [ ] Wireframe v4.1 PDF — generate and add to docs/current/
- [ ] Scroll chevron between zones — revisit once Zone 3 is built — assess whether affordance is needed or redundant
- [ ] PRD FR-05 amendment — thumbnail row placed in Zone 2 below fold, not above fold — document decision in next PRD version
- [ ] Zone 2 redundancy — thumbnail row previews Zone 3 content without adding depth
    — revisit at PP-001 v2 when artifact tiles link to full document views or individual pages
- [ ] Footer email — replace hello@thepmdev.com placeholder after A&M Google Workspace is live
- [ ] Zone 4 hidden at 480px — consider mobile-friendly alternative to iframe for Playbook at P1

---

## Pre-PP-001 Kickoff — Required Actions
- [ ] A&M Google Workspace — create and provision Duke@ThePMDev.com and A&M domain email
- [ ] SKILL.md v1.3 — add naming convention as locked standard, update cloud/build approach
- [ ] PMD_DECISION_LOG.md — record all Session 10 decisions before PP-001 Phase 1 begins
- [ ] Bootcamp Week 1–2 interview guide — 5–7 structured questions ready before June 1
- [ ] PP-001 Kickoff Protocol — five steps — North Star Document locked before Phase 1

---

## Session 09 — Completed ✓
- [x] Artifact #23 v1.1 — Sentiment Journey Diary — six schema corrections applied
- [x] PMD_DECISION_LOG.md v1.0 — System Decision Log — 6 categories, 19 founding entries
- [x] Artifact #24 v1.0 — Reading Tracker — 7-interval recall, 4 acquisition types
- [x] Artifact #25 v1.0 — Phase Retrospective — 7-section assessment, self-correction loop
- [x] Artifact #26 v1.0 — Portfolio Readiness Assessment — 5-gate protocol
- [x] docs/current/ — Artifacts #23–#26 and Session 09 Summary filed; prior versions to docs/archive/
- [x] PMD_Sentiment_Data.json — seeded with P0 entry
- [x] PMD_Reading_Data.json — created with schema_version 1.0, empty books array
- [x] American English — enforced from Session 09 forward
- [x] Column header word-wrap — headers sized to avoid mid-word breaks
- [x] Six system additions (Items 1–6) — ALL COMPLETE

---

## Session 10 — Completed ✓
- [x] Revenue Projects document reviewed — all 9 A&M projects analyzed and critiqued
- [x] A&M / PM Dev relationship clarified — Duke Best = sole member of both entities
- [x] Naming convention designed and locked (see table above)
- [x] A&M build order sequenced — AM-001 through AM-009
- [x] PP-001 / AM-001 / BC-2026-PivotPoint = Project Pivot Point — confirmed as first project
- [x] Bootcamp enrollment confirmed — Up Coast Leaders, June 1 – July 6, 2026
- [x] PDF styling standard locked — off-white background, dark ink, amber accent
- [x] PMD_Resume_Detail.md populated — Duke Best, Chicago IL, UVA Darden MBA, UW PM cert
- [x] Reading Tracker scope change logged — user-owned books + phase-aligned sequencing
- [x] Decision Log updated with Session 10 decisions

---

## A&M Revenue Project Build Order — Reference
| AM ID | PP ID | Project | Timing |
|---|---|---|---|
| AM-001 | PP-001 | Project Pivot Point (Resume Builder) | Now — first project |
| AM-002 | PP-002 | Project Isogram (Guessing Game) | After PP-001 ships |
| AM-003 | — | Duke of Hurl | After Isogram or parallel |
| AM-004 | — | Project Tip Jar | After UX redesign + two-sided market skills |
| AM-005 | PP-003 | The One You Keep (TOYK) | After 2 software products with paying users |
| AM-006 | PP-004 | House Fax | After discovery pass |
| AM-007 | — | Stay Sharp Academy | Requires content partner |
| AM-008 | — | Find My Voice | Reclassify as LP only — revenue model removed |
| AM-009 | — | Mission Smith | Deferred indefinitely |

---

## Asset generation — documented decisions
- Thumbnails generated via PyMuPDF (fitz) — one-time script — not committed to repo
- generate_thumbnails.py deleted after use — utility scripts do not belong in portfolio repo
- Re-generate from source PDFs if thumbnails need to be updated

## P1 — Site architecture decisions — deferred from P0 close

- [ ] Homepage purpose — project showcase vs. personal brand landing page — decide before P1 build begins
- [ ] Nav structure — "Projects" with subpages vs. expanded category-level nav links — evaluate at P1 IA phase
- [ ] About page — reconsider necessity if homepage becomes brand-focused — may remove from nav at P1
- [ ] Projects nav — evaluate category structure: Apps · Data Analysis · PMD System · Other — with JavaScript expansion for      project lists
- [ ] Index.html long-term role — profiling most recent project vs. evergreen brand page — decision required 
      before P1 content build

## Next session opening agenda — in order
- [ ] 1. Retrospective — Phases 4–7 — P0 complete
- [ ] 2. 1280px and 1440px spot check
- [ ] 3. Official P0 sign-off
- [ ] 4. P1 kickoff — begin with architecture decisions in NOTES.md

## Session 07 — P0 Sign-Off — May 2026

### Immediate actions — complete these now
- [ ] Clarity — connect Microsoft Clarity property to GA4 for combined reporting
- [ ] GA4 — verify X.com UTM appearing as twitter / social / p0-soft-launch in Acquisition report
- [ ] docs/current/ — populate with Artifacts 14, 15, 16 and Session Summary v4.4
- [ ] docs/archive/ — move PMD_Session06_Summary_Phase7_Complete_v4.2.pdf here

### Instrumentation — ongoing monitoring
- [ ] Bit.ly click count vs GA4 twitter/social sessions — verify directional alignment
- [ ] Clarity — after minimum 50 human sessions post full launch — review scroll heatmap, click heatmap, and three session recordings — use iterate trigger table in Artifact #16

### P0 v2 backlog — deferred until after P1 kickoff
- [ ] Homepage redesign — project thumbnail grid — show don't tell vision — locked in Artifact #15
- [ ] Roadmap visualization page — inverted node tree — cumulative projects, tools, skills branching outward
- [ ] Navigation build-out — nav spans to proper anchor href tags — dedicated PMD Process page
- [ ] Artifact tiles — make clickable if Clarity dead click data confirms evaluator expectation
- [ ] CTA after Zone 3 — add if Clarity confirms sessions reaching Zone 3 but not converting
- [ ] Netlify UTM redirect — replace Bit.ly with _redirects rule for thepmdev.com/twitter and thepmdev.com/linkedin
- [ ] Mobile Zone 4 — consider mobile-friendly alternative to iframe for Playbook at P0 v2
- [ ] PRD FR-05 amendment — thumbnail row placed in Zone 2 below fold, not above fold — document in next PRD version

### Deferred — pending external dependencies
- [ ] Footer email — replace hello@thepmdev.com placeholder — pending Google Workspace setup and subdomain configuration under ThePMDev.com
- [ ] TOS / Privacy — footer placeholders — pending entity and Google Workspace setup
- [ ] LinkedIn activation — add UTM-tagged URL to profile — activate only when full launch trigger met: P0 v2 complete + 3 portfolio projects live
- [ ] Wireframe v4.1 PDF — generate updated wireframe reflecting built state — add to docs/current/

### P1 — next session agenda
- [ ] P1 project roadmap discussion — ideation, sequencing, and project selection
- [ ] Classify each candidate project: learning project (internal only) or portfolio project (showcased on thepmdev.com)
- [ ] Evaluation criterion for every candidate: stretches capability without triggering the stall
- [ ] Full launch trigger reminder: P0 v2 complete + 3 portfolio-worthy projects live — 180-day hard deadline running

### Completed this session — for the record
- [x] Retrospective — Phases 4–7 — Artifact #14 — approved
- [x] Phase 8 — Launch & Marketing — Artifact #15 — approved
- [x] Phase 9 — Measure & Iterate — Artifact #16 — approved
- [x] Google Analytics 4 — Measurement ID installed in index.html — confirmed live
- [x] Microsoft Clarity — tracking script installed in index.html — collecting
- [x] X.com UTM — Bit.ly shortened URL installed at pinned profile — active
- [x] 1280px and 1440px spot check — no issues
- [x] P0 — Project 0 — Portfolio Shell — officially signed off
- [x] PMD_SKILL.md file - created