## 2026-11-14 — Development-first governance and documentation principle clarified

- **Trigger:** The project owner identified that governance activity could begin competing with actual Lifeconomist development and asked for an explicit repository-level rule preventing unnecessary interference.
- **Decision:** Adopt the development-first principle: governance operates in the background as proportionate safeguards; useful exploration, research, experimentation, analysis, and building continue without unnecessary administrative gates. Documentation preserves meaningful knowledge and consequential events rather than recording activity for its own sake.
- **Changes:** Clarified the operating principle and documentation threshold in [PROJECT-GOVERNANCE.md](PROJECT-GOVERNANCE.md), added practical application rules to [Project Records and Continuity Protocol](PROJECT-RECORDS-AND-CONTINUITY-PROTOCOL.md), and recorded decision D-020 in [DECISION-REGISTER.md](DECISION-REGISTER.md).
- **Operating boundary:** No new workstream, governance layer, mandatory checklist, or routine approval step is created. Routine work within approved scope proceeds. Records are created or updated when they have a real continuity, evidence, decision, risk, or handoff purpose.
- **Status:** Governance/documentation clarification only. No research programme, technical capability, or product implementation is claimed as completed.

## 2026-11-14 — Lifeconomist Project Governance Charter adopted

- **Trigger:** The project owner approved adoption of the Universal Project Governance Standard through a project-specific governance arrangement.
- **Repository review:** Rechecked the project overview, Current State, Research Methodology, Project Records and Continuity Protocol, Decision Register, Research Log, and repository structure before integration.
- **Finding:** Lifeconomist already had substantial governance foundations. The adoption therefore consolidates and clarifies project-wide rules rather than replacing existing operational protocols or creating parallel workstream governance systems. The review also identified and corrected a methodology opening statement that incorrectly described four workstreams despite defining A–E.
- **Changes:** Added [PROJECT-GOVERNANCE.md](PROJECT-GOVERNANCE.md) v1.0; linked it from [README.md](README.md); corrected the A–E workstream count and added Workstream E to the explicit workstream-question summary in [RESEARCH-METHODOLOGY.md](RESEARCH-METHODOLOGY.md); recorded adoption decision D-019 in [DECISION-REGISTER.md](DECISION-REGISTER.md); and updated this log and [CURRENT-STATE.md](CURRENT-STATE.md).
- **Governance design:** Established five project-information classifications and explicitly separated them from research evidence-status descriptions. Confirmed project-owner authority over material decisions while allowing routine, reversible research choices within approved scope. Defined proportional change control, assurance, risk safeguards, AI/collaborator boundaries, and an independent-understanding test for substantial handoffs.
- **Preserved boundaries:** Existing workstream methods and the Project Records and Continuity Protocol remain authoritative for their operational subjects. No new workstream was created; no research hypothesis or proposed capability was promoted to a verified result; and no existing research artifact was rewritten as part of this adoption.
- **Status:** Governance charter adopted and repository documentation integrated. This is a documentation/governance change, not evidence that research programmes, proposed architectures, or technical capabilities have been implemented or validated.
- **Next action:** Use the charter in future work. Reconcile other records only when a material status change or demonstrated inconsistency warrants it; do not launch a repository-wide rewrite solely to propagate the new wording.

## 2026-11-13 — Financial-claims accounting foundation and statistical framework identified

- **Research question:** Before estimating global financial assets and liabilities, establish what is being counted, how counterpart claims and liabilities relate, and which accounting framework can organize sectoral positions.
- **Work performed:** Created [Global Financial Assets and Liabilities — Accounting Foundations](GLOBAL-FINANCIAL-ASSETS-AND-LIABILITIES-ACCOUNTING-FOUNDATIONS.md). It explains balance-sheet stocks, counterpart claims, consolidation at institution/sector/national/global boundaries, gross versus net positions, financial versus non-financial assets, and special cases including equity, monetary gold, derivatives, custody, funds, and pensions.
- **Framework finding:** The UN Statistical Commission adopted the 2025 System of National Accounts (2025 SNA) in 2025. It is the current international national-accounts standard and retains the core SNA architecture of integrated flow accounts and opening/closing balance sheets. Adoption does not mean all national datasets have implemented it; the actual standard/vintage must be checked for each source and country.
- **Additional source discovery:** Expanded the source register with IMF Financial Soundness Indicators and their balance-sheet series, OECD Financial Accounts and Balance Sheets, and Eurostat/ECB sector accounts. IMF's November 2026 data brief states that FSI sectoral data cover 156 countries, while 60 reported some data through 2026 Q2; country, sector, indicator, and frequency coverage vary.
- **Important scope control:** The SNA is the conceptual architecture, not a single global database. MFS, FSI, OECD sector accounts, Eurostat/ECB, national accounts, BOP and IIP are complementary sources with different boundaries. No global financial total has been calculated or validated.
- **Changes integrated:** Added the framework and source findings to the accounting foundation and source register; linked the accounting foundation from the exploration map; updated Current State.
- **Next step:** Select a small, purposeful country pilot and audit exact sector-balance-sheet series, counterpart information, consolidation basis, instrument coverage, SNA implementation standard, stock-flow/revaluation links, time coverage, revisions, and data access. Nigeria can be a candidate but must not be assumed representative; use a second economy with strong reporting coverage for methodological comparison if useful.

## 2026-11-13 — Initial global financial source and measurement register created

- **Resumption:** Returned to the Global Financial System Exploration Map after establishing the project-wide Project Records and Continuity Protocol. Reviewed the map, its status and safeguards, Current State, and the original 2026-10-28 establishment entry in the Research Log.
- **Verified prior position:** The map remains a broad cross-workstream research index, not a new workstream or a completed global financial model. Its recorded next candidate action was to build a source-and-measurement register and verify real series before calculating or combining figures.
- **Work performed:** Created [Global Financial System Source and Measurement Register](GLOBAL-FINANCIAL-SYSTEM-SOURCE-AND-MEASUREMENT-REGISTER.md) as an initial discovery register. It defines the metadata required for series-level audits and inventories candidate official data collections across the IMF, BIS, World Bank, OECD, national authorities, and other source families.
- **Important distinctions preserved:** Source collection identified does not mean an individual series is audited. A source-family listing does not establish complete coverage, cross-country comparability, current availability, or permission for unrestricted reuse. Stocks, flows, sector boundaries, residence bases, instruments, units, valuations, and observation periods must be checked separately.
- **Changes integrated:** Linked the register from the Global Financial System Exploration Map and README, and recorded its existence and limitations in Current State.
- **Status:** Initial source discovery and candidate-series mapping only. No observations were downloaded or reconciled; no global total, dataset, causal relationship, or opportunity has been validated.
- **Next useful action:** Select a small, purposeful subset of candidate series and perform a series-level audit of exact identifiers, metadata, definitions, coverage, revisions, access conditions, and actual observations. Do not begin global aggregation or dashboard construction.

## 2026-11-12 — Project records and continuity protocol established

- **Trigger:** Review of whether Current State should be maintained continuously and what role the Research Log serves exposed a risk: project work can progress while a manually maintained summary remains stale.
- **Decision:** Retain Current State as a concise navigation snapshot, not as the authoritative proof of progress. Retain the Research Log as the chronological record of meaningful research events. Substantive research artifacts, the Decision Register, and Git history retain their distinct roles.
- **New governing artifact:** Created [Project Records and Continuity Protocol](PROJECT-RECORDS-AND-CONTINUITY-PROTOCOL.md), defining source-of-truth distinctions, when to update each record, the stale-summary rule, resumption checks, pause/handoff requirements, and responsibilities for AI collaborators and other contributors.
- **Integration:** Added the protocol to [Research Methodology](RESEARCH-METHODOLOGY.md), linked and summarized it in [README](README.md), and updated [Current State](CURRENT-STATE.md). Added D-018 to the Decision Register.
- **Operating rule:** Update records according to significance, not after every activity. A stale Current State must never cause completed work to be repeated or real progress to be overlooked. On return, verify underlying artifacts and reconcile summaries when needed.
- **Status:** Governance documented and integrated. This change does not alter the A–E workstream architecture or the substance/status of existing research programmes.

## 2026-11-07 — Non-traditional business model exploration paused with resumption checkpoint

- **User direction:** Move to another subject and avoid spending more time on this exploration now; preserve what is needed to continue later.
- **Completed foundation:** [Non-Traditional Business Models and Economic Value Capture](workstream-e/NON-TRADITIONAL-BUSINESS-MODELS-AND-VALUE-CAPTURE.md) documents the cross-sector lens, 16 provisional model families, revenue mechanisms, analytical distinctions, discovery method, entry constraints, failure modes, and opportunity record template.
- **New handoff artifact:** [Resumption Checkpoint](workstream-e/NON-TRADITIONAL-BUSINESS-MODELS-RESUMPTION-CHECKPOINT.md) records the completed foundation, what remains unresearched, the proposed next stage, research standards, and resume sequence.
- **Not done:** No real-world cross-sector example catalogue has been researched; no business, market, geography, customer, or model has been selected; no demand, provider willingness, commercial terms, regulatory feasibility, or unit economics have been validated; no prioritisation has been completed.
- **Recommended next stage (not started):** When the user explicitly resumes, build a broad, source-backed catalogue of actual operating examples across multiple sectors and geographies. Record what each business owns versus accesses or coordinates, who pays and why, how value is created and captured, operating obligations, costs, risks, evidence quality, and transferability limits.
- **Continuity safeguards:** Do not repeat the conceptual framework on return. Read CURRENT-STATE.md and the checkpoint, then confirm the user's desired direction before beginning. Do not automatically restart paused agriculture or environmental exploration.
- **Status:** Paused intentionally; await the user's next direction.

## 2026-10-31 — First narration draft prepared for review

- **User choices applied:** Everyday bank customers; balanced documentary style with clear narration, diagrams, and restrained cinematic visuals.
- **Artifact created:** [Script Draft v0.1](publishing/script-draft-bank-loan-deposit-creation-v0.1.md), linked to the existing outline and source audit.
- **Content:** Five proposed scenes, narration, balance-sheet visual, claim-source map, and pre-approval checks.
- **Editorial safeguards:** Hypothetical numbers labelled; bank and borrower assets/liabilities distinguished; deposit creation not framed as unlimited or fraudulent; real wealth not conflated with financial entries; UK-specific institutional details and unsupported Nigerian claims excluded.
- **Status:** Text draft only. Claim-by-claim source review, accounting-graphic verification, read-aloud clarity check, and user's review remain outstanding. No recording, production, publication, schedule, budget, or paid tool authorized.
- **Next step:** Review the draft and revise before deciding whether it deserves production.
## 2026-10-31 — Audience and style selected for provisional first explainer

- **User decision:** Primary audience is everyday bank customers; preferred style is a balanced documentary with clear narration, diagrams, and restrained cinematic visuals.
- **Outline updated:** [Preliminary Explainer Outline](publishing/outline-bank-loan-deposit-creation.md) records the choice and its implications for language, visuals, and technical scope.
- **Editorial implications:** Lead with a familiar bank-account question; define technical terms in plain language; explain diagrams in narration; do not let cinematic visuals imply evidence or wrongdoing; keep interbank settlement secondary.
- **Next gate:** Draft a concise script for review with claim-source mapping and visual notes. No recording or publication commitment.
## 2026-10-31 — Editorial scope review of first explainer

- **Task:** Review the provisional outline before script development, looking for scope creep, audience clarity, evidence sufficiency, and whether video is the right format.
- **Artifact updated:** [Preliminary Explainer Outline](publishing/outline-bank-loan-deposit-creation.md) now includes an editorial scope review.
- **Decision:** Retain the bank-loan/deposit-creation question provisionally but narrow the first explanation to four moves: central question, balance-sheet mechanism, lending constraints, and money-versus-wealth distinction. Keep payment settlement brief/optional and omit loan repayment from the main narrative if it crowds the explanation.
- **Audience:** Curious non-specialists are the working audience; before scripting, refine this to everyday bank customers, economics students, or people seeking to understand the financial system. Audience demand remains untested.
- **Evidence recheck:** Reopened the Bank of England 2014 article and IMF Working Paper 19/285 publication page. The Bank of England states that most money in the modern economy is created by commercial-bank lending and rejects the simplistic account that banks merely lend savers' deposits. The IMF paper summary explicitly distinguishes bank lending/deposit creation from nonbank lending while noting that liquid funding needs and reserve transfers remain relevant in a multi-bank system. The IMF page states that working-paper views are those of the authors and do not necessarily represent IMF management or Board views.
- **Limitations:** No Nigeria-specific institutional claims cleared; no audience test; no script-level claim audit; no production commitment.
- **Next decision:** Review whether to develop a short script draft, revise the audience/scope, or stop/choose another topic. The outline is not approval to produce or publish.
## 2026-10-31 — Drafting a bounded explainer outline

- **Task:** Continue the candidate-screening workflow by preparing a reviewable outline before any script or production.
- **Artifact:** Created [Preliminary Explainer Outline](publishing/outline-bank-loan-deposit-creation.md), linked it from the [candidate review](publishing/first-publication-candidate-review.md), and preserved the source audit as the evidence record.
- **Scope:** The outline focuses on a single question: when a commercial bank grants a loan and credits the borrower's account, where does the deposit come from? It includes a simplified hypothetical balance-sheet example, constraints on lending, and a distinction between financial claims and real resources.
- **Source cross-check:** Re-opened the Bank of England's 2014 article, which states that most money in the modern economy is created by commercial banks making loans and rejects the idea that banks simply lend out savers' deposits. Reviewed the IMF Working Paper 19/285 page, which explicitly distinguishes bank lending/deposit creation from nonbank lending and notes that reserve transfers and liquid funding needs can coexist with deposit creation. The IMF page also states that working-paper views are those of the authors and do not necessarily represent IMF management or Board views.
- **Caveats:** Do not generalize UK institutional details to Nigeria. Keep Nigeria-specific claims out unless current Nigerian primary sources are separately checked. Script claims and visual accounting still require claim-by-claim review.
- **Status:** Outline is provisional and for review only. No script, video, publication schedule, budget, or tool purchase initiated.
- **Next step:** Review whether the audience, scope, visual sequence, and caveats are right. Decide whether to revise, proceed to a script outline review, return to research, or stop. Source support does not obligate publication.

## 2026-10-31 — Preliminary publication candidate and source audit

- **Task:** Examine existing Lifeconomist research for a bounded, worthwhile audience-facing question without starting production just because the publishing capability exists.
- **Repository review:** Compared existing work on bank credit/deposit creation, money versus wealth, and real GDP growth. Used the existing Concept 10 foundation and related concept notes rather than starting a duplicate investigation.
- **Candidate screening:** Recorded three candidates and a provisional preference for “When a Bank Makes a Loan, Where Does the Money Come From?” in [First Publication Candidate Review](publishing/first-publication-candidate-review.md). The candidate remains provisional; no topic lock or production commitment.
- **Source audit:** Created [Source Audit — Commercial-Bank Loan and Deposit Creation](publishing/source-audit-bank-loan-deposit-creation.md). Directly reviewed the Bank of England's 2014 *Money creation in the modern economy* article, the Bank of England public explainer, and IMF Working Paper 19/285. A BIS speech was identified as corroboration, but full-text retrieval was not successful in this pass.
- **Initial finding:** Core general claim is well supported: when a commercial bank grants a loan and credits a borrower's account, it normally creates a matching deposit. Important caveats include bank balance-sheet entries, repayment, distinction from central-bank reserves, nonbank lending, interbank settlement/funding, profitability, risk, regulation, borrower demand, and monetary policy. Loan/deposit creation is not unlimited and is not equivalent to creating real resources or guaranteed net wealth.
- **Scope safeguard:** UK-specific money shares, rules, and operating arrangements must not be presented as Nigerian facts. No Nigeria-specific institutional claim is cleared; current CBN sources would need separate review if such claims become necessary.
- **State:** Initial source audit complete for the core general mechanism; script-level verification, audience choice, and a possible outline remain. No script, video, publishing date, cadence, budget, or paid tool selected.
- **Continuity:** Source support is not an obligation to publish. The next action, if worthwhile, is a concise outline with claim/source mapping—not production. Reconsider or pause if the question no longer fits the intended audience or scope.

## 2026-10-31 — Documenting flexible publishing and production capability

- **Task:** Determine where Lifeconomist should document the proposed video-publishing capability after reviewing the project overview, current state, methodology, decision register, research log, and Global Financial System Exploration Map.
- **Repository placement:** Created [publishing/README.md](publishing/README.md) as the canonical strategy and workflow document. Publishing is a cross-cutting communication/application capability, not a sixth workstream and not a required phase for every research task.
- **Project links:** Linked the capability from [README.md](README.md), recorded the material decision as D-014 in [DECISION-REGISTER.md](DECISION-REGISTER.md), and added a dated checkpoint to [CURRENT-STATE.md](CURRENT-STATE.md).
- **User decision preserved:** Begin with faceless narrated documentary videos using diagrams and useful cinematic/illustrative visuals; publish on YouTube first, then selectively adapt suitable material for X/Twitter, LinkedIn, TikTok, and Instagram Reels. The goal is to build a trusted knowledge brand, support future business opportunities, and potentially generate income over time.
- **Governing safeguards:** Timing, duration, format, topic, tools, and distribution remain flexible. No publication schedule or first-video topic is committed. Preserve alternative production methods without activating all of them. GitHub remains the canonical project record; optional tools must solve a demonstrated need; public claims inherit Lifeconomist's evidence and source-provenance standards.
- **Scope and limits:** This is a documentation and governance change, not a review establishing that existing research is publication-ready, a tool installation/integration, a production start, or a validated audience/monetization plan.
- **Verification required:** Fetch each changed file after edits and confirm that the links, strategy, and project-state references agree.

## 2026-10-30 — Propagating continuity, pause, and revision across project records

- **Task:** Audit the repository's core architecture, project overview, research programmes, measurement workflow, evidence registers, and checkpoints against the project-wide Continuity, Pause, and Revision Principle.
- **Changes:** Updated the Global Financial System Exploration Map, README, Workstream E architecture, ECAI foundation and literature synthesis, Workstream A roadmap/index/reconciliation, GDP specification and evidence audit, FX programme, Footprint Intelligence architecture, measurement and evidence-register guidance, tool experiments, and Decision Register (D-013).
- **Operating interpretation:** The principle is governed centrally by `RESEARCH-METHODOLOGY.md`; specialized files inherit it and specify local resume/revision behavior without copying the full policy everywhere. Listed phases and next actions are plans, not obligations to complete everything. Dependency gates remain in force where needed for validity (for example, no formal economic-state classification before adequate measurement and historical testing).
- **Revision rule:** New evidence prompts proportionate downstream impact review; it does not automatically invalidate prior work. Earlier effort does not immunize prior findings from review. Consequential retain/amend/supersede/remove decisions should be traceable.
- **Scope/limit:** This was a targeted cross-repository governance audit, not a line-by-line revalidation of every substantive claim, source, or concept note. Individual findings still require their own evidence-based review when relevant new information appears.
- **Verification:** Each changed file must be fetched again after edits; do not record changes as verified until that check is complete.

## 2026-10-30 — Project-wide operating law: continuity, pause, and revision

- **Reason:** Establish a durable rule to prevent unnecessary repetition when returning to the project, preserve incomplete work without treating it as failure, and ensure new findings can trigger a proportionate review of earlier conclusions and connected records.
- **Methodology:** Added the **Continuity, Pause, and Revision Principle** to [RESEARCH-METHODOLOGY.md](RESEARCH-METHODOLOGY.md), applying it across Workstreams A–E and related project components.
- **Core rules:** Resume from recorded state and source artifacts; do not repeat verified work without a reason; use honest task states (completed for stated scope, in progress, paused, not started, reopened/under review); preserve stopping points; revisit earlier findings when material new evidence or improved methods justify it; assess downstream impacts before retaining, amending, superseding, or removing content.
- **Project checkpoint:** Added a dated checkpoint to [CURRENT-STATE.md](CURRENT-STATE.md). The README overview was not updated in this operation.
- **Current task implication:** Workstream B's Real GDP Growth audit remains in progress, but it need not be forced to completion now. The unresolved workbook inspection and next useful action remain recorded for a future return.
- **Interpretive safeguard:** New information does not automatically invalidate earlier findings; prior effort or confidence does not make a finding immune to review. Changes should be proportionate to the evidence and trace their implications through connected documents and decisions.

## 2026-10-30 — Workstream B: Real GDP Growth evidence audit

- **Task:** Continue from the existing Indicator 1 specification; inspect current source documentation, narrow unresolved questions, and define a sequenced evidence-resolution plan.
- **New artifact:** [03-measurement/01-real-gdp-growth-evidence-audit.md](03-measurement/01-real-gdp-growth-evidence-audit.md).
- **Indicator update:** Added a dated evidence-audit summary and provisional measurement decisions to [01-real-gdp-growth.md](03-measurement/01-real-gdp-growth.md).
- **Source findings:** The NBS GDP catalogue lists the Q2 2026 release package (dated 2026-08-31) with report PDF and workbook. The 2025 rebasing report specifies 2019 as the new reference year and reports annual real GDP growth of -6.96% in 2020, 0.95% in 2021, 4.32% in 2022, 3.04% in 2023, and 3.38% in 2024.
- **Documentation mismatch:** The static NBS GDP methodology page still refers to constant 2010 prices, while newer rebased releases use 2019. It is not sufficient on its own to define the current series.
- **Decisions:** Keep annual growth and quarterly year-on-year growth as separate series; defer quarter-on-quarter growth pending explicit seasonal-adjustment status; do not silently splice 2010- and 2019-price series or merge NBS and IMF values.
- **Limit:** The Q2 2026 workbook has not been independently re-extracted cell by cell in this audit. Catalogue availability is not treated as workbook validation. The indicator remains a draft and cannot yet support formal economic-state classification.
- **Next action:** Extract/validate the Q2 2026 workbook, then compare overlapping quarters across release vintages. Resolve coverage, revisions, seasonal adjustment and rebasing comparability before historical testing.
- **Primary sources:** [NBS GDP catalogue](https://microdata.nigerianstat.gov.ng/index.php/catalog/147/related-materials); [NBS Q2 2026 release package](https://microdata.nigerianstat.gov.ng/index.php/catalog/147/download/1433); [NBS 2025 rebasing report](https://microdata.nigerianstat.gov.ng/index.php/catalog/147/download/1256/GDP_Rebasing_2025_%20Final.pdf); [NBS GDP methodology page](https://www.nigerianstat.gov.ng/page/gdp-methodology).

## 2026-10-30 — Workstream A cross-file reconciliation

- **Task:** Reconcile the Workstream A index, 25-group roadmap, current-state file, inventory reconciliation, audit reports and research log after completing the full depth-audit sequence.
- **Verified counts:** 25 roadmap groups, 32 numbered concept notes and nine depth-audit reports covering every group.
- **Index corrections:** Reordered concept links numerically from Concept 1 to Concept 32; Concepts 6 and 11 had been listed at the end. Reordered audit links into the correct group sequence.
- **Roadmap correction:** Replaced stale next-action lines for Groups 19–21, 22–24 and 25 with completion records and links to their audit reports.
- **Current-state correction:** Consolidated duplicate Workstream A status bullets and updated the last-updated date.
- **Research-log correction:** Marked the old Groups 19–21 next action completed.
- **Inventory finding:** The 25 roadmap groups are thematic categories and intentionally do not map one-to-one to 32 numbered concepts. Group 15 maps to Concept 23 and Group 16 to Concept 22.
- **Decision:** Do not create Concept 33 automatically. Select a specific Workstream B measurement question or Workstream C monitoring question.
- **Detailed findings:** [Concept Inventory Reconciliation](workstream-a/CONCEPT-INVENTORY-RECONCILIATION.md).

## 2026-10-30 — Workstream A depth audit: Group 25 / Concept 32

- **Task:** Audit every required comparison in Group 25 of the Workstream A roadmap against Concept 32.
- **New artifact:** Created [workstream-a/DEPTH-AUDIT-GROUP-25-CONCEPT-32.md](workstream-a/DEPTH-AUDIT-GROUP-25-CONCEPT-32.md), with a bullet-by-bullet coverage table, limitations and next action.
- **Concept 32 change:** Added a “Roadmap coverage checklist” that maps every required comparison to its section and states the core distinction. The underlying register already covered the substantive pairs; the gap was direct traceability to the roadmap checklist.
- **Finding:** Group 25 / Concept 32 is conceptually covered. Context-dependent definitions still require the applicable standard, reporting boundary and time period. No new concept is justified.
- **Sequence status:** Groups 1–25 have now been audited against the current roadmap. Next: reconcile the full concept inventory and project records, then select work from a demonstrated gap rather than automatically creating another concept.
## 2026-10-30 — Workstream A depth audit: Groups 22–24

- **Task:** Review Groups 22–24 bullet by bullet against Concepts 29–31 and related notes.
- **New artifact:** Created [workstream-a/DEPTH-AUDIT-GROUPS-22-24.md](workstream-a/DEPTH-AUDIT-GROUPS-22-24.md), including coverage tables, findings, evidence limits and next action.
- **Concept 29 change:** Added alert decision thresholds, false positives/negatives, sensitivity, precision, specificity, rare-event limitations and out-of-sample evaluation.
- **Concept 30 change:** Added real-time forecast evaluation, data leakage, decision-time information sets, chronological testing and baseline comparison.
- **Concept 31 change:** Added structured distributional-incidence analysis covering counterfactual, direct effects, pass-through, indirect effects, time horizon, heterogeneity and evidence.
- **Findings:** Groups 22–24 are conceptually covered. Remaining work is formal validation and case-specific evidence; no new numbered concept is justified.
- **Sequence clarification:** The roadmap explicitly defines Group 25 as the Concept 32 commonly confused terms comparison register. Next: audit Group 25, then reconcile the full inventory and audit sequence.
## 2026-10-30 — Workstream A depth audit: Groups 19–21

- **Task:** Review Groups 19–21 bullet by bullet against Concepts 26–28 and related notes.
- **New artifact:** Created [workstream-a/DEPTH-AUDIT-GROUPS-19-21.md](workstream-a/DEPTH-AUDIT-GROUPS-19-21.md), with coverage tables, conclusions, evidence limits and next action.
- **Concept 26 change:** Added employment absorption, job quality and productivity; distinguishes output growth, worker counts, hours, wages, underemployment and distribution.
- **Concept 27 change:** Added energy affordability, tariffs and full system costs; distinguishes posted tariff from effective/full cost and reliability, and explains pass-through and incidence.
- **Concept 28 change:** Added AI service economics including training, inference, utilization, human review and failure costs; recommends cost per defined useful outcome versus a baseline.
- **Findings:** Groups 19–21 are conceptually covered. Remaining work is measurement and evidence-based application; no new numbered concept is justified.
- **Completed:** Groups 22–24 and Group 25 / Concept 32 have since been audited. See [DEPTH-AUDIT-GROUPS-22-24.md](workstream-a/DEPTH-AUDIT-GROUPS-22-24.md) and [DEPTH-AUDIT-GROUP-25-CONCEPT-32.md](workstream-a/DEPTH-AUDIT-GROUP-25-CONCEPT-32.md). The current next step is cross-file reconciliation.
## 2026-10-30 — Workstream A depth audit: Groups 16–18

- **Task:** Review Groups 16–18 bullet by bullet against Concepts 22, 24 and 25 and related notes.
- **New artifact:** Created [workstream-a/DEPTH-AUDIT-GROUPS-16-18.md](workstream-a/DEPTH-AUDIT-GROUPS-16-18.md), including coverage tables, conclusions, evidence limits and the next action.
- **Concept 22 changes:** Added comparative advantage/trade costs; trade finance and letter-of-credit settlement milestones; import dependence/local content/substitution; input-output tables and aggregation limits.
- **Concept 24 changes:** Added intraday liquidity and payment settlement; expanded money-market-fund structures, redemption pressure and short-term funding transmission.
- **Concept 25 change:** Added valuation frequency, stale prices and realizable value; distinguished reported marks from sale proceeds and realizable value under stated conditions.
- **Findings:** Groups 16–18 are conceptually covered. Remaining work is current-source verification and transaction-, system- or fund-specific measurement. No new numbered concept is justified.
- **Completed:** Groups 19–21 were audited in [DEPTH-AUDIT-GROUPS-19-21.md](workstream-a/DEPTH-AUDIT-GROUPS-19-21.md); Groups 22–24 and Group 25 were subsequently audited as recorded in the later entries.
## 2026-10-30 — Workstream A depth audit: Groups 13–15

- **Task:** Review Groups 13–15 bullet by bullet against Concepts 20, 21 and 23 and related notes.
- **New artifact:** Created [workstream-a/DEPTH-AUDIT-GROUPS-13-15.md](workstream-a/DEPTH-AUDIT-GROUPS-13-15.md), with coverage tables, conclusions, limitations and next action.
- **Concept 20 change:** Added revenue models, gross/operating/net margins, operating leverage, unit economics and their limitations; distinguished contribution per unit from whole-business profitability and cash outcomes.
- **Concept 21 change:** Added risk appetite, tolerance, limits and capacity; clarified escalation/response logic and context-sensitive loss-given-default recovery assumptions.
- **Concept 23 change:** Added property rights and practical enforcement, regulation versus deregulation, and collective-action problems such as free-riding, coordination costs and legitimacy.
- **Findings:** Groups 13–15 are conceptually covered. Remaining work is case-specific verification and formal measurement; no new numbered concept is justified.
- **Next action:** Audit Groups 16–18 using the same four coverage labels.
## 2026-10-30 — Workstream A depth audit: Groups 10–12

- **Task:** Review Groups 10–12 bullet by bullet against Concepts 17–19 and related notes.
- **New artifact:** Created [workstream-a/DEPTH-AUDIT-GROUPS-10-12.md](workstream-a/DEPTH-AUDIT-GROUPS-10-12.md), including coverage tables, conclusions, remaining evidence requirements and the next action.
- **Concept 17 changes:** Added cross rates versus executable conversions and conversion friction; clarified remittances, capital-flight interpretation and settlement constraints.
- **Concept 18 changes:** Added bond yield, duration, convexity and term-structure distinctions; expanded repo, haircuts, securities lending and collateral reuse.
- **Concept 19 changes:** Added working-capital and cash-conversion-cycle mechanics; clarified accounting profit versus taxable profit and cash generated; expanded contingent/off-balance-sheet exposure analysis.
- **Findings:** Groups 10–12 are conceptually covered. Remaining work is current Nigerian source verification, formal indicators and instrument/entity-specific application. No new concept is justified.
- **Next action:** Audit Groups 13–15 using the same four status labels.
## 2026-10-30 — Workstream A depth audit: Groups 7–9

- **Task:** Continue the bullet-by-bullet audit sequence by reviewing Groups 7–9 against Concepts 14–16 and relevant connected notes.
- **New artifact:** Created [workstream-a/DEPTH-AUDIT-GROUPS-7-9.md](workstream-a/DEPTH-AUDIT-GROUPS-7-9.md), with status definitions, bullet-level coverage, conclusions, remaining measurement tasks and next action.
- **Concept 14 change:** Added demographic dependency, economic dependency, population ageing and demographic-dividend mechanisms; emphasized that age ratios do not establish actual economic dependence or guaranteed growth.
- **Concept 15 change:** Added fiscal space, debt-sustainability assumptions/stress scenarios and sovereign wealth fund mandate/liquidity/consolidation distinctions.
- **Concept 16 change:** Added wage-price dynamics, indexation and administered-price effects, including the difference between direct index effects and possible second-round persistence.
- **Findings:** Groups 7–9 are conceptually covered. Remaining tasks are mainly formal measurement and current-source verification for Nigerian labour, fiscal and inflation data, plus causal evaluation of specific episodes. No new concept is justified by this audit.
- **Next action:** Audit Groups 10–12 using the same four labels.
## 2026-10-30 — Workstream A depth audit: Groups 4–6

- **Task:** Continue the roadmap after Groups 1–3 by auditing all bullets in Groups 4–6 against Concepts 11–13 and connected notes.
- **New artifact:** Created [workstream-a/DEPTH-AUDIT-GROUPS-4-6.md](workstream-a/DEPTH-AUDIT-GROUPS-4-6.md), including the status definitions, bullet-level coverage tables, conclusions, remaining measurement tasks and next step.
- **Concept 11 changes:** Added sections on CapEx/OpEx and decision quality; expected, realized and total returns; compounding; portfolio allocation, diversification and reallocation; speculation, hedging and arbitrage. Clarified accounting and execution limitations.
- **Concept 12 changes:** Added treatment of market access, information asymmetry, bargaining power and barriers to entry; distinguishes plausible mechanisms from evidence of conduct or legal findings.
- **Concept 13 changes:** Added GDP deflator versus CPI comparison and national disposable income's relationship to GNI/GDP and household disposable income.
- **Findings:** Groups 4–6 are conceptually covered. Remaining tasks include formal return/performance methodology, evidence for market structure and executable pricing claims, and verification of current NBS national-accounts definitions before Nigeria-specific measurement. No new Concept 33 is justified by this audit.
- **Next action:** Audit Groups 7–9 bullet by bullet with the same four labels and update existing notes only where concrete gaps fall within their scope.
## 2026-10-30 — Workstream A depth audit: Groups 1–3

- **Task:** Execute the next step from the inventory reconciliation by auditing every roadmap bullet in Groups 1–3 against the bodies of Concepts 1–11.
- **New artifact:** Created [workstream-a/DEPTH-AUDIT-GROUPS-1-3.md](workstream-a/DEPTH-AUDIT-GROUPS-1-3.md), with explicit/partial/cross-linked status, rationale for each bullet, conclusions and next actions.
- **Concept 9 change:** Added a section on monetary aggregates, definition boundaries, currency held by the public, eligible bank deposits and central-bank reserves; documented why reserve balances do not mechanically translate one-for-one into lending or broad money; specified metadata needed before using a country-specific series.
- **Concept 10 change:** Added an expanded treatment of maturity transformation and mismatch, liquidity/rollover/refinancing/repricing risk, arrears, restructuring and deleveraging, including a plain-language mechanism and investigation checklist.
- **Coverage findings:** Group 1 is broadly covered, with formal productivity/capacity and inventory applications still requiring specified methods. Group 2 is broadly covered; current CBN series definitions must be verified before measurement. Group 3 is broadly covered; classification of arrears, default, non-performing exposures, impairment, guarantees and contingent liabilities remains framework-specific.
- **No new concept:** No coherent gap currently justifies Concept 33 from this first audit. Prefer scoped edits to existing notes and formal definitions in Workstream B where appropriate.
- **Next action:** Audit Groups 4–6 bullet by bullet, preserving the same four coverage labels.
## 2026-10-30 — Workstream A concept inventory reconciliation

- **Task:** Follow Concept 32's recorded next action by reconciling the 25-group terminology inventory against the existing concept notes before selecting Concept 33.
- **Files reviewed:** Workstream A index and roadmap; current-state checkpoint; research log; primary notes across Concepts 1–32.
- **New artifact:** Created [workstream-a/CONCEPT-INVENTORY-RECONCILIATION.md](workstream-a/CONCEPT-INVENTORY-RECONCILIATION.md) with a group-to-note coverage matrix, status definitions, intentional overlaps, scope boundaries, corrected index defects, remaining depth-audit tasks and a decision not to invent Concept 33 prematurely.
- **Index fixes:** Added the existing Concept 6 — Value Added, Income Distribution and Profit note to `workstream-a/README.md`; removed a duplicate Concept 25 link.
- **Findings:** All 25 planned groups have at least one identifiable primary concept note or comparison-register entry. This is concept-level coverage only, not proof that every roadmap bullet is fully explained or that any current economic data are validated. Intentional overlaps include value added/GDP/profit, productivity/growth, money/credit/liquidity, financial markets/funds, institutions/structural change/distribution, and measurement/time.
- **Next action:** Conduct a bullet-by-bullet depth audit beginning with Groups 1–3; label each roadmap bullet explicitly covered, partially covered, cross-linked or not yet covered. Add scoped omissions to existing notes where appropriate. Select Concept 33 only if a coherent consequential gap cannot be handled better inside an existing note.
## 2026-10-30 — Workstream A Concept 32: commonly confused economic and financial terms

- **Task:** Continue from Concept 31 and close the planned Group 25 comparison-register layer without replacing the underlying concept notes.
- **Repository review:** Checked the Workstream A index, roadmap, current-state checkpoint and research log. Confirmed Group 25's planned distinctions and linked the register to existing notes for money and wealth, credit and debt, accounting, GDP, public finance, markets, investment, measurement and distribution.
- **Changes:** Created `workstream-a/concepts/commonly-confused-economic-and-financial-terms-comparison-register.md`; indexed Concept 32 in `workstream-a/README.md`; updated the Workstream A checkpoint in `CURRENT-STATE.md`; recorded Group 25 completion and revised next actions in `workstream-a/WORKSTREAM-A-ROADMAP.md`; and added this entry to `RESEARCH-LOG.md`.
- **Coverage:** Money/wealth/capital; saving/investment; revenue/receipts/income/profit/cash flow; price/value/cost; output/productivity/GDP; nominal/real and stock/flow; debt/deficit/debt service; public revenue/financing and budget stages; liquidity/solvency; funding/financing; reserves/deposits and market/funding liquidity; ownership/control/beneficial ownership; AUM/ownership; commitments/approvals/disbursements/deployment; inflation/price level; FX and capital-flow concepts; observation/indicator/proxy/estimate/forecast; description/explanation/mechanism/causal proof.
- **Safeguards:** The register identifies context-sensitive definitions and directs readers to relevant detailed notes and primary standards. It does not claim universal definitions, replace formal standards, or assert facts about a current actor or transaction.
- **Next action:** Reconcile the older 25-group inventory against Concepts 1–32 and mark coverage, partial coverage, duplication and remaining gaps before choosing Concept 33.

## 2026-10-30 — Workstream A Concept 31: distribution of economic power and opportunity

- **Task:** Continue the documented concept sequence through Group 24, examining how income, wealth, control, influence, opportunity, costs, benefits and risks are distributed.
- **Repository review:** Checked the concept index, current-state checkpoint, roadmap and research log. The new note connects to Concepts 29 and 30 and related material on trade networks, wealth and national accounting rather than repeating those notes.
- **Change:** Created and expanded `workstream-a/concepts/distribution-of-economic-power-and-opportunity.md`; indexed Concept 31 in `workstream-a/README.md`; updated `CURRENT-STATE.md`; recorded Group 24 coverage and the next concept reference in `workstream-a/WORKSTREAM-A-ROADMAP.md`; and added this research-log entry.
- **Coverage:** Income versus wealth; ownership, control, influence, benefit and risk; bargaining power; market and institutional power; access versus practical opportunity; inclusion/exclusion; economic rents and value capture; incidence of costs and benefits; geographic differences; mobility and intergenerational transfer; agency, collective action and critical dependencies; evidence sources, limitations and a layered investigation method.
- **Reasoning safeguards:** No current inequality estimate or claim of misconduct is asserted. The note distinguishes observed disparities from causal explanations, concentration from harmful dominance, formal access from practical opportunity, and legal payer from ultimate economic bearer.
- **Next action:** Reconcile remaining terminology inventory before selecting Concept 32; preserve sequence and avoid restarting earlier concepts.

## 2026-10-29 — Workstream A Concept 30: time, cycles and economic transmission

- **Task:** Continue Workstream A with the temporal dynamics needed to interpret changes, lags, cycles, feedback and economic transmission.
- **Repository review:** Checked the concept index, current-state checkpoint, roadmap and research log. Group 23 is the next terminology group after measurement/evidence/inference. Related notes on productivity, capital, GDP/accounting, risk, supply chains and structural transformation are linked rather than repeated.
- **Change:** Created `workstream-a/concepts/time-cycles-and-economic-transmission.md`; indexed Concept 30 in `workstream-a/README.md`; updated `CURRENT-STATE.md`; recorded Group 23 coverage and the next concept reference in `workstream-a/WORKSTREAM-A-ROADMAP.md`; and added this research-log entry.
- **Coverage:** Event/observation/publication/decision timing; stocks and flows; lag types; transmission channels; reinforcing and balancing feedback; cycles, trends, seasonality, shocks and structural breaks; credit/business cycle mechanisms; persistence, hysteresis and path dependence; expectations; timing and coordination; monitoring frequency and latency; leading/lagging indicators; and a reusable time-and-transmission evidence record.
- **Reasoning safeguards:** No current cycle phase or forecast is asserted. The note distinguishes sequence from causation, leading relationships from validated prediction, illustrative mechanisms from demonstrated pathways, and revised historical data from real-time information.
- **Next action:** Reconcile the remaining terminology inventory before selecting Concept 31, without restarting from earlier concepts or assuming the roadmap is already fully reconciled.

## 2026-10-29 — Workstream A Concept 29: economic measurement, evidence and inference

- **Task:** Continue the documented concept sequence with the measurement and inference principles that recur across the Lifeconomist workstreams.
- **Repository review:** Checked the Workstream A index, current-state record, roadmap, research log and existing GDP/accounting note. The earlier suggested filename `economic-measurement-inference-and-uncertainty.md` was not present; the new note uses the explicit filename `economic-measurement-evidence-and-inference.md`. Concept 13 already covers national accounting in detail, so this note focuses on cross-domain methodology and does not duplicate the GDP protocol.
- **Change:** Created `workstream-a/concepts/economic-measurement-evidence-and-inference.md`; indexed Concept 29 in `workstream-a/README.md`; added a current checkpoint to `CURRENT-STATE.md`; recorded Group 22 coverage and updated the next concept reference in `workstream-a/WORKSTREAM-A-ROADMAP.md`; and added this research-log entry.
- **Coverage:** Concepts, constructs, variables, measures, indicators, proxies, estimates and targets; operational definitions; units, denominators, stocks and flows; nominal/real and gross/net distinctions; error, missingness and revisions; comparability; description, association, prediction, mechanisms and causal inference; source independence and triangulation; uncertainty and model risk; aggregation; leading/lagging indicators; decision thresholds; and a reusable evidence record.
- **Reasoning safeguards:** No current economic estimate or state declaration is made. The note distinguishes observation from inference, mechanism from proof, source repetition from independent corroboration, uncertainty from variability, and evidence assessment from recommendations. Examples are illustrative only.
- **Next action:** Continue reconciling the remaining terminology inventory before selecting Concept 30, and keep formal indicator definitions and protocols in Workstream B.

## 2026-10-29 — Workstream A Concept 28: digital, information and intangible economics

- **Task:** Continue the concept sequence by investigating the economic role of data, information, software, intangible resources, platforms and decision-support services.
- **Repository review:** Checked the Workstream A index, current-state record, roadmap and prior concepts. Group 21 was the next unaddressed terminology group after natural resources and growth/development; existing concepts on value added, productivity, capital, GDP, accounting, ownership, supply chains and institutional investors were linked rather than duplicated.
- **Change:** Created `workstream-a/concepts/digital-information-and-intangible-economics.md`; indexed Concept 28 in `workstream-a/README.md`; updated `CURRENT-STATE.md`; recorded Group 21 coverage in `workstream-a/WORKSTREAM-A-ROADMAP.md`; and added this research-log entry.
- **Coverage:** Data/information/knowledge/intelligence; information quality and provenance; data products and intelligence services; intangible economic resources versus legal rights and accounting assets; software and AI-enabled production; network effects and platform power; verification and information asymmetry; decision value and coordination costs; data rights and governance; intangible value and digital productivity measurement.
- **Reasoning safeguards:** No current digital-economy, market-size, productivity or company valuation estimates are asserted. Data volume is not equated with quality; access is not equated with rights; software use is not equated with productivity gains; and network size is not treated as proof of market power. The worked retailer example is explicitly hypothetical.
- **Next action:** Reconcile the remaining terminology groups and existing concept notes before selecting Concept 29, avoiding duplication and maintaining the established documentation workflow.

## 2026-10-29 — Workstream A Concept 27: natural resources, energy and environmental economics

- **Task:** Continue Workstream A by examining how natural-resource stocks, energy systems and environmental conditions interact with production, prices, public revenue, livelihoods and long-run resilience.
- **Repository review:** Checked the Workstream A index, current-state record, master terminology inventory and roadmap. Group 20 was the next major unaddressed group in the reconciled sequence; related concepts on productivity, capital formation, GDP accounting, foreign exchange, supply chains, institutions and growth already exist and are cross-linked.
- **Change:** Created `workstream-a/concepts/natural-resources-energy-and-environmental-economics.md`; indexed Concept 27 in `workstream-a/README.md`; updated `CURRENT-STATE.md`; marked Group 20 covered in `workstream-a/WORKSTREAM-A-ROADMAP.md`; and recorded this entry.
- **Coverage:** Natural capital and ecosystem services; renewable/non-renewable resources; resource versus reserve; depletion; energy source/conversion/delivery/useful service; capacity versus generation; rents, royalties, taxes and ownership; commodity-price transmission; resource dependence and Dutch disease; externalities and policy instruments; energy transition, physical and transition risks; measurement; evidence chains and a worked example.
- **Reasoning safeguards:** No current country resource, energy or environmental estimates are asserted. Resource discovery is not treated as proof of commercial production; installed capacity is not treated as delivered service; gross exports are not treated as government revenue; physical measures are kept distinct from monetary valuation; and plausible mechanisms are not treated as causal proof.
- **Next action:** Reconcile the remaining roadmap groups against the actual concept files and select Concept 28 based on a verified conceptual gap rather than blindly following headings.

## 2026-10-29 — Workstream A Concept 26: economic growth, development and structural transformation

- **Task:** Continue the conceptual sequence by connecting aggregate growth to productivity, economic structure, distribution and human development.
- **Repository review:** Checked the concept index, current state, master terminology inventory and roadmap; identified Group 19 as a substantive gap but noted that productivity (Concept 7), GDP accounting (Concept 13) and institutions/structural change (Concept 23) already exist.
- **Change:** Created `workstream-a/concepts/economic-growth-development-and-structural-transformation.md`; indexed Concept 26 in `workstream-a/README.md`; updated `CURRENT-STATE.md`; marked Group 19 covered with cross-links in `workstream-a/WORKSTREAM-A-ROADMAP.md`; and recorded this work in the research log.
- **Coverage:** Real output growth and per-capita growth; growth versus development; inputs, productivity and reallocation; growth accounting and causal limits; capital deepening, skills, technology and organization; structural transformation; convergence; distribution and well-being; actual versus potential output; sustainability; measurement safeguards and worked example.
- **Reasoning safeguards:** No current country growth/development estimates or causal effects are asserted. GDP growth is not equated with welfare, sector share changes are not equated with falling output, growth-accounting residuals are not treated as directly observed technology, and plausible mechanisms are not treated as causal proof.
- **Next action:** Reconcile the remaining roadmap groups against existing notes and select Concept 27 based on genuine gaps, avoiding duplication of the detailed notes already covering productivity, GDP accounting and institutional change.

## 2026-10-29 — Workstream A Concept 25: capital markets, institutional investors and investment funds

- **Task:** Continue from liquidity into the organizations and fund structures that allocate institutional capital and connect investors to financial claims and operating businesses.
- **Repository review:** Reviewed the Workstream A index, master terminology inventory, current-state record, roadmap status, research log, and related concepts on investment/capital allocation, financial markets, accounting, ownership, risk and liquidity.
- **Change:** Created `workstream-a/concepts/capital-markets-institutional-investors-and-investment-funds.md`; indexed Concept 25 in `workstream-a/README.md`; updated the immediate working position in `CURRENT-STATE.md`; and marked Group 18 completed while updating the roadmap status.
- **Coverage:** Pension funds, insurers, mutual funds, ETFs, sovereign wealth funds, endowments, venture capital, private equity, private credit and alternative funds; LP/GP structures; manager, sponsor, custodian, administrator and beneficiary roles; targets, commitments, calls, paid-in and deployed capital, exits and distributions; AUM versus owned/custodied assets; NAV and valuation; IRR/MOIC and gross/net returns; mandates and benchmarks; investor influence versus ownership/control; primary versus secondary transactions; liquidity mismatch; fees, conflicts, concentration and systemic connections.
- **Reasoning safeguards:** No current AUM, fund-flow, investor ownership or performance figures are asserted. Announcements are not treated as proof of closed/funded transactions; AUM is not treated as assets owned; commitments are not treated as cash; valuation is not treated as realized proceeds; investor participation is not treated as control; financial investment is not treated as proof of productive or social impact.
- **Next action:** Reconcile the remaining terminology inventory against completed numbered notes and select Concept 26 based on the actual conceptual gaps, preserving continuity and avoiding duplication.

## 2026-10-29 — Workstream A Concept 24: banking, market and system-wide liquidity

- **Task:** Continue from Concept 23 by examining liquidity as a distinct constraint linking money, credit, financial markets, accounting, risk and supply-chain payment timing.
- **Repository review:** Reviewed the Concept 3 note's established reality-first structure, Concept 22, Concept 23, the Workstream A index and roadmap, current-state documentation, and research log.
- **Change:** Created `workstream-a/concepts/banking-liquidity-market-liquidity-and-system-wide-liquidity.md`; indexed Concept 24 in `workstream-a/README.md`; updated `CURRENT-STATE.md`; and updated the roadmap's current status and next action.
- **Coverage:** Payment/cash, funding, market, collateral and system-wide liquidity; liquidity versus wealth, profitability, cash flow and solvency; working-capital and cash-conversion timing; bank assets and liabilities; deposits versus central-bank reserves; market depth, tightness, immediacy and price impact; collateral eligibility, haircuts and margin; funding-market feedback; payment-network propagation; liquidity indicators and limitations; worked business example; cross-workstream links.
- **Reasoning safeguards:** No current bank, market, country or currency liquidity assessment is asserted. A possible feedback loop is not treated as inevitable; an asset's stated value is not equated with immediately usable cash; a quote is not treated as an executable price; and a liquidity signal is not treated as proof of insolvency or causation.
- **Next action:** Reconcile the remaining roadmap inventory against the existing numbered notes before selecting Concept 25, avoiding duplication and preserving the actual investigation sequence.

## 2026-10-29 — Workstream A Concept 23: economic systems, institutions and structural change

- **Task:** Continue from Concept 22 into the arrangements, rules and mechanisms that organize economic activity and explain structural persistence or change.
- **Repository review:** Read Concept 3's established structure, the Concept 22 note, the Workstream A index, the roadmap and current-state documentation before editing.
- **Change:** Created `workstream-a/concepts/economic-systems-institutions-and-structural-change.md`; indexed Concept 23 in `workstream-a/README.md`; updated `CURRENT-STATE.md`; and reconciled the roadmap's stale end-of-file status and next actions.
- **Coverage:** Economic systems and coordination mechanisms; institutions versus organizations; formal rules versus effective practice; ownership, control, operation, financing, benefit and risk; institutional incentives and constraints; structural change versus growth and development; diversification, industrialization, formalization and upgrading; path dependence, lock-in, sunk costs and hysteresis; institutional feedback; market power and access; worked example; evidence standards and cross-workstream links.
- **Reasoning safeguards:** No country is classified or ranked; no current Nigerian institutional or structural indicators are asserted; formal policy is not treated as implementation; benefit is not treated as proof of causation or intent; a plausible mechanism is not treated as causal proof.
- **Roadmap correction:** The older roadmap still contains planned phase descriptions that do not match the actual completed sequence. Its status and next actions now flag this discrepancy instead of claiming that Concept 10 is the active task. A full inventory reconciliation remains open.
- **References for further verification:** Douglass North, World Bank WDR 2017, UN System of National Accounts, OECD and ILO resources.
- **Next action:** Reconcile the original terminology inventory against completed concept notes before selecting Concept 24.

## 2026-10-29 — Workstream A Concept 22: trade, supply chains and distribution networks

- **Task:** Continue from risk and resilience into the organization of trade, sourcing, distribution and dependencies across economic networks.
- **Repository review:** Checked the Workstream A roadmap, concept index, current state and preceding concept record before drafting.
- **Change:** Created `workstream-a/concepts/trade-supply-chains-and-distribution-networks.md`; indexed it in `workstream-a/README.md`; linked it in `workstream-a/WORKSTREAM-A-ROADMAP.md`; and updated `CURRENT-STATE.md`.
- **Coverage:** Trade and transactions; physical goods, services, payments, information and rights; supply chain/value chain/distribution/logistics; upstream/downstream stages; direct/indirect suppliers; producer, supplier, manufacturer, distributor, wholesaler, retailer, agent and logistics roles; order/production/shipment/delivery/acceptance/title/invoice/payment milestones; inventory/throughput/capacity/lead time; bottlenecks and shortages; procurement, trade terms, distribution channels, value creation/capture, concentration, disruption, reverse logistics, digital dependencies and measurement.
- **Reasoning safeguards:** A supplier role does not prove manufacturing or ownership; shipment does not prove acceptance or payment; inventory stock differs from flow; a price spread is not automatically profit; gross sales across stages cannot be summed as new value added. A potential dependency is not proof of realized disruption or contagion.
- **Measurement boundary:** No current sector, company, product or trade-corridor estimates are asserted. Data require explicit units, boundaries, timing, valuation and source provenance.
- **References for later verification:** UN Statistics Division, WTO, UNCTAD, OECD, World Customs Organization and ICC Incoterms resources.
- **Next action:** Proceed to **economic systems, institutions and structural change**. Define systems, institutions, rules, incentives, governance, path dependence, structural transformation, formal/informal activity, market power, coordination failures and institutional capacity. Distinguish a formal rule from its implementation, an incentive from observed behavior, a correlation from a causal institutional effect, and a change in economic composition from an improvement in welfare. Keep the analysis conceptual unless a specific jurisdiction, period and evidence base are selected.

## 2026-10-29 — Workstream A Concept 21: risk, uncertainty and financial resilience

- **Task:** Continue from business structure and corporate finance into risk, uncertainty, vulnerabilities and the capacity to absorb shocks.
- **Repository review:** Checked the Workstream A roadmap, concept index, current state and preceding concept records before drafting.
- **Change:** Created `workstream-a/concepts/risk-uncertainty-and-financial-resilience.md`; indexed it in `workstream-a/README.md`; linked it in `workstream-a/WORKSTREAM-A-ROADMAP.md`; and updated `CURRENT-STATE.md`.
- **Coverage:** Risk/uncertainty; exposure, likelihood, impact and vulnerability; volatility, drawdown, expected loss, VaR and expected shortfall; liquidity, solvency, profitability and resilience; market/funding liquidity; leverage and exposure; maturity mismatch/refinancing; credit/counterparty and market/operational risks; concentration and correlation; systemic risk and contagion; feedback loops; buffers, redundancy and recovery; stress testing and early-warning indicators; risk transfer, insurance and hedging.
- **Reasoning safeguards:** A modelled probability is only as good as its assumptions and data. Volatility is not a complete risk measure; liquidity differs from solvency and profitability; a network connection is only a potential transmission channel until evidence supports propagation. Correlation does not prove causation, scenarios are not forecasts, and early-warning indicators do not guarantee an outcome.
- **Measurement boundary:** No current risk levels, institutional assessments or crisis predictions are asserted. Measures, thresholds and legal/regulatory definitions require context-specific validation.
- **References for later verification:** BIS/Basel Committee, IMF, Financial Stability Board, ISO 31000 and COSO resources.
- **Next action:** Proceed to **trade, supply chains and distribution networks**. Distinguish trade flows from logistics and ownership; supply-chain stages from value-chain functions; direct from indirect suppliers; physical goods from services, payments and information; inventory from throughput; bottlenecks from general scarcity; and announced contracts from completed delivery. Trace dependencies and propagation while separating documented links from inferred relationships and avoiding double-counting the same flow at multiple stages.

## 2026-10-29 — Workstream A Concept 20: business structure, ownership and corporate finance

- **Task:** Continue from accounting into legal/business structure, ownership, control and corporate financing relationships.
- **Repository review:** Checked the Workstream A roadmap, concept index, current state and preceding concept records before drafting.
- **Change:** Created `workstream-a/concepts/business-structure-ownership-and-corporate-finance.md`; indexed it in `workstream-a/README.md`; linked it in `workstream-a/WORKSTREAM-A-ROADMAP.md`; and updated `CURRENT-STATE.md`.
- **Coverage:** Business activity, brand, legal entity and group; common legal forms; owners, shareholders, directors, managers, creditors, guarantors and beneficiaries; legal/beneficial ownership; voting rights and control; corporate governance; equity and debt financing; share capital, equity value, enterprise value and cash; retained earnings and dividends; capital structure; commitment/approval/disbursement/deployment/outcome stages; mergers, acquisitions and restructuring; parent/subsidiary/affiliate/joint venture relationships; related-party transactions, guarantees and intra-group finance; insolvency, limited liability and distributable cash.
- **Reasoning safeguards:** Ownership, voting power, control, management and economic benefit are not interchangeable. A lender or guarantor is not automatically an owner. Market capitalization and enterprise value are not cash available to owners. Announced commitments do not prove disbursement or productive use. Group structures and related-party transactions are not inherently improper; claims about control, wrongdoing or beneficial ownership require specific evidence.
- **Measurement boundary:** No claims about any particular company's ownership, legal status, valuation or financing are asserted. Applicable laws, official filings and data coverage must be verified for each jurisdiction and date.
- **References for later verification:** Corporate Affairs Commission Nigeria, SEC Nigeria, Financial Reporting Council of Nigeria, IFRS and FATF beneficial-ownership guidance.
- **Next action:** Proceed to **risk, uncertainty and financial resilience**. Distinguish risk from uncertainty, volatility from risk, liquidity from solvency, leverage from exposure, expected loss from tail risk, diversification from correlation breakdown, and resilience from simple profitability. Explain how risks propagate through balance sheets, counterparties, collateral, funding markets and operational dependencies without assuming every connection causes a crisis.

## 2026-10-29 — Workstream A Concept 19: accounting, balance sheets and financial statements

- **Task:** Continue from financial markets into accounting language and the interpretation of financial statements.
- **Repository review:** Checked the Workstream A roadmap, concept index, current state and preceding concept records before drafting.
- **Change:** Created `workstream-a/concepts/accounting-balance-sheets-and-financial-statements.md`; indexed it in `workstream-a/README.md`; linked it in `workstream-a/WORKSTREAM-A-ROADMAP.md`; and updated `CURRENT-STATE.md`.
- **Coverage:** Accounting purposes and boundaries; balance sheet, income statement and cash-flow statement; accounting equation; assets, liabilities and equity; asset measurement; debt, provisions and contingencies; revenue, income, expenses and profit; accrual versus cash basis; profit versus cash flow; working capital and liquidity ratios; cash-flow categories; CapEx/OpEx; depreciation, amortization and impairment; gross/net and book/market value; entity boundaries, consolidation and related parties; audit opinions, estimates and restatements.
- **Reasoning safeguards:** Accounting values depend on recognition, measurement, reporting period and entity boundary. Equity is not cash; profit is not cash flow; debt is narrower than liabilities; EBITDA is not cash flow; consolidated accounts eliminate specified intra-group items. An audit opinion does not guarantee financial health, fraud-free operations or future performance.
- **Measurement boundary:** No current company or Nigerian accounting figures are asserted. Applicable accounting standards, official filing requirements and formal indicator specifications remain to be checked for real-world comparisons.
- **References for later verification:** IFRS/IASB, Financial Reporting Council of Nigeria, SEC Nigeria and IMF resources for government finance and national-accounting distinctions.
- **Next action:** Proceed to **business structure, ownership and corporate finance**. Distinguish legal entity from brand and business group; shareholder from director, manager, creditor and beneficial owner; ownership from control; equity financing from debt financing; share capital from enterprise value; dividends from operating expenses; mergers/acquisitions from organic growth; and parent/subsidiary accounts from group economic relationships.

## 2026-10-29 — Workstream A Concept 18: financial markets and market infrastructure

- **Task:** Continue the conceptual sequence from foreign exchange and capital flows to the organization, trading, pricing and settlement of financial claims.
- **Repository review:** Checked the Workstream A roadmap, concept index, current state and preceding concept records before drafting.
- **Change:** Created `workstream-a/concepts/financial-markets-and-market-infrastructure.md`; indexed it in `workstream-a/README.md`; linked it in `workstream-a/WORKSTREAM-A-ROADMAP.md`; and updated `CURRENT-STATE.md`.
- **Coverage:** Financial claims, instruments and securities; primary issuance and secondary trading; trading versus financing and productive investment; exchange and OTC markets; market participants/intermediaries; orders, bids, asks and order books; price discovery and valuation; market, funding and asset liquidity; turnover, depth, volume and market capitalization; execution, clearing and settlement; CCPs and netting; custody, legal/beneficial ownership and economic exposure; derivatives and leverage; infrastructure resilience and stress feedback.
- **Reasoning safeguards:** Secondary trading usually transfers existing claims rather than directly providing new cash to the issuer. Market capitalization is not cash available to a company. Trading activity does not itself prove new productive investment. Market liquidity differs from funding liquidity and solvency. Execution, clearing, settlement, custody and ownership are distinct roles or stages. Derivative notional is not automatically exposure or potential loss.
- **Measurement boundary:** No current Nigerian market capitalization, turnover, issuance, liquidity or trading values are asserted. Official market series, definitions and validation remain in Workstream B.
- **References for later verification:** IOSCO, BIS/CPMI, IFRS, Nigerian Exchange Group and Securities and Exchange Commission Nigeria.
- **Next action:** Proceed to **accounting, balance sheets and financial statements**. Distinguish assets from expenses, liabilities from costs, equity from cash, profit from cash flow, accrual from cash accounting, book value from market value, gross from net, and consolidated group accounts from separate-entity accounts. Explain how balance sheets, income statements and cash-flow statements relate without treating accounting measures as direct measures of economic welfare.

## 2026-10-29 — Workstream A Concept 17: foreign exchange, international money and global capital flows

- **Task:** Continue the conceptual sequence from inflation and interest rates to currencies, cross-border transactions and external balance sheets.
- **Repository review:** Checked the Workstream A roadmap, concept index, current state and preceding concept records before drafting.
- **Change:** Created `workstream-a/concepts/foreign-exchange-international-money-and-global-capital-flows.md`; indexed it in `workstream-a/README.md`; linked it in `workstream-a/WORKSTREAM-A-ROADMAP.md`; and updated `CURRENT-STATE.md`.
- **Coverage:** Currency and exchange-rate conventions; currency value versus purchasing power; appreciation/depreciation versus revaluation/devaluation; bilateral, nominal effective and real effective exchange rates; spot and forward transactions; currency denomination, residence and ownership; current, capital and financial accounts; gross/net flows; flow/stock reconciliation; direct, portfolio and other investment; BOP and IIP; NIIP; reserve definitions; exchange-rate pass-through; interest differentials and carry; currency mismatch; exchange-rate regimes and controls.
- **Reasoning safeguards:** A cross-border flow is not an accumulated stock. External stock changes can reflect transactions, valuation changes and other adjustments. Currency denomination, residence and nationality/ownership are separate. Forward rates are not automatically forecasts. A reserve headline or exchange-rate movement alone does not establish cause, adequacy or vulnerability.
- **Measurement boundary:** No current Nigerian exchange-rate, reserve, external-debt, capital-flow or balance-of-payments values are asserted. Official series and formal definitions remain in Workstream B.
- **References for later verification:** IMF balance-of-payments and international investment position resources, BIS statistics, CBN, NBS Nigeria and World Bank International Debt Statistics.
- **Next action:** Proceed to **financial markets and market infrastructure**. Distinguish primary issuance from secondary trading; exchanges from OTC markets; securities from intermediaries; market price from fundamental value; order flow from liquidity; clearing from settlement; custody from ownership; and market capitalization or trading turnover from new financing or productive investment.

## 2026-10-29 — Workstream A Concept 16: inflation, interest rates and purchasing power

- **Task:** Continue the conceptual sequence from government finance to prices, inflation, interest rates and real purchasing power.
- **Repository review:** Checked the Workstream A roadmap, concept index, current state and preceding concept records before drafting.
- **Change:** Created `workstream-a/concepts/inflation-interest-rates-and-purchasing-power.md`; indexed it in `workstream-a/README.md`; linked it in `workstream-a/WORKSTREAM-A-ROADMAP.md`; and updated `CURRENT-STATE.md`.
- **Coverage:** Price versus price level and price index; inflation measures; inflation, disinflation and deflation; CPI, headline/core inflation and cost-of-living limitations; weights, substitution and quality; nominal versus real income; purchasing power; nominal, real, ex-ante and ex-post interest rates; expected versus realized inflation; policy versus market rates; borrowing-cost comparisons; possible inflation mechanisms; household, fiscal and financial-market transmission; calculation relationships and evidence checklist.
- **Reasoning safeguards:** A lower positive inflation rate does not mean prices have fallen. A national CPI is not every household's cost of living. Policy rates do not mechanically determine all market rates. A coincident price change does not establish its cause. Illustrative calculations only; no current Nigerian inflation, interest-rate or wage figures are asserted.
- **Measurement boundary:** Official Nigerian CPI, inflation, wage and interest-rate series, formal definitions and data validation remain in Workstream B.
- **References for later verification:** IMF price-statistics resources, BIS statistics, Central Bank of Nigeria, NBS Nigeria and OECD price/purchasing-power resources.
- **Next action:** Proceed to **foreign exchange, international money and global capital flows**. Distinguish exchange rate from currency value and purchasing power; nominal from real effective exchange rates; appreciation from depreciation and revaluation/devaluation; spot from forward rates; currency denomination from residency; gross from net capital flows; and cross-border flows from stock holdings and valuation changes.

## 2026-10-29 — Workstream A Concept 15: government finance, taxation and public institutions

- **Task:** Continue the conceptual sequence from household economics to government revenue, taxation, expenditure, deficits, debt and public outcomes.
- **Repository review:** Checked the Workstream A roadmap, concept index, current state and prior Concept 14 note before drafting.
- **Change:** Created `workstream-a/concepts/government-finance-taxation-and-public-institutions.md`; indexed it in `workstream-a/README.md`; linked it in `workstream-a/WORKSTREAM-A-ROADMAP.md`; and updated `CURRENT-STATE.md`.
- **Coverage:** Government/public-sector boundaries; revenue, tax and non-tax receipts; assessed versus collected revenue; tax liability versus incidence; expenditure, purchases and transfers; appropriation, commitment, payment and execution; deficit, surplus and primary balance; debt stocks, borrowing, debt service and stock-flow adjustments; financing versus revenue; money creation and fiscal operations; cash, liquidity, solvency and arrears; guarantees and contingent liabilities; public investment stages and service outcomes; intergovernmental transfers; fiscal policy; transparency and evidence.
- **Reasoning safeguards:** A budget allocation is not proof of payment; payment is not proof of delivery; delivery is not proof of service outcome. Deficit and debt are distinct flow/stock concepts. Borrowing is financing, not automatically revenue. Fiscal aggregates alone do not prove mismanagement or corruption. Hypothetical example only; no current Nigerian fiscal figure is asserted.
- **Measurement boundary:** Official Nigerian fiscal series, formal definitions and data validation remain in Workstream B. Institutional boundaries, accounting basis, timing and consolidation must be checked before comparing figures.
- **References for later verification:** IMF Government Finance Statistics and Fiscal Transparency, UN System of National Accounts, IPSAS, Nigeria's Budget Office, Debt Management Office and NBS.
- **Next action:** Proceed to **inflation, interest rates and purchasing power**. Distinguish price level from inflation rate, disinflation from deflation, nominal from real interest rates, policy rates from market rates, expected from realized inflation, purchasing power from nominal income, and aggregate price indexes from individual household experience.

## 2026-10-29 — Workstream A Concept 14: labour, employment and household economics

- **Task:** Continue the conceptual sequence from national accounting to labour-market status, earnings and household resources.
- **Repository review:** Checked the Workstream A roadmap, concept index, current state and Concept 13 before drafting.
- **Change:** Created `workstream-a/concepts/labour-employment-and-household-economics.md`; indexed it in `workstream-a/README.md`; linked it in `workstream-a/WORKSTREAM-A-ROADMAP.md`; and updated `CURRENT-STATE.md`.
- **Coverage:** Work versus employment; working-age population and labour force; unemployment, underemployment and labour underutilization; unemployment, participation and employment-to-population ratios; employment types and job quality; hours; wages, earnings, compensation and labour income; nominal versus real pay; household income and disposable income; consumption, saving, assets and debt; poverty, deprivation, inequality and median versus mean; unpaid care, informality and productivity/pay relationships.
- **Reasoning safeguards:** A falling unemployment rate does not necessarily mean more people found work; interpret it with participation and employment-to-population ratios. Employment does not establish job quality. Loans and asset sales can generate cash without being income. Nominal wage growth does not guarantee higher purchasing power. Productivity gains do not mechanically determine wages. No current Nigerian labour, wage or poverty figure is asserted.
- **Measurement boundary:** Official Nigerian series selection, calculations, comparability and validation remain in Workstream B. The note distinguishes statistical definitions from everyday language and flags framework changes.
- **References for later verification:** ILO labour statistics, OECD income distribution, World Bank Poverty and Inequality Platform, UN System of National Accounts and Nigeria's NBS.
- **Next action:** Proceed to **government finance, taxation and public institutions**. Distinguish government revenue from tax revenue, expenditure from transfers, deficit from debt, borrowing from financing, fiscal balance from cash position, public debt from contingent liabilities, and budget appropriations from actual spending and service outcomes.

## 2026-10-29 — Workstream A Concept 13: national income, GDP and economic accounting

- **Task:** Continue the conceptual sequence from markets and prices into national output and economic accounting.
- **Repository review:** Checked the Workstream A roadmap, concept index, current state and Concept 12 before drafting.
- **Change:** Created `workstream-a/concepts/national-income-gdp-and-economic-accounting.md`; indexed it in `workstream-a/README.md`; linked it in `workstream-a/WORKSTREAM-A-ROADMAP.md`; and updated `CURRENT-STATE.md`.
- **Coverage:** GDP and the production boundary; final versus intermediate goods; value added and double counting; production, expenditure and income approaches; GDP versus GNI, NNI, household income, money stocks and wealth; nominal versus real GDP and GDP deflator versus CPI; per-capita GDP; expenditure components; sector shares versus growth and contributions; revisions and uncertainty; welfare limitations.
- **Reasoning safeguards:** GDP is a production flow, not national wealth or money supply. “Investment” in the expenditure identity means national-accounting capital formation, not every financial asset purchase. GDP is not a complete welfare measure. A statistical revision does not itself establish manipulation. The illustrative bakery example is not empirical data.
- **Measurement boundary:** The note explicitly leaves official Nigerian series selection, operational definitions and calculation rules to Workstream B's Real GDP Growth specification. No current Nigerian GDP figure or growth rate is asserted.
- **References for later verification:** UN System of National Accounts, OECD National Accounts, IMF data resources, World Bank World Development Indicators and Nigeria's National Bureau of Statistics.
- **Next action:** Proceed to **labour, employment and household economics**. Distinguish labour force, employment, unemployment, underemployment, participation, working hours, wages, compensation, labour income, household disposable income, consumption, poverty and informal work. Keep conceptual definitions separate from Workstream B's indicator choices and official Nigerian series.

## 2026-10-29 — Workstream A Concept 12: markets, prices and exchange

- **Task:** Continue the conceptual sequence by explaining how markets organize exchange and how prices function, without treating price, value, cost, supply and demand as interchangeable.
- **Repository review:** Checked the Workstream A concept index, master roadmap, current state and Concept 11 before drafting.
- **Change:** Created `workstream-a/concepts/markets-prices-and-exchange.md`; indexed it in `workstream-a/README.md`; linked it in `workstream-a/WORKSTREAM-A-ROADMAP.md`; and updated `CURRENT-STATE.md`.
- **Coverage:** Market boundaries and exchange; transaction, quoted and reference prices; price versus cost/value; nominal, real and relative prices; supply versus quantity supplied; demand versus quantity demanded; curve movements versus shifts; equilibrium and disequilibrium; competition, market power and bargaining; financial-market price discovery, bid/ask, spreads and liquidity; market failures, externalities and price-signal limitations.
- **Reasoning safeguards:** A price movement alone does not identify its cause. Market concentration alone does not prove abusive conduct. Model equilibrium does not establish fairness or social optimality. Financial asset prices do not directly measure current output or productive capacity. No current Nigerian price, inflation, concentration or FX arbitrage claim is asserted.
- **References for later verification:** OpenStax Principles of Economics, OECD Competition, CPI methodology resources, SEC Nigeria, CBN and NBS Nigeria.
- **Next action:** Proceed to **national income, GDP and economic accounting**, beginning with the difference between output, value added, GDP, income and expenditure; nominal versus real GDP; final versus intermediate goods; and the production, expenditure and income approaches. Keep the conceptual note separate from Workstream B's formal indicator definitions and selected Nigerian series.

## 2026-10-29 — Workstream A Concept 11: investment, saving, financial markets and capital allocation

- **Task:** Continue from Concept 10 to distinguish saving, financial investment, real investment, capital formation and the stages of capital allocation.
- **Repository review:** Re-read the Workstream A roadmap, concept index, current state and Concepts 9–10 before drafting.
- **Change:** Created `workstream-a/concepts/investment-saving-financial-markets-and-capital-allocation.md`, indexed it in `workstream-a/README.md`, linked it in `workstream-a/WORKSTREAM-A-ROADMAP.md`, and updated `CURRENT-STATE.md`.
- **Coverage:** Saving as a flow versus accumulated savings as a stock; financial investment versus national-accounting capital formation; primary versus secondary markets; capital allocation; commitment, approval, financial close, disbursement, deployment and outcome; financial instruments; return, yield, risk, valuation, liquidity and time horizon; household, SME, fund and government examples.
- **Reasoning safeguards:** Buying an existing financial claim does not automatically create new productive assets. Commitments and disbursements are not proof of deployment or impact. Asset-price increases do not by themselves establish growth in productive capacity. Definitions of investment vary across finance, business practice and national accounts. No Nigerian investment flow, savings rate, market return or capital-formation estimate is asserted.
- **Research basis:** The note links to UN System of National Accounts, OECD national accounts, IMF balance-of-payments guidance, SEC Nigeria, NGX and CBN resources for later source-specific verification.
- **Next action:** Develop the connected concept group **markets, prices and exchange**. Distinguish market from marketplace, price from value, nominal from real price, supply from quantity supplied, demand from quantity demanded, market clearing from equilibrium, competition from market power, and financial-asset prices from prices of goods and services.

## 2026-10-29 — Workstream A Concept 10: credit, debt, banking and financial intermediation

- **Task:** Continue from Concept 9 and establish the conceptual base for lending, banking, debt and credit allocation.
- **Repository review:** Re-read the Workstream A roadmap, concept index, current state and Concept 9 before drafting.
- **Change:** Created `workstream-a/concepts/credit-debt-banking-and-financial-intermediation.md`, indexed it in `workstream-a/README.md`, updated the current-progress statement in `workstream-a/WORKSTREAM-A-ROADMAP.md`, and updated `CURRENT-STATE.md`.
- **Coverage:** Credit and debt; debt stock versus borrowing and repayment flows; principal versus interest; loan balance-sheet entries; commercial-bank deposit creation; customer deposits versus central-bank reserves; interbank settlement; repayment and write-off; credit risk, collateral, interest costs, leverage, debt sustainability, intermediation and allocation; household, SME, bank and government examples.
- **Reasoning safeguards:** Credit creation does not imply unlimited lending. Deposits and reserves are distinct. Borrowing does not automatically increase net worth. A loan balance alone does not establish productive investment or economic benefit. Simplified examples are hypothetical; no Nigerian credit, rate, default or debt-sustainability statistic is asserted.
- **Research basis:** The note links to BIS credit statistics and Basel materials, Bank of England's explanation of modern money creation, IMF monetary/financial statistics guidance, and CBN as a primary source for later Nigeria-specific verification.
- **Next action:** Develop the connected concept group **investment, saving, financial markets and capital allocation**. Distinguish saving from investment; financial investment from productive-asset formation; primary issuance from secondary-market trading; investment commitments from deployment; risk, return, valuation and liquidity; and household, firm, fund and national-accounting perspectives.

## 2026-10-29 — Workstream A Concept 9: money, wealth, capital and financial resources

- **Task:** Establish core distinctions before moving into credit, debt, banking and financial intermediation.
- **Repository review:** Re-read the Workstream A roadmap and concept index, current state, and prior concept on capital formation before drafting.
- **Change:** Created `workstream-a/concepts/money-wealth-capital-and-financial-resources.md`, indexed it in `workstream-a/README.md`, marked it in `workstream-a/WORKSTREAM-A-ROADMAP.md`, and updated `CURRENT-STATE.md`.
- **Coverage:** Functions of money; currency, cash, deposits, payment instruments and reserves; wealth/net worth and balance sheets; assets and liabilities; income, saving and wealth; productive, financial, regulatory, human, social and natural capital; funding, financing, investment, commitments, disbursements and deployment; liquidity versus solvency; household, SME, bank and national-economy examples; common confusions and measurement checklist.
- **Reasoning safeguards:** Money, wealth, income and capital are not interchangeable. A bank deposit is an asset for a depositor and a liability for a bank. Borrowing is not automatically income or net-wealth creation. Buying a secondary-market share does not by itself create a productive asset. Financial claims and counterpart liabilities must be handled carefully when aggregating sectors. Liquidity and solvency answer different questions. Examples are hypothetical; no Nigerian monetary or national-wealth estimate is asserted.
- **Research basis:** The note points to BIS monetary/financial statistics, IMF monetary and financial statistics guidance, the UN System of National Accounts, the IFRS Conceptual Framework and the CBN as primary references for later series-specific verification.
- **Next action:** Develop the connected concept group **credit, debt, banking and financial intermediation**. Distinguish credit from money, loans from deposits, debt stocks from new borrowing and debt-service flows, bank balance-sheet expansion from net wealth creation, interest from principal repayment, and credit allocation from productive investment. Treat commercial-bank money creation and central-bank reserves with careful institutional definitions rather than simplified “banks lend out deposits” explanations.

## 2026-10-29 — Workstream A Concept 8: capital formation, depreciation, maintenance and replacement

- **Task:** Continue the concept sequence from productivity and productive capacity.
- **Repository review:** Re-read the Concept 7 note, Workstream A index and roadmap, and current state before drafting.
- **Change:** Created `workstream-a/concepts/capital-formation-depreciation-maintenance-and-replacement.md`, indexed it in `workstream-a/README.md`, extended `workstream-a/WORKSTREAM-A-ROADMAP.md`, and updated `CURRENT-STATE.md`.
- **Coverage:** Capital formation and GFCF; gross versus net capital formation; produced assets versus financial claims; business capital expenditure and operating expenditure; depreciation versus national-accounts consumption of fixed capital; maintenance, repairs, replacement and expansion; inventory; existing-asset transfers; savings, financing and financial investment; capital stock and capital services.
- **Reasoning safeguards:** A purchase of shares, a loan, saving, and productive-asset creation are different transactions. Business depreciation is not a cash reserve and need not equal national-accounts CFC. Buying an existing asset may change ownership without adding an equivalent amount of new productive assets to the economy. An investment announcement is not proof of delivery or productive operation. Numerical examples are hypothetical; no Nigerian capital-formation estimate is made.
- **Research basis:** The concept note references the UN System of National Accounts, OECD definitions and capital-measurement material, and IFRS IAS 16 and IAS 2. Formal classification must follow the applicable accounting or national-accounting framework.
- **Next action:** Begin the core group **money, wealth, capital and financial resources**. Establish careful distinctions among money/currency/deposits, assets/liabilities, wealth/net worth, productive capital, financial capital, income, saving, financing and liquidity. Use household, SME, bank and national-accounting examples without assuming that every measure can be summed into one total.

## 2026-10-29 — Workstream A Concept 7: productivity and productive capacity

- **Task:** Continue the production-linked conceptual sequence after Concept 6 (value added, income distribution and profit).
- **Repository review:** Re-read Concept 6, the Workstream A roadmap, and current state before drafting. The sequence now connects production, output and intermediate inputs, value/usefulness, costs/prices, revenue/receipts, value added/profit, and productivity.
- **Change:** Created `workstream-a/concepts/productivity-and-productive-capacity.md`, added it to `workstream-a/README.md`, updated `workstream-a/WORKSTREAM-A-ROADMAP.md`, and updated `CURRENT-STATE.md`.
- **Coverage:** Labour productivity per hour and per worker, capital productivity, multifactor productivity, unit labour cost, public-service productivity, productive capacity and utilisation; illustrative calculations; quality and measurement boundaries; potential drivers; and implications for costs, prices, profit and living standards.
- **Evidence and reasoning safeguards:** Productivity is an output/input relationship, not a synonym for total output or worker effort. Labour productivity is a partial measure. Multifactor productivity depends on the input framework and its residual is not automatically pure technology. Higher productivity does not guarantee higher wages, lower prices or more profit. Numerical examples are hypothetical and do not estimate Nigerian productivity.
- **Research basis:** OECD and ONS productivity guidance and BLS introductory materials are cited in the concept note. Formal indicators require a source-specific definition, data series, units, price/volume basis, coverage, and revision policy.
- **Documentation maintenance:** Cleaned the Workstream A index entry for Concept 6, which had accumulated descriptions belonging to several preceding concepts; each concept now has a concise entry.
- **Next action:** Create Concept 8 on capital formation, depreciation, maintenance and replacement. Distinguish investment in produced assets from financial investment and purchases of existing assets; explain gross/net capital formation, fixed assets, inventories, depreciation/consumption of fixed capital, and how capital services relate to productivity.

## 2026-10-29 — Workstream A Concept 6: value added, income distribution and profit

- **Task:** Continue the production-linked conceptual sequence.
- **Repository check:** Re-read Concept 5 and the Workstream A roadmap before drafting the next concept.
- **Change:** Created `workstream-a/concepts/value-added-income-distribution-and-profit.md`, indexed it in `workstream-a/README.md`, updated `workstream-a/WORKSTREAM-A-ROADMAP.md`, and updated `CURRENT-STATE.md`.
- **Conceptual coverage:** Gross and net value added; output minus intermediate consumption; consumption of fixed capital; trade-margin treatment for retailers; compensation of employees; production taxes less subsidies; operating surplus and mixed income; company profit measures; supply-chain contributions; and the relationship between value added and GDP.
- **Key safeguards:** Revenue, GVA, NVA, gross profit, operating surplus, operating profit, net profit and cash flow are not interchangeable. Company revenue should not simply be summed to estimate GDP. Measurement of income distribution does not itself establish fairness, market power or causation.
- **Research basis:** UN System of National Accounts, OECD Understanding National Accounts, Nigeria NBS GDP methodology, and IFRS Conceptual Framework. Numerical examples are hypothetical; this note is not a complete national-accounts reconciliation or formal indicator specification.
- **Next action:** Develop Concept 7 on productivity: distinguish labour productivity, capital productivity, multifactor/total factor productivity, output per worker versus per hour, levels versus growth, and measurement limitations. Then investigate capital formation and the difference between investment expenditure, capital stock and financial investment.

## 2026-10-29 — Workstream A Concept 5: revenue, income and receipts

- **Task:** Continue the production-linked conceptual sequence and record the next actions on GitHub.
- **Repository check:** Re-read Concept 4 and the Workstream A roadmap before adding the next concept. The current sequence distinguishes production/output, value/usefulness, costs/prices, and now the timing and accounting of sales and cash.
- **Change:** Created `workstream-a/concepts/revenue-income-and-receipts.md`, indexed it in `workstream-a/README.md`, added it to `workstream-a/WORKSTREAM-A-ROADMAP.md`, and updated `CURRENT-STATE.md`.
- **Conceptual coverage:** Sales, revenue recognition, income and earnings, cash receipts, receivables, payables, prepayments, profit, gross margin, cash flow, cash balances, household income and national-accounting aggregates.
- **Key safeguards:** A loan receipt is not ordinary sales revenue; collecting a receivable is not automatically a second sale; profit is not cash in the bank; a profitable entity may still face a liquidity problem; national-income aggregates cannot be inferred by summing arbitrary business revenue or cash inflows.
- **Research basis:** References include IFRS 15, the IFRS Conceptual Framework, IAS 7, the UN System of National Accounts, and Nigeria NBS GDP methodology. Specific recognition depends on the applicable standard, contract and transaction.
- **Evidence boundary:** All numerical examples are hypothetical. The note is conceptual and does not provide accounting advice or formal Workstream B indicator specifications.
- **Next action:** Develop a dedicated note distinguishing value added from profit and income distribution, then examine productivity and capital formation. Preserve links among these concepts rather than treating each as an isolated glossary entry.

## 2026-10-29 — Workstream A Concept 4: costs and prices

- **Task:** Continue the production-linked conceptual sequence and record the next obvious actions.
- **Repository check:** The existing production note and Concepts 2–3 remain present. Concept 3 covers usefulness, willingness to pay, observed price, exchange value, value added and welfare valuation.
- **Change:** Created `workstream-a/concepts/costs-and-prices.md`, indexed it in `workstream-a/README.md`, updated `workstream-a/WORKSTREAM-A-ROADMAP.md`, and updated `CURRENT-STATE.md`.
- **Conceptual coverage:** Resource/economic cost, accounting cost, explicit/implicit cost, opportunity cost, private/social cost, fixed/variable, total/average/marginal, direct/indirect, sunk/avoidable/incremental, replacement and financing costs; price types and comparability; retailer example; price formation; nominal versus real prices.
- **Reasoning safeguards:** Cost categories depend on perspective, decision and time horizon. Price is not automatically cost, usefulness, profit or social cost. A listed/reference price is not automatically an executable transaction price. Examples use hypothetical figures and do not estimate actual Nigerian market conditions.
- **Research basis:** Introductory references include OpenStax Principles of Economics 3e, OECD Understanding National Accounts, and the UN System of National Accounts. The note distinguishes general economic cost concepts from national-accounting concepts.
- **Next action:** Create Concept 5 on revenue, income and receipts, explicitly separating sales, revenue recognition, income earned, cash receipts, receivables/payables, prepayments, profit and cash flow. Then deepen value added versus profit, productivity, and capital formation.
 
## 2026-10-29 — Workstream A Concept 3: economic value, usefulness and exchange value

- **Task:** Continue the production-linked sequence and document the next concept plus the next actions on GitHub.
- **Repository check:** Re-read the existing production concept and Concept 2 (Output and Intermediate Inputs) before adding a new note. The production note and its audit remain present; Concept 2 distinguishes output from sales/revenue/cash receipts, intermediate consumption from fixed assets, and gross value added from profit.
- **Change:** Created `workstream-a/concepts/economic-value-usefulness-and-exchange-value.md`, indexed it in `workstream-a/README.md`, added the next action to `workstream-a/WORKSTREAM-A-ROADMAP.md`, and updated `CURRENT-STATE.md`.
- **Conceptual focus:** Separate usefulness, willingness to pay, observed transaction price, exchange value, accounting value, value added, asset valuation and welfare value. Clarify that price does not automatically measure full customer benefit, profit or wider social effects, and that welfare values should not be added to national-accounting measures without a defensible framework.
- **Research basis:** The concept note references the UN 2025 System of National Accounts, OECD material on national accounts and economic welfare, and UK ONS natural-capital accounting principles. Claims are scoped to the stated valuation framework; examples are illustrative rather than empirical.
- **Evidence boundary:** This is a conceptual note, not a complete theory of value, a universal monetary valuation method, proof of demand for an information service, or a Workstream B indicator specification.
- **Next action:** Investigate costs and prices: distinguish resource cost, accounting cost, opportunity cost, market price, marginal cost and price-setting mechanisms. Then proceed to revenue, income and receipts, followed by deeper value-added/profit distinctions, productivity and capital formation.

## 2026-10-29 — Workstream A production audit and Concept 2 added

- **Task:** Continue the documented Conceptual Foundations Roadmap from the existing production note.
- **Review:** Audited `workstream-a/concepts/production.md`. It already explains goods/services, usefulness versus GDP inclusion, production-chain examples, output/value added/profit distinctions, and labour productivity. Its main open gaps include a sharper treatment of output versus sales/revenue, intermediate inputs versus fixed assets, inventory timing, gross versus net value added, and sourced national-accounting valuation rules.
- **Change:** Added a roadmap audit section to the production note rather than rewriting it. Created `workstream-a/concepts/output-and-intermediate-inputs.md` and indexed it from `workstream-a/README.md`.
- **Research basis:** Consulted the UN Statistics Division's System of National Accounts material, OECD explanation of value added and intermediate consumption, and Nigeria NBS GDP methodology. These sources support the distinction between output and intermediate consumption, the role of fixed assets and consumption of fixed capital, and Nigeria's use of trade margins for trade-sector output. Sector-specific rules and full valuation treatment still require care.
- **Key conceptual conclusions:** Output is not automatically the same as sales or cash received; purchases do not equal intermediate consumption in every period; fixed assets differ from inputs used up in production; gross value added equals output less intermediate consumption under the applicable valuation conventions; retailer resale value is not all newly produced output by the retailer.
- **Evidence boundary:** The worked bakery, retailer and production-chain figures are hypothetical. This is a conceptual note, not a formal Workstream B measurement specification or business accounting guide.
- **Next action:** Continue the production-linked sequence with economic value/usefulness and then costs/prices, followed by revenue/income/receipts, value added, profit, productivity, and capital formation.

## 2026-10-29 — Workstream A conceptual foundations roadmap documented

- **Trigger:** The project owner asked to preserve the full terminology inventory and staged investigation roadmap on GitHub before continuing the conceptual work.
- **Repository review:** Reviewed the project overview, current state, research log, decision register, Workstream A index, and existing `workstream-a/concepts/production.md`.
- **Baseline:** Production is already documented as a living concept note covering goods and services, usefulness versus GDP inclusion, costs/prices, output, intermediate consumption, value added, profit, and labour productivity. Its questions remain open; it should be extended rather than rewritten from scratch.
- **Change:** Created `workstream-a/WORKSTREAM-A-ROADMAP.md`, documenting the purpose, 25-group master terminology inventory, staged investigation sequence, concept-note documentation standard, reasoning safeguards, links to Workstreams A–E, immediate next actions, and completion criteria. Linked the roadmap from `workstream-a/README.md` and recorded the status in `CURRENT-STATE.md`.
- **Scope safeguards:** The inventory is a planning map, not 25 new workstreams or a claim that all terms have been researched. Workstream B retains responsibility for formal measurement specifications. The Global Financial System Exploration Map remains a complementary cross-workstream index; no global aggregate is calculated by this roadmap. ECAI remains set aside unless explicitly resumed.
- **Next action:** Audit the existing production note for gaps, then continue with output and intermediate inputs, economic value/usefulness, costs and prices, revenue/income/receipts, value added, profit, productivity, and capital formation. After that, study money, wealth, capital, assets, liabilities and equity/net worth as a connected foundational set.

## 2026-10-29 — ECAI foundational literature synthesis 001

- **Task:** Continue Stage 1 of the ECAI research programme.
- **Change:** Created `ECAI-LITERATURE-SYNTHESIS-001.md` and linked it from `README.md`; updated `CURRENT-STATE.md`.
- **Research areas reviewed:** Consumer detriment and consumer-policy measurement; political consumerism; boycott versus buycott; shareholder-wealth effects of boycotts; collective action and institutional design; input-output / global value-chain analysis limitations; evaluation criteria and causal contribution.
- **Initial evidence-based conclusions:** (1) Political consumerism research documents participation but does not by itself establish final institutional impact. (2) One US study of 125 boycotts reports negative average target shareholder-wealth effects, which must not be equated with policy or social outcomes. (3) Boycott and buycott behaviour should be measured separately. (4) Collective action is context-dependent and requires attention to governance, incentives, monitoring, and fairness. (5) Input-output tables can support aggregate tracing but not every firm- or transaction-level claim. (6) Evaluation should distinguish inputs, outputs, outcomes, broader impacts, unintended effects, and distribution across groups.
- **Limitations:** This is a selective, targeted initial synthesis—not a systematic review, exhaustive bibliography, or validation of ECAI as a unified framework. International evidence transfer to Nigeria remains an open question.
- **Next action:** Expand and verify literature on campaign effectiveness, political economy and market power, collective institutions, economic-network tracing, and causal evaluation; then develop the Stage 2 consequence-tracing methodology.

## 2026-10-29 — Economic Consequence and Agency Intelligence documented

- **Trigger:** The project owner chose to focus on the combined direction: understanding the consequences of people's economic choices, comparing alternatives, and identifying evidence-based ways individuals or groups may influence outcomes.
- **Repository review:** Reviewed the project overview, current state, research methodology, Footprint Intelligence architecture, Global Financial System Exploration Map, research log, and decision register to preserve the existing A–E architecture and avoid duplicate frameworks.
- **Finding:** Consumer economics and welfare, political consumerism, collective action, economic networks and supply chains, economic democracy, and impact evaluation provide established foundations. Their integration into one ECAI framework is a proposal, not an established or validated discipline.
- **Change:** Added `ECAI-FOUNDATION.md` with a provisional definition, operating model, consequence and agency layers, research questions, source and inference safeguards, comparison criteria, relationship to Lifeconomist, staged research programme, and initial source trail. Linked it from `README.md` and recorded the status in `CURRENT-STATE.md`.
- **Scope safeguards:** ECAI is a cross-cutting research application, not a sixth workstream, product, boycott platform, universal ethical score, or financial trading strategy. Market or valuation effects are not treated as proof of institutional policy change or beneficial social outcomes. No preferred intervention or commercial direction has been selected.
- **Evidence status:** Initial concept synthesis and source trail only. The sources listed in the document are starting points for review, not a completed literature review or comprehensive verification.
- **Next action:** Continue Stage 1, the foundational literature synthesis, then develop the consequence-tracing methodology and compare documented cases before recommending a practical direction.

# Research Log

## 2026-10-28 — Global Financial System Exploration Map established

- **Trigger:** The project owner clarified that the intended inquiry is broad: explore global wealth, money, credit, capital, ownership, liabilities, flows, institutions, governments, countries, markets, and possible applications without prematurely selecting one focus.
- **Repository review:** Re-examined the project overview, current state, methodology, decision register, Workstream A concept note and index, Workstream B real-GDP draft, Footprint Intelligence architecture, Workstream E architecture, and FX programme/source assessment.
- **Finding:** The project already has a cross-workstream method for concepts, measurement, monitoring, footprint investigation, and economic application. The existing six core indicator candidates and four-layer economic model should remain intact. The new need is a broad exploration index connecting possible domains and questions—not a new workstream or immediate expansion of core indicators.
- **Change:** Added `GLOBAL-FINANCIAL-SYSTEM-EXPLORATION-MAP.md` as a provisional, open-ended map of financial domains, analytical views, accounting safeguards, candidate source families, research questions, possible applications, and initial milestones. Linked it from `README.md` and recorded it in `CURRENT-STATE.md`.
- **Scope safeguards:** No current global total is asserted. Candidate source families are not yet a completed source audit. Stocks and flows, money and wealth, assets and liabilities, transactions and valuation changes, commitments and deployed funds must remain distinct. Avoid double-counting and do not force incompatible statistics into one global equation.
- **Status:** Documentation and research planning only. No new data were ingested and no global financial aggregate or causal model was validated.
- **Next action:** Build a candidate data-source and measurement register; verify actual series, definitions, coverage, units, dates, revisions, and access conditions before calculating or combining figures.

## 2026-10-28 — Interconnected Reality and Layered Investigation integrated into shared methodology
- **Trigger:** The project owner articulated a preference for understanding connected systems and present-day transmission across disciplines, then highlighted layered structures and observable physical evidence as a general investigative insight.
- **Repository review:** Reviewed `README.md`, `RESEARCH-METHODOLOGY.md`, `FOOTPRINT-INTELLIGENCE-ARCHITECTURE.md`, `WORKSTREAM-E-ARCHITECTURE.md`, `CURRENT-STATE.md`, `DECISION-REGISTER.md`, the Workstream A index and production concept note, the real-GDP measurement draft, and the FX programme.
- **Finding:** The project already contains the Reality-First Principle, cross-workstream feedback, top-down and bottom-up footprint investigation, entity/relationship/dependency mapping, transmission mechanisms, triangulation, alternative explanations, and uncertainty rules. A separate new workstream or parallel standalone framework would duplicate existing architecture.
- **Change:** Integrated interconnected reality and layered investigation into the existing Reality-First section of `RESEARCH-METHODOLOGY.md`; clarified the specialized layer/flow/observable-point process in `FOOTPRINT-INTELLIGENCE-ARCHITECTURE.md`; updated the overview and current-state index to point to these authoritative locations.
- **Guardrails:** Connections are investigated when relevant, not assumed universally; a trace is not proof; each material causal link needs support; roles such as owner, operator, funder, intermediary, and beneficiary must not be conflated; current evidence is not assumed complete; the future is not treated as perfectly knowable.
- **Status:** Methodology/documentation change only. This does not mean the proposed Footprint Intelligence capability is implemented, nor does it validate any particular cross-domain hypothesis.
- **Next action:** Use the shared method in future investigations and revisit it only if practical work reveals a specific gap or duplication.

## 2026-10-13 — Initial workspace
- **Goal:** Establish durable records for the Economic State Transition Model.
- **Completed:** Project overview, current state, methodology, decision register, and measurement templates.
- **Key result:** The next research task is to operationally define Real GDP growth.
- **Open questions:** Initial test economy; preferred data source; frequency and historical window.
- **Next action:** Specify Indicator 1 before collecting observations for classification.

## 2026-10-27 — FX Opportunity Intelligence Programme initiated
- **Workstream:** E — Opportunity Intelligence and Economic Application.
- **Goal:** Establish a durable, broad investigation plan for foreign-exchange opportunities before committing to a trading strategy or risking capital.
- **Completed:** Added `workstream-e/fx/FX-OPPORTUNITY-INTELLIGENCE-PROGRAMME.md` and updated `CURRENT-STATE.md`.
- **Scope:** Mathematical cross-rate/network consistency; economic connections and transmission; information/event timing; conversion frictions and market access; fully funded currency rotation; broker-based FX products as a separate track; and potential FX intelligence products/services.
- **Decision principle:** Global investigation with Nigeria-specific access and business questions; public/historical data and simulations first; no use of the available $20 for initial tests.
- **Current evidence status:** Programme plan only. No executable arbitrage, predictive pattern, trading strategy or commercial service has been validated.
- **First practical task:** Specify and hand-check a three-currency cross-rate calculation, then define the data needed to evaluate bid/ask executable discrepancies.
- **Open questions:** Reliable low-cost historical bid/ask data; quote conventions and timestamps; realistic costs and provider access; measurable economic mechanisms; customer-validated FX problems.
- **Next action:** Build the first cross-rate calculation specification and source register, then record the initial evidence and results in the FX programme folder.

## 2026-10-27 — FX cross-rate consistency exercise 001
- **Goal:** Validate quote conventions and calculation steps before using real market observations.
- **Completed:** Added `workstream-e/fx/FX-CROSS-RATE-EXERCISE-001.md` with synthetic EUR/USD, USD/JPY and EUR/JPY quotes, implied midpoint calculation, both executable loop directions and a minimum real-quote data schema.
- **Result:** Synthetic implied EUR/JPY midpoint was approximately 164.9600 versus a direct midpoint of 165.10. When bid/ask sides were used for each loop, USD 1 returned approximately USD 0.999818 in one direction and USD 0.998125 in the other, before additional fees. Neither loop was profitable in this example.
- **Evidence status:** Calculation method demonstrated with invented data only. No current market discrepancy or trading opportunity was tested.
- **Key lesson:** A midpoint discrepancy is not proof of executable arbitrage; quote direction, bid/ask, timestamps, transaction size, provider access and all costs matter.
- **Next action:** Assess accessible historical FX data sources and determine whether they provide bid/ask quotes, timestamps and sufficient pair coverage. Keep reference/mid data distinct from executable quotes.

## 2026-10-27 — FX data source assessment 001
- **Goal:** Identify accessible historical reference data for cross-rate and network tests while preserving the distinction between reference rates and executable quotes.
- **Completed:** Added `workstream-e/fx/FX-DATA-SOURCE-ASSESSMENT-001.md`, screening ECB, Bank of Canada, CBN NFEM and FXAPI.
- **Initial judgement:** ECB and Bank of Canada are candidates for official daily reference-rate analysis; CBN NFEM is useful for Nigeria-specific official-market context; FXAPI may be convenient for low-cost prototyping but provides mid-market reference data, not executable bid/ask quotes.
- **Key limitation:** These sources, as reviewed, do not establish executable triangular arbitrage. Real execution analysis requires time-aligned bid/ask quotes, trade size, access conditions and all-in costs.
- **Evidence status:** Desk review of source descriptions only; sample data have not yet been ingested or independently reconciled.
- **Next action:** Inspect a small overlapping sample of reference rates, verify pair orientation and cross-rate formulas, and separately investigate whether accessible executable bid/ask data can be obtained lawfully from Nigeria.


## 2026-10-30 — Workstream B follow-up: Q2 2026 GDP release access and headline cross-check

- **Task:** Continue the ordered Real GDP Growth evidence audit by attempting direct inspection of the NBS Q2 2026 release package before comparing quarterly vintages.
- **Catalogue check:** Reconfirmed the NBS catalogue lists a 1.07 MB ZIP dated 2026-08-31 containing `Q2_2026_GDP_Report_.pdf` and `Q2 2026 GDP_w.xlsx`.
- **Access limitation:** Direct retrieval of the ZIP failed in the available execution environment, and the web-open route could not retrieve the binary file. No claim is made that the workbook was inspected; workbook-level validation remains incomplete.
- **Headline cross-check:** Public reporting of the NBS release gives Q2 2026 real GDP growth of 4.43% year-on-year, compared with 3.89% in Q1 2026 and 4.23% in Q2 2025. The 0.54 percentage-point rise from Q1 to Q2 is a change in the year-on-year growth rate, not quarter-on-quarter output growth. These reported values do not replace a direct workbook check.
- **Change:** Added an interim validation table and explicit retrieval limitation to [the GDP evidence audit](03-measurement/01-real-gdp-growth-evidence-audit.md), and updated [CURRENT-STATE.md](CURRENT-STATE.md).
- **Sources:** [NBS GDP catalogue and release package](https://microdata.nigerianstat.gov.ng/index.php/catalog/147/related-materials); [Voice of Nigeria, 1 September 2026](https://von.gov.ng/nigerias-gdp-growth-accelerates-to-4-43-in-q2-2026/); [Reuters, 31 August 2026](https://www.reuters.com/world/africa/nigerias-q2-gdp-growth-443-yy-stats-office-2026-08-31/).
- **Next action:** Obtain the actual workbook through a retrievable route, inspect sheets/labels/period coverage/blank cells/units/notes, reconcile the 4.43% headline, and only then compare historical observations across the Q1 2026 and earlier release vintages.


## 2026-11-18 — 2025 System of National Accounts (2025 SNA) study initiated

- **Purpose:** Begin a structured study of the 2025 SNA, first understanding the standard itself before country implementation or Lifeconomist application.
- **Repository review:** Checked the existing README, Current State, Research Log, and continuity protocol. No existing dedicated 2025 SNA study checkpoint was found.
- **Source identification:** The user inspected the Zotero `lifeconomist → research methods and standards` collection. The webpage record is item `8NNMWJ7A`; a separate `2025_SNA_Pre-edit.pdf` exists in the collection but is not attached as a child of that webpage record. Zotero reports indexed text for 100 of 1,260 pages. The PDF lists the 2025 title, five collaborating institutions, ISBN 978-92-1-003541-5, and publication symbol ST/ESA/STAT/SER.F/2/Rev.6. These Zotero details are user-reported; no Zotero records or attachments were changed.
- **New artifact:** Added [2025 SNA Study and Resumption Checkpoint](2025-SNA-STUDY-AND-RESUMPTION-CHECKPOINT.md), recording the study purpose, official sources, Zotero audit, agreed sequence, actual progress, open issues, and exact next action.
- **Work completed:** An introductory orientation discussed the SNA as an integrated international conceptual/accounting framework; its broad scope; flows versus stocks; limitations; and seven-part/39-chapter organization. This is preliminary orientation only—not systematic study of Chapter 1, a chapter-by-chapter study, or an implementation assessment.
- **Next action:** Study the economic universe of the SNA using the official standard: economic activities and units, institutional units and establishments, transactions and other flows, assets and liabilities, and the links between flows, stocks, and balance sheets.
- **Status:** Early study in progress. Do not restart the introductory orientation on return; verify the checkpoint and continue from the exact next action. Do not jump ahead to Nigeria implementation or Lifeconomist application.


## 2026-11-18 — 2025 SNA study: initial economic-universe lesson documented

- **Task:** Record the actual progress of the introductory study and establish a precise resumption point before moving to the next lesson.
- **Work completed:** Introduced the SNA's economic universe, including production, institutional units, households, enterprises, establishments, industries, transactions, other flows, assets, liabilities, stocks, and balance sheets. The teaching discussion used introductory paraphrases and a simplified machinery stock-reconciliation example.
- **Source discipline:** Chapter 5 paragraphs 5.2 and 5.4–5.5 and Chapter 6 paragraphs 6.1–6.2 and 6.5 were identified as relevant starting points. These concepts were introduced, not exhaustively read or formally validated. Exact definitions, boundaries, exceptions, classifications and accounting rules remain open. The lesson must not be represented as completion of Chapters 4, 5 or 6.
- **Documentation:** Updated [the 2025 SNA Study and Resumption Checkpoint](2025-SNA-STUDY-AND-RESUMPTION-CHECKPOINT.md) with the lesson summary, limitations, open issues and exact next action. Updated [Current State](CURRENT-STATE.md) to reflect the actual progress.
- **Next action:** Study Chapter 4 in detail, beginning with stocks and flows, transactions and other flows, opening and closing balance sheets, changes in asset/liability values and volumes, economic ownership, and time of recording. Work through the official 2025 SNA in manageable lessons; do not jump ahead to Nigeria implementation or Lifeconomist application.
- **Status:** Introductory learning and continuity documentation only. No SNA chapter has yet been marked complete, and no Lifeconomist measurement or architecture changes have been made.


## 2026-11-18 — 2025 SNA study: Chapter 4 Lesson 1 — stocks and flows

- **Task:** Clarify the first knowledge-check question the user could not answer, document the completed lesson, and preserve an exact resumption point before continuing.
- **Source:** Official UN *System of National Accounts 2025 — White Cover Version*, Chapter 4, especially §§4.1–4.5, §4.11 and §§4.14–4.16: https://unstats.un.org/unsd/nationalaccount/docs/2025_SNA_Pre-edit.pdf
- **Lesson content:** Distinguished stocks (economic positions measured at a point in time) from flows (changes/events recorded over a period); introduced balance sheets, current accounts and accumulation accounts; explained how transactions and other flows connect opening and closing balance sheets; and introduced monetary measurement and the importance of consistent valuation, timing, classification and accounting periods.
- **Question 3 clarification:** If a vehicle's recorded value rises because market prices rise, while the business neither buys nor improves it, the increase is a **revaluation**, not a purchase transaction. It is an other flow that changes the asset's recorded value. The full distinction between revaluation, other volume changes and transactions remains for the next lesson.
- **Teaching examples:** Used a fictional business balance-sheet example and a simplified machinery reconciliation (opening 20m + acquisition 5m − consumption of fixed capital 2m + revaluation 1m = closing 24m). These are illustrative only, not observed data or a complete SNA accounting specification.
- **Limitations:** This was one introductory lesson, not completion of Chapter 4. Transactions versus other flows, detailed volume changes, economic ownership, time of recording and full valuation rules remain open. No Lifeconomist measurement design or Nigeria implementation work was undertaken.
- **Documentation:** Updated the [2025 SNA Study and Resumption Checkpoint](2025-SNA-STUDY-AND-RESUMPTION-CHECKPOINT.md) and [Current State](CURRENT-STATE.md).
- **Next action:** Chapter 4, Lesson 2 — transactions versus other flows, grounded in the official standard and exact paragraph references.


## 2026-11-18 — 2025 SNA study: Chapter 4 Lesson 2 — transactions versus other flows

- **Task:** Continue the gradual study of Chapter 4 and document the distinction between transactions and other flows before proceeding to the detailed categories.
- **Source:** Official UN *System of National Accounts 2025 — White Cover Version*, Chapter 4, particularly §§4.6–4.7 and §4.18: https://unstats.un.org/unsd/nationalaccount/docs/2025_SNA_Pre-edit.pdf
- **Lesson content:** Introduced economic flows as reflecting the creation, transformation, exchange, transfer or extinction of economic value and involving changes in the volume, composition or value of assets and liabilities (§4.6). The standard divides economic flows into transactions and other flows (§4.7). Transactions are economic interactions between institutional units by mutual agreement or through operation of law; certain internal actions may also be treated as transactions where analytically useful, including when a unit acts in different capacities. Other flows are changes in the value of assets and liabilities that are not transactions; they comprise other changes in the volume of assets and liabilities and revaluations. §4.18 was used to introduce where transactions and other flows appear in the flow-account structure.
- **Knowledge check:** A business purchase of a generator was classified as a transaction; destruction of a warehouse by an unexpected fire as an other change in volume; and a land-price increase without purchase or sale as a revaluation. These were teaching examples, not observed data. The detailed SNA rules for classifying particular events remain to be studied.
- **Limitations:** This was an introductory lesson, not completion of Chapter 4. Detailed other-volume-change categories, revaluation rules, economic ownership, time of recording, valuation and the full accumulation-account structure remain open. No Nigeria implementation or Lifeconomist measurement design was undertaken.
- **Documentation:** Updated the [2025 SNA Study and Resumption Checkpoint](2025-SNA-STUDY-AND-RESUMPTION-CHECKPOINT.md) and [Current State](CURRENT-STATE.md).
- **Next action:** Chapter 4, Lesson 3 — study other changes in the volume of assets and liabilities in more detail, using exact paragraph references and distinguishing them from transactions and revaluations.


## 2026-11-18 — 2025 SNA study: Chapter 4 Lesson 3 — other changes in the volume of assets and liabilities

- **Task:** Document the introductory study of the detailed categories of other changes in volume and establish the next lesson.
- **Source:** Official UN *System of National Accounts 2025 — White Cover Version*, Chapter 4, §§4.73–4.81: https://unstats.un.org/unsd/nationalaccount/docs/2025_SNA_Pre-edit.pdf
- **Verified paragraph sequence:** §4.73 defines other flows; §4.74 distinguishes the other-changes-in-volume account from the revaluation account; §4.75 introduces three main categories of other changes in volume; §§4.76–4.78 describe appearance/disappearance of assets and liabilities and examples including natural resources, valuables, creditor write-offs, gold bullion, debt cancellation/forgiveness distinctions, guarantees/rescheduling and certain crypto-assets; §4.79 covers externalities and disasters and distinguishes them from normal expected losses; §4.80 covers institutional-sector, institutional-structure and asset/liability reclassifications; §4.81 covers residence-status changes affecting existing financial claims and liabilities.
- **Key distinctions:** Not every appearance of an asset is a purchase; not every debt cancellation is treated identically; exceptional destruction is distinguished from normal expected losses; and a sector or residence reclassification is not itself a transaction.
- **Teaching-example qualification:** The previous simplified warehouse-fire example was qualified. The standard discusses externalities and disasters, including natural disasters and war, and distinguishes normal expected losses. A particular fire loss must be classified from its facts and the applicable rules rather than automatically treated as an other change in volume.
- **Paragraph-reference correction:** The preceding live lesson used an imprecise paragraph range. Verification against the official White Cover PDF establishes §§4.73–4.81 as the relevant sequence; the checkpoint now records the corrected mapping.
- **Limitations:** Introductory survey only. The detailed treatment, valuation of other changes, asset-specific cases, Chapter 13 accounts, revaluations, economic ownership and time of recording remain open. No Nigeria implementation or Lifeconomist measurement design was undertaken.
- **Documentation:** Updated the [2025 SNA Study and Resumption Checkpoint](2025-SNA-STUDY-AND-RESUMPTION-CHECKPOINT.md) and [Current State](CURRENT-STATE.md).
- **Next action:** Chapter 4, Lesson 4 — revaluations (holding gains and losses), beginning with §§4.82–4.83 and the distinction between nominal, neutral and real holding gains.


## 2026-11-21 — 2025 SNA study: Chapter 4 Lesson 4 — revaluations and holding gains/losses

- **Task:** Document the introductory study of revaluations before continuing to the relationship between holding gains, economic ownership, and timing.
- **Source:** Official UN *System of National Accounts 2025 — White Cover Version*, Chapter 4, §§4.82–4.83 and Chapter 3, §§3.117–3.122: https://unstats.un.org/unsd/nationalaccount/docs/2025_SNA_Pre-edit.pdf
- **Lesson content:** Introduced nominal holding gains and losses as price-related changes accruing to owners of assets and liabilities while they are held (§4.82). The standard prefers “holding gain” to “capital gain” because the change accrues from holding an asset or liability without transforming it. The concept can apply to fixed assets, land, financial assets and inventories, including work-in-progress, and can accrue over any part of the accounting period.
- **Neutral and real components:** §4.83 introduces the decomposition of nominal holding gains into neutral and real holding gains. Chapter 3 §§3.117–3.119 describe the revaluation account and its balancing item; §§3.120–3.122 explain that the neutral component reflects the general price level while the real component is the difference between nominal and neutral and reflects relative-price changes.
- **Teaching example:** Used fictional land valued initially at ₦10m, with a 10% general price-level increase and a 15% land-price increase. The illustrative nominal holding gain was ₦1.5m, neutral holding gain ₦1m and real holding gain ₦500,000. A second example showed that a nominal gain can coexist with a real holding loss when it is smaller than the neutral component. These are calculations for teaching only, not observed data or a full compilation method.
- **Asset/liability distinction:** A price-related increase in an asset's value is a holding gain for its owner; a price-related increase in a debtor's liability is a holding loss for the debtor. A decrease in a liability's value is a holding gain for the debtor. Debt repayment remains a transaction, not a revaluation.
- **Key lesson:** Nominal price appreciation does not necessarily mean a real gain. The change must be considered against the general price level.
- **Limitations:** Introductory lesson only. Detailed neutral/real calculation, price-index selection, asset-specific valuation, financial-instrument cases, continuous accrual, economic ownership and timing of acquisition/disposal remain open. Chapter 4 is not complete; no Nigeria implementation or Lifeconomist measurement design was undertaken.
- **Documentation:** Updated the [2025 SNA Study and Resumption Checkpoint](2025-SNA-STUDY-AND-RESUMPTION-CHECKPOINT.md) and [Current State](CURRENT-STATE.md).
- **Next action:** Chapter 4, Lesson 5 — examine holding gains in relation to economic ownership and timing of acquisition and disposal, including assets that do not appear on either the opening or closing balance sheet. Verify the exact official paragraphs before teaching.


## 2026-11-21 — 2025 SNA study: Chapter 4 Lesson 5 — holding gains, economic ownership and timing

- **Task:** Document the lesson on the period over which holding gains accrue and the role of economic ownership, then continue to the time-of-recording rules.
- **Source:** Official UN *System of National Accounts 2025 — White Cover Version*, Chapter 4, §§4.182–4.183 and §§4.218–4.219: https://unstats.un.org/unsd/nationalaccount/docs/2025_SNA_Pre-edit.pdf
- **Lesson content:** §4.182 states that holding gains and losses accrue continuously and apply to financial and non-financial assets and liabilities. §4.183 explains that they are calculated from the beginning of the accounting period or acquisition/incurrence to the end of the period or sale/extinguishment, and stresses matching gains/losses on counterpart financial assets and liabilities. §§4.218–4.219 describe the relevant start/end points and explain that contractual commitments are contingent until performance; a unit incurs holding gains/losses only on assets or liabilities over which it has economic ownership.
- **Teaching examples:** A buyer acquires land for ₦10m in March and sells it for ₦12m in October: the illustrative ₦2m price-related gain accrues during the period of ownership even if the land is absent from both opening and closing balance sheets. A signed contract alone does not automatically give the buyer a holding gain before the relevant performance and ownership change. Examples are illustrative, not observed data.
- **Key lesson:** Holding gains are linked to the period of economic ownership, not merely the opening/closing balance-sheet dates or contract-signing date.
- **Limitations:** Introductory only. Detailed economic-ownership criteria, complex contracts, leases, repurchase agreements, accrual accounting, transaction timing and instrument-specific cases remain open. Chapter 4 is not complete. No Nigeria implementation or Lifeconomist measurement design was undertaken.
- **Documentation:** Updated the [2025 SNA Study and Resumption Checkpoint](2025-SNA-STUDY-AND-RESUMPTION-CHECKPOINT.md) and [Current State](CURRENT-STATE.md).
- **Next action:** Chapter 4, Lesson 6 — time of recording and accrual accounting, beginning with §§4.185–4.193.


## 2026-11-21 — 2025 SNA study: Chapter 4 Lesson 6 — time of recording and accrual accounting

- **Task:** Document the introductory lesson on timing bases and accrual accounting, then move to the specific timing rules.
- **Source:** Official UN *System of National Accounts 2025 — White Cover Version*, Chapter 4, §§4.185–4.193: https://datalab.uneca.org/docs-acs/sites/default/files/ref-doc/System-of-National-Accounts-2025.pdf
- **Lesson content:** §§4.185–4.188 introduce the fact that an economic activity can have several relevant moments, including commitment, delivery/performance, payment becoming due and actual payment. §4.189 distinguishes cash, due-for-payment, commitment and accrual bases and notes that the integrated framework recommends accrual recording. §§4.190–4.192 explain the limitations of cash and due-for-payment recording and define accrual accounting as recording flows when economic value is created, transformed, exchanged, transferred or extinguished. §4.193 makes economic ownership central to the timing of transactions in goods, non-financial assets and financial assets.
- **Teaching example:** Goods ordered on 15 December, economically owned from delivery on 20 December, due for payment on 10 January and paid on 15 January. The example contrasted commitment, accrual, due-for-payment and cash recording. It is illustrative, and assumes economic ownership changes on delivery.
- **Key lesson:** Cash movement, payment due, contract commitment and the underlying economic event may occur at different times. The SNA generally records the economic event on an accrual basis.
- **Limitations:** Introductory only. Detailed timing rules for goods, services, distributive transactions, taxes, transfers, financial instruments, output, intermediate consumption, inventories, depreciation, depletion and other flows remain open. Chapter 4 is not complete. No Nigeria implementation or Lifeconomist measurement design was undertaken.
- **Documentation:** Updated the [2025 SNA Study and Resumption Checkpoint](2025-SNA-STUDY-AND-RESUMPTION-CHECKPOINT.md) and [Current State](CURRENT-STATE.md).
- **Next action:** Chapter 4, Lesson 7 — time of recording for goods and services (§§4.196–4.197).


## 2026-11-21 — 2025 SNA study: Chapter 4 Lesson 7 — time of recording for goods and services

- **Task:** Document the introductory treatment of timing for goods and services, then continue to distributive transactions.
- **Source:** Official UN *System of National Accounts 2025 — White Cover Version*, Chapter 4, §§4.196–4.197: https://datalab.uneca.org/docs-acs/sites/default/files/ref-doc/System-of-National-Accounts-2025.pdf
- **Lesson content:** §4.196 records acquisition of goods when economic ownership changes. Where this is unclear, accounting entries of the transaction partners may indicate timing, and physical possession/control may be used as a further indicator. Imports and exports are recorded when ownership changes; customs records of physical frontier movement may serve as an approximation when the ownership-transfer date is unavailable. §4.197 records services when provided and continuous services continuously over the period of provision.
- **Teaching examples:** A purchase is recorded at the assumed economic-ownership transfer on delivery, not automatically at order, dispatch or payment. Insurance coverage is recorded over the coverage period rather than entirely on the premium-payment date. Examples are illustrative.
- **Key distinction:** Goods: economic ownership change. Services: provision, continuously where the service is continuous.
- **Limitations:** Introductory only. Special cases such as consignment, processing, repairs and complex delivery arrangements have not been systematically studied. Chapter 4 remains incomplete; no Nigeria implementation or Lifeconomist measurement design was undertaken.
- **Documentation:** Updated the [2025 SNA Study and Resumption Checkpoint](2025-SNA-STUDY-AND-RESUMPTION-CHECKPOINT.md) and [Current State](CURRENT-STATE.md).
- **Next action:** Chapter 4, Lesson 8 — distributive transactions (§§4.198–4.204).


## 2026-11-21 — 2025 SNA study: Chapter 4 Lesson 8 — time of recording of distributive transactions

- **Task:** Document the introductory treatment of the time of recording of distributive transactions and proceed to financial assets and liabilities.
- **Source:** Official UN *System of National Accounts 2025 — White Cover Version*, Chapter 4, §§4.198–4.204: https://unstats.un.org/unsd/nationalaccount/docs/2025_SNA_Pre-edit.pdf
- **Lesson content:** §4.198 records distributive transactions when related claims arise; remuneration, interest, social contributions and benefits accrue in the period the amounts payable accrue. §4.199 records interest continuously, including counterpart financial asset/liability entries before maturity. §§4.200–4.201 record dividends on the ex-dividend date, show receivables/payables until settlement, and distinguish withdrawals from quasi-corporations and reinvested earnings. §4.202 records taxes and compulsory transfers when the event creates the government's claim, while recognizing practical flexibility for some source-deducted taxes, prepayments and final liabilities. §4.203 records fines and penalties when the issuing unit has an unconditional claim, including resolution of appeals. §4.204 records conditional grants when requirements for a legal claim are satisfied; where no legal claim arises, timing follows settlement, with voluntary transfers generally linked to change in economic ownership of the counterpart resources.
- **Teaching examples:** Salary earned in November and paid in December is attributed to November; interest accrues throughout a loan even if paid at maturity; dividends are recorded ex-dividend; an appealed fine is not an unconditional claim until appeal resolution; a conditional grant is recorded when eligibility conditions giving rise to a legal claim are met. Examples are illustrative.
- **Key lesson:** Distributive transactions are generally recorded when the associated entitlement or claim arises, not simply when cash moves. Specific rules vary by transaction type.
- **Limitations:** Introductory only. Detailed treatments must be studied in the relevant chapters, especially Chapters 8, 9 and 25. Chapter 4 remains incomplete; no Nigeria implementation or Lifeconomist measurement design was undertaken.
- **Documentation:** Updated the [2025 SNA Study and Resumption Checkpoint](2025-SNA-STUDY-AND-RESUMPTION-CHECKPOINT.md) and [Current State](CURRENT-STATE.md).
- **Next action:** Chapter 4, Lesson 9 — financial assets and liabilities time of recording (§§4.205–4.210).


## 2026-11-21 — 2025 SNA study: Chapter 4 Lesson 9 — time of recording of financial asset and liability transactions

- **Task:** Document the introductory treatment of the timing of financial transactions and establish the next lesson.
- **Source:** Official UN *System of National Accounts 2025 — White Cover Version*, Chapter 4, §§4.205–4.210: https://unstats.un.org/unsd/nationalaccount/docs/2025_SNA_Pre-edit.pdf
- **Lesson content:** §4.205 records transactions in financial assets when economic ownership changes and records implicit trade credit/advances when the underlying non-financial transaction occurs. §4.206 addresses timing differences and payment floats, including the creditor's receipt of payment as a relevant timing point. §4.207 records securities transactions on the ownership-change/transaction date; significant gaps before settlement generate other accounts receivable/payable, while settlement may proxy for short delays. §4.208 records debt repayment when debt is extinguished; arrears do not themselves create a new transaction and remain in the same instrument until extinguished. §§4.208–4.209 refer detailed one-off guarantee treatment to Chapter 25. §4.210 recognizes employee stock options at grant date and records associated remuneration over the relevant service period, generally grant to vesting, with earlier service periods considered where relevant.
- **Teaching examples:** Supplier delivery with 30-day trade credit creates a receivable/payable; a securities purchase may be recorded on transaction date before settlement; overdue debt remains under the same instrument rather than becoming a new loan; employee stock-option remuneration accrues over the service period. Examples are illustrative.
- **Key lesson:** Creation, settlement and extinguishment of financial claims are distinct events; arrears alone are not a new transaction.
- **Limitations:** Introductory only. Payment floats, complex securities settlement, debt rescheduling/forgiveness, guarantees and stock options require deeper study, including Chapter 25. Chapter 4 remains incomplete; no Nigeria implementation or Lifeconomist measurement design was undertaken.
- **Documentation:** Updated the [2025 SNA Study and Resumption Checkpoint](2025-SNA-STUDY-AND-RESUMPTION-CHECKPOINT.md) and [Current State](CURRENT-STATE.md).
- **Next action:** Chapter 4, Lesson 10 — timing of output, intermediate consumption, inventories, depreciation and depletion (§§4.211–4.214).


## 2026-11-22 — 2025 SNA study: Chapter 4 Lesson 9 — time of recording of financial asset and liability transactions

- **Task:** Document the introductory treatment of the timing of financial transactions and establish the next lesson.
- **Source:** Official UN *System of National Accounts 2025 — White Cover Version*, Chapter 4, §§4.205–4.210: https://unstats.un.org/unsd/nationalaccount/docs/2025_SNA_Pre-edit.pdf
- **Lesson content:** §4.205 records transactions in financial assets when economic ownership changes and records implicit trade credit/advances when the underlying non-financial transaction occurs. §4.206 addresses timing differences and payment floats, including the creditor's receipt of payment as a relevant timing point. §4.207 records securities transactions on the ownership-change/transaction date; significant gaps before settlement generate other accounts receivable/payable, while settlement may proxy for short delays. §4.208 records debt repayment when debt is extinguished; arrears do not themselves create a new transaction and remain in the same instrument until extinguished. Changes under the existing contract may be reclassifications; renegotiation or instrument-category changes may create new transactions. §4.209 states that activation of one-off, non-standardized guarantees creates a new liability, with timing determined by the activating events and detailed treatment in Chapter 25. §4.210 recognizes employee stock options at grant date and records associated remuneration over the relevant service period, generally grant to vesting, including relevant pre-grant service.
- **Teaching examples:** Supplier delivery with 30-day trade credit creates a receivable/payable; a securities purchase may be recorded on transaction date before settlement; overdue debt remains under the same instrument rather than becoming a new loan; activation of a one-off guarantee creates a liability; employee stock-option remuneration accrues over the service period. Examples are illustrative.
- **Key lesson:** Creation, settlement and extinguishment of financial claims are distinct events; arrears alone are not a new transaction.
- **Limitations:** Introductory only. Payment floats, complex securities settlement, debt rescheduling/forgiveness, guarantees and stock options require deeper study, including Chapter 25. Chapter 4 remains incomplete; no Nigeria implementation or Lifeconomist measurement design was undertaken.
- **Documentation:** Updated the [2025 SNA Study and Resumption Checkpoint](2025-SNA-STUDY-AND-RESUMPTION-CHECKPOINT.md) and [Current State](CURRENT-STATE.md).
- **Next action:** Chapter 4, Lesson 10 — timing of output, intermediate consumption, inventories, depreciation and depletion (§§4.211–4.214).


## 2026-11-22 — 2025 SNA study: Chapter 4 Lesson 10 — timing of output, intermediate consumption, inventories, depreciation and depletion

- **Task:** Document the introductory treatment of the recording times for production, input use, inventories and consumption of productive assets/resources.
- **Source:** Official UN *System of National Accounts 2025 — White Cover Version*, Chapter 4, §§4.211–4.214: https://unstats.un.org/unsd/nationalaccount/docs/2025_SNA_Pre-edit.pdf
- **Lesson content:** §4.211 records output over the period production occurs and records work-in-progress continuously as work proceeds, converting accumulated work-in-progress to finished output when production ends. §4.212 records intermediate consumption when the good or service enters production, not when acquired. §4.213 records inventory additions when products are purchased, produced or otherwise acquired and deductions when sold, used as intermediate consumption or otherwise relinquished. §4.214 treats depreciation and depletion as costs accruing over the period the fixed asset or natural resource is used productively, with allocation depending on the rate of depreciation/depletion.
- **Teaching examples:** Construction output and work-in-progress accumulate during production; flour enters intermediate consumption when used by a bakery rather than when purchased; retailer stock rises on acquisition and falls on sale; machine depreciation and resource depletion accrue over productive use. Examples are illustrative.
- **Key lesson:** Acquisition, use in production, output creation, inventory holding and consumption of productive capacity are distinct events with different recording points.
- **Limitations:** Introductory only. Detailed valuation and measurement of work-in-progress, inventories, depreciation and depletion remain open. Chapter 4 remains incomplete; no Nigeria implementation or Lifeconomist measurement design was undertaken.
- **Documentation:** Updated the [2025 SNA Study and Resumption Checkpoint](2025-SNA-STUDY-AND-RESUMPTION-CHECKPOINT.md) and [Current State](CURRENT-STATE.md).
- **Next action:** Chapter 4, Lesson 11 — composite transactions, balancing items, other flows, external timing adjustments and balance-sheet dates (§§4.215–4.224).


## 2026-11-22 — 2025 SNA study: Chapter 4 Lesson 11 — composite transactions, other flows and timing consistency

- **Task:** Document the introductory study of §§4.215–4.224 and proceed to unit of account/currency conversion.
- **Source:** Official UN *System of National Accounts 2025 — White Cover Version*, Chapter 4, §§4.215–4.224: https://unstats.un.org/unsd/nationalaccount/docs/2025_SNA_Pre-edit.pdf
- **Lesson content:** §4.215 says composite transactions follow the timing of constituent flows; §4.216 applies the rule to balancing items but warns that their components may have different timing. §4.217 records other changes in volume when discrete events occur. §4.218 computes holding gains/losses over the relevant ownership/holding interval. §4.219 treats contractual commitments as contingent until performance and limits holding gains/losses to assets/liabilities under economic ownership. §§4.220–4.221 record reclassifications when they take effect and require simultaneous entries rather than delayed stockpiling. §§4.222–4.223 address timing differences between partner economies and the need for adjustments where material; actual loan drawings are preferred to authorization dates. §4.224 requires the closing balance sheet of one period to equal the opening balance sheet of the next.
- **Teaching examples:** Accrued implicit financial services; balancing item saving with differently timed components; discrete destruction of a factory; contract signing versus land ownership transfer; authorized versus actually drawn loan; year-end closing/opening positions. Examples are illustrative.
- **Key lesson:** Integrated accounts align the timing of flows, other-flow events, ownership-based revaluations, reclassifications and balance-sheet positions.
- **Limitations:** Introductory only. Detailed composite transactions, reclassification cases, international asymmetries and balance-sheet compilation remain open. Chapter 4 remains incomplete; no Nigeria implementation or Lifeconomist measurement design was undertaken.
- **Documentation:** Updated the [2025 SNA Study and Resumption Checkpoint](2025-SNA-STUDY-AND-RESUMPTION-CHECKPOINT.md), [Current State](CURRENT-STATE.md) and this Research Log.
- **Next action:** Chapter 4, Lesson 12 — unit of account and currency conversion (§§4.225–4.241).


## 2026-11-22 — 2025 SNA study: Chapter 4 Lesson 12 — unit of account and currency conversion

- **Task:** Document the introductory study of §§4.225–4.241 and establish the next lesson.
- **Source:** Official UN *System of National Accounts 2025 — White Cover Version*, Chapter 4, §§4.225–4.241: https://unstats.un.org/unsd/nationalaccount/docs/2025_SNA_Pre-edit.pdf
- **Lesson content:** §§4.225–4.226 establish the need for a common unit of account. §§4.227–4.229 define domestic and foreign currency and include SDR treatment. §§4.230–4.235 distinguish currency of denomination from currency of settlement and address equity, indexed debt, multicurrency instruments and derivatives. §4.236 converts flows at transaction-time rates and positions at balance-sheet-date rates, recommends midpoint rates, and records exchange-rate differences on foreign-currency credit transactions as holding gains/losses. §4.237 permits suitable average rates where actual transaction rates cannot practically be used. §4.238 says underlying flows should be converted before calculating derived measures in another currency. §§4.239–4.241 address multiple exchange rates, implicit tax/subsidy elements, parallel markets and further compilation guidance.
- **Teaching examples:** USD-denominated equipment contract settled in naira; foreign-currency payable recorded at one exchange rate and paid at another; distinction between flow and position conversion dates; conversion of revenue and expenditure before deriving a surplus. Examples are illustrative.
- **Key lesson:** Currency values have denomination, settlement, timing and valuation dimensions; flows, positions and derived measures require consistent conversion treatment.
- **Limitations:** Introductory only. Detailed multiple-rate compilation, derivatives, multicurrency instruments and practical source selection remain open. Chapter 4 remains incomplete; no Nigeria implementation or Lifeconomist measurement design was undertaken.
- **Documentation:** Updated the [2025 SNA Study and Resumption Checkpoint](2025-SNA-STUDY-AND-RESUMPTION-CHECKPOINT.md), [Current State](CURRENT-STATE.md) and this Research Log.
- **Next action:** Chapter 4, Lesson 13 — aggregation, netting, consolidation and symmetry of reporting (§§4.242–4.257), then review the valuation annex and remaining Chapter 4 material.


## 2026-11-22 — 2025 SNA study: Chapter 4 Lesson 13 — aggregation, netting, consolidation and symmetry of reporting

- **Task:** Document the introductory study of §§4.242–4.257 and proceed to the valuation annex.
- **Source:** Official UN *System of National Accounts 2025 — White Cover Version*, Chapter 4, §§4.242–4.257: https://unstats.un.org/unsd/nationalaccount/docs/2025_SNA_Pre-edit.pdf
- **Lesson content:** §§4.242–4.245 cover aggregation of unit-level flows and stocks using classifications and the practical need for estimates/adjustments. §§4.246–4.251 distinguish gross recording and netting, including net changes in financial assets and liabilities by instrument. §§4.252–4.253 explain consolidation of intra-group transactions/positions, the general non-consolidation approach in the sequence of accounts, analytical uses of consolidation, and establishment-level recording of output/intermediate consumption. §§4.254–4.257 establish symmetry of reporting, quadruple-entry logic and the need to reconcile valuation, timing and classification differences in microdata.
- **Teaching examples:** Gross and net interest flows; elimination of internal government receivables/payables in a consolidated view; supplier/buyer quadruple entries; importer/exporter reconciliation. Examples are illustrative.
- **Key lesson:** Aggregation, netting, consolidation and symmetry are distinct operations with different purposes.
- **Limitations:** Introductory only. Detailed boundaries, exceptions, account-level netting and compiler reconciliation remain open. Chapter 4 valuation annex remains unstudied; no Nigeria implementation or Lifeconomist measurement design was undertaken.
- **Documentation:** Updated the [2025 SNA Study and Resumption Checkpoint](2025-SNA-STUDY-AND-RESUMPTION-CHECKPOINT.md), [Current State](CURRENT-STATE.md) and this Research Log.
- **Next action:** Chapter 4, Lesson 14 — valuation methods for transactions (Annex §§4A.1–4A.14), then valuation methods for stocks of assets and liabilities (§§4A.15 onward).


## 2026-11-22 — 2025 SNA study: Chapter 4 Lesson 14 — transaction valuation methods

- **Task:** Document the introductory study of Annex §§4A.1–4A.14 and proceed to stock valuation.
- **Source:** Official UN *System of National Accounts 2025 — White Cover Version*, Annex §§4A.1–4A.14: https://unstats.un.org/unsd/nationalaccount/docs/2025_SNA_Pre-edit.pdf
- **Lesson content:** §4A.1 distinguishes transaction valuation from subsequent stock valuation. §4A.2 prefers observed exchange values, with practical caveats for transfer pricing and concessional pricing. §§4A.3–4A.4 allow market-equivalent prices where comparators are sufficiently comparable and traded under similar conditions in established markets; hedonic adjustments may be used. §4A.5 describes indirect valuation, including reinvested earnings, non-life insurance output and implicit financial services. §§4A.6–4A.11 explain sum-of-costs valuation and its components and discuss labour, capital base and net return to capital. §§4A.12–4A.13 address unpaid household services and replacement versus opportunity cost. §4A.14 summarizes the preferred methods for relevant transaction types.
- **Examples:** Observed vehicle purchase price; comparable rents for owner-occupied housing services; derived insurance/financial services and reinvested earnings; hypothetical sum-of-costs hospital example; replacement-cost versus opportunity-cost labour valuation.
- **Key lesson:** The SNA aims at exchange values, using observed prices where possible and defensible estimation methods where direct exchange prices are unavailable.
- **Limitations:** Introductory only. Detailed boundaries, exceptions, capital-service calculations and practical estimation remain open. Stock valuation §§4A.15 onward remains unstudied; no Nigeria implementation or Lifeconomist measurement design was undertaken.
- **Documentation:** Updated the [2025 SNA Study and Resumption Checkpoint](2025-SNA-STUDY-AND-RESUMPTION-CHECKPOINT.md), [Current State](CURRENT-STATE.md) and this Research Log.
- **Next action:** Chapter 4, Lesson 15 — valuation of stocks of assets and liabilities, Annex §§4A.15–4A.28.


## 2026-11-22 — 2025 SNA study: Chapter 4 Lesson 14 — transaction valuation methods

- **Task:** Document the introductory study of Annex §§4A.1–4A.14 and proceed to stock valuation.
- **Source:** Official UN *System of National Accounts 2025 — White Cover Version*, Annex §§4A.1–4A.14: https://unstats.un.org/unsd/nationalaccount/docs/2025_SNA_Pre-edit.pdf
- **Lesson content:** §4A.1 distinguishes transaction valuation from subsequent stock valuation. §4A.2 prefers observed exchange values, with practical caveats for transfer pricing and concessional pricing. §§4A.3–4A.4 allow market-equivalent prices where comparators are sufficiently comparable and traded under similar conditions in established markets; hedonic adjustments may be used. §4A.5 describes indirect valuation, including reinvested earnings, non-life insurance output and implicit financial services. §§4A.6–4A.11 explain sum-of-costs valuation and its components and discuss labour, capital base and net return to capital. §§4A.12–4A.13 address unpaid household services and replacement versus opportunity cost. §4A.14 summarizes preferred methods for relevant transaction types.
- **Examples:** Observed vehicle purchase price; comparable rents for owner-occupied housing services; derived financial services and reinvested earnings; hypothetical sum-of-costs hospital example; replacement-cost versus opportunity-cost labour valuation.
- **Key lesson:** The SNA aims at exchange values, using observed prices where possible and defensible estimation methods where direct exchange prices are unavailable.
- **Limitations:** Introductory only. Detailed boundaries, exceptions, capital-service calculations and practical estimation remain open. Stock valuation §§4A.15 onward remains unstudied; no Nigeria implementation or Lifeconomist measurement design was undertaken.
- **Documentation:** Updated the [2025 SNA Study and Resumption Checkpoint](2025-SNA-STUDY-AND-RESUMPTION-CHECKPOINT.md), [Current State](CURRENT-STATE.md) and this Research Log.
- **Next action:** Chapter 4, Lesson 15 — valuation of stocks of assets and liabilities, Annex §§4A.15–4A.28.


## 2026-11-22 — 2025 SNA study: Chapter 4 Lesson 15 — stock valuation methods, Part 1

- **Task:** Document the introductory study of Annex §§4A.15–4A.28 and proceed to the remaining valuation methods.
- **Source:** Official UN *System of National Accounts 2025 — White Cover Version*, Annex §§4A.15–4A.28: https://new.cisstat.org/documents/20143/1261542/System%2Bof%2BNational%2BAccounts%2B2025.pdf/7bd5a945-b5d9-c1da-9672-0be5812298d7
- **Lesson content:** §4A.15 distinguishes non-financial and financial assets and stresses counterpart consistency. §4A.16 covers observed market prices. §§4A.17–4A.22 address market-equivalent prices, comparability, expert estimates and special-purpose assets. §4A.23 introduces historical acquisition price and written-down replacement cost. §§4A.24–4A.25 discuss written-down replacement cost and the perpetual inventory method. §§4A.26–4A.28 address nominal value for non-negotiable financial instruments, accrued interest, non-performing loans and negotiability.
- **Examples:** Listed-share market valuation; specialist machinery; hypothetical written-down replacement cost; nominal loan balance; bond face value versus market value.
- **Key lesson:** Balance-sheet values are current values at the reporting date; the method depends on asset/instrument characteristics and evidence. Counterpart financial assets and liabilities must be consistent.
- **Limitations:** Introductory only. Detailed PIM and instrument-specific rules remain open. Annex §§4A.29–4A.40 remain unstudied; Chapter 4 remains incomplete.
- **Documentation:** Updated the [2025 SNA Study and Resumption Checkpoint](2025-SNA-STUDY-AND-RESUMPTION-CHECKPOINT.md), [Current State](CURRENT-STATE.md) and this Research Log.
- **Next action:** Chapter 4, Lesson 16 — indirect valuation and present value of future economic benefits, Annex §§4A.29–4A.40.


## 2026-11-22 — 2025 SNA study: Chapter 4 Lesson 16 — indirect valuation and present value

- **Task:** Document the introductory study of Annex §§4A.29–4A.40 and begin the structured chapter review.
- **Source:** Official UN *System of National Accounts 2025 — White Cover Version*, Annex §§4A.29–4A.40: https://unstats.un.org/unsd/nationalaccount/docs/2025_SNA_Pre-edit.pdf
- **Lesson content:** §4A.29 introduces indirect valuation for financial assets/liabilities, particularly unlisted equity. §§4A.30–4A.31 cover present value of future economic benefits for defined-benefit pension entitlements, unlisted equity and natural resources, with further guidance referred elsewhere. §4A.32 gives the residual value method for resource rent. §4A.33 sets the direct-link requirement and highlights forecasting and discount-rate assumptions. §4A.34 recommends split-asset recording when legal owners and extractors appropriate different shares of resource rent. §§4A.35–4A.37 refer to further guidance and discuss other assets and human capital. §§4A.38–4A.40 summarize valuation preferences for financial and non-financial assets.
- **Examples:** Intrinsic value as a starting point for unlisted equity; hypothetical residual resource rent; discounted future resource rents; hypothetical split-asset illustration. Examples are not empirical data.
- **Key lesson:** Present value converts expected future benefits into current value but depends on assumptions and a defensible link to the asset. For natural resources, resource rent and the split between legal owner and extractor are central.
- **Limitations:** Introductory only. Actuarial methods, unlisted equity, detailed resource-rent compilation, discount-rate selection, forecasting, split-asset implementation and SEEA guidance remain open. The annex has received an introductory first pass, not exhaustive technical treatment. Chapter 4 remains under review.
- **Documentation:** Updated the [2025 SNA Study and Resumption Checkpoint](2025-SNA-STUDY-AND-RESUMPTION-CHECKPOINT.md), [Current State](CURRENT-STATE.md) and this Research Log.
- **Next action:** Chapter 4, Lesson 17 — structured chapter review, Part 1.


## 2026-11-22 — 2025 SNA study: Chapter 4 Lesson 17 — structured review, Part 1

- **Task:** Document the synthesis of Chapter 4's accounting architecture and proceed to transaction classifications.
- **Source:** Official UN *System of National Accounts 2025 — White Cover Version*, Chapter 4: https://unstats.un.org/unsd/nationalaccount/docs/2025_SNA_Pre-edit.pdf
- **Lesson content:** Synthesized stocks and flows (§§4.1–4.4), transactions and other flows (§§4.6–4.7), institutional units and sector attribution (§§4.5, 4.13, 4.18), accumulation accounts and balance sheets (§4.2), consistency of valuation/timing/classification/counterpart entries, quadruple-entry recording (§4.18), and the distinctions among aggregation, netting and consolidation.
- **Illustration:** Simplified machinery reconciliation (opening ₦20m + acquisition ₦5m − simplified volume change ₦2m + revaluation ₦1m = closing ₦24m); illustrative only.
- **Limitations:** Synthesis only, not a paragraph-by-paragraph audit. Transaction types, rearrangements, timing/accrual, economic ownership, detailed entries and exact presentation rules remain to be examined. Chapter 4 remains incomplete.
- **Documentation:** Updated the [2025 SNA Study and Resumption Checkpoint](2025-SNA-STUDY-AND-RESUMPTION-CHECKPOINT.md), [Current State](CURRENT-STATE.md) and this Research Log.
- **Next action:** Chapter 4, Lesson 18 — monetary/non-monetary transactions, exchanges/transfers and introduction to rerouting, using the White Cover version.


## 2026-11-22 — 2025 SNA study: Chapter 4 Lesson 17 — structured review, Part 1

- **Task:** Document the synthesis of Chapter 4's accounting architecture and proceed to transaction classifications.
- **Source:** Official UN *System of National Accounts 2025 — White Cover Version*, Chapter 4: https://unstats.un.org/unsd/nationalaccount/docs/2025_SNA_Pre-edit.pdf
- **Lesson content:** Synthesized stocks and flows (§§4.1–4.4), transactions and other flows (§§4.6–4.7), institutional units and sector attribution (§§4.5, 4.13, 4.18), accumulation accounts and balance sheets (§4.2), consistency of valuation/timing/classification/counterpart entries, quadruple-entry recording (§4.18), and the distinctions among aggregation, netting and consolidation.
- **Illustration:** Simplified machinery reconciliation (opening ₦20m + acquisition ₦5m − simplified volume change ₦2m + revaluation ₦1m = closing ₦24m); illustrative only.
- **Limitations:** Synthesis only, not a paragraph-by-paragraph audit. Transaction types, rearrangements, timing/accrual, economic ownership, detailed entries and exact presentation rules remain to be examined. Chapter 4 remains incomplete.
- **Documentation:** Updated the [2025 SNA Study and Resumption Checkpoint](2025-SNA-STUDY-AND-RESUMPTION-CHECKPOINT.md), [Current State](CURRENT-STATE.md) and this Research Log.
- **Next action:** Chapter 4, Lesson 18 — monetary/non-monetary transactions, exchanges/transfers and introduction to rerouting, using the White Cover version.


## 2026-11-22 — 2025 SNA study: Chapter 4 Lesson 18 — monetary transactions and rerouting

- **Task:** Document the introductory lesson and verify paragraph references against the official White Cover version.
- **Source:** Official UN *System of National Accounts 2025 — White Cover Version*, Chapter 4, §§4.23–4.36: https://unstats.un.org/unsd/nationalaccount/docs/2025_SNA_Pre-edit.pdf
- **Verified content:** §4.23 monetary transactions; §4.24 examples; §§4.25–4.26 exchanges and transfers; §4.27 contingent benefits and collective services; §4.28 current and capital transfers; §4.29 statistical rearrangements; §4.30 rerouting; §§4.31–4.36 examples of rerouting.
- **Source correction:** The live lesson's initial reference range (§§4.26–4.40) was inaccurate. Reopened the official White Cover PDF and verified the correct range and paragraph numbers as §§4.23–4.36. Future lessons follow the White Cover numbering.
- **Limitations:** Introductory only. Partitioning (§§4.37–4.42), reassignment (§§4.43–4.48), and non-monetary transactions (§4.49 onward) remain open.
- **Documentation:** Updated the [2025 SNA Study and Resumption Checkpoint](2025-SNA-STUDY-AND-RESUMPTION-CHECKPOINT.md), [Current State](CURRENT-STATE.md) and this Research Log.
- **Next action:** Chapter 4, Lesson 19 — partitioning and reassignment, §§4.37–4.48.


## 2026-11-22 — 2025 SNA study: Chapter 4 Lesson 19 — partitioning and reassignment

- **Source:** Official UN *System of National Accounts 2025 — White Cover Version*, Chapter 4, §§4.37–4.48: https://datalab.uneca.org/docs-acs/sites/default/files/ref-doc/System-of-National-Accounts-2025.pdf
- **Coverage:** §4.37 financial lease partitioning; §4.38 mixed-use household assets; §4.39 partitioning interest and implicit financial intermediation services; §4.40 derivative settlement with underlying asset; §§4.41–4.42 trade margins and package tours; §4.43 reassignment of transactions arranged by agents; §§4.44–4.48 attribution of taxes, subsidies and social benefits between government units.
- **Key lesson:** Partitioning separates differently classified components within a single transaction. Reassignment records the transaction between the principal parties rather than the facilitator. Both differ from rerouting.
- **Examples:** Lease-payment split, mixed-use vehicle, bank interest/service partition, trade margin and agent facilitation. Numerical illustrations were hypothetical.
- **Limitations:** Introductory only; detailed compilation rules deferred to relevant chapters. Non-monetary transactions beginning at §4.49 remain open.
- **Documentation:** Updated the [2025 SNA Study and Resumption Checkpoint](2025-SNA-STUDY-AND-RESUMPTION-CHECKPOINT.md), [Current State](CURRENT-STATE.md) and this Research Log.
- **Next action:** Chapter 4, Lesson 20 — non-monetary transactions §§4.49–4.58.


## 2026-11-22 — 2025 SNA study: Chapter 4 Lesson 20 — non-monetary transactions

- **Source:** Official UN *System of National Accounts 2025 — White Cover Version*, Chapter 4, §§4.49–4.58: https://unstats.un.org/unsd/nationalaccount/docs/2025_SNA_Pre-edit.pdf
- **Coverage:** §4.49 definition and valuation of non-monetary transactions; §4.50 distinction from cash payments; §§4.51–4.52 two-party forms and accounting presentation; §4.53 barter; §4.54 remuneration in kind; §4.55 other payments in kind; §4.56 transfers in kind; §§4.57–4.58 social transfers in kind, adjusted disposable income and actual final consumption.
- **Correction:** A live teaching example implied a cash-plus-in-kind compensation calculation more definitively than the introductory paragraph supports. The checkpoint now flags valuation/recording as requiring the relevant detailed rules.
- **Key lesson:** Absence of cash does not imply absence of a transaction. Actual in-kind transactions and constructed internal entries may both require estimated values, but those values are not freely disposable cash.
- **Limitations:** Internal transactions (§§4.59–4.64), externalities and illegal actions (§§4.65 onward), and valuation methods remain open.
- **Documentation:** Updated the [2025 SNA Study and Resumption Checkpoint](2025-SNA-STUDY-AND-RESUMPTION-CHECKPOINT.md), [Current State](CURRENT-STATE.md) and this Research Log.
- **Next action:** Chapter 4, Lesson 21 — internal/intra-unit transactions, §§4.59–4.64.


## 2026-11-22 — 2025 SNA study: Chapter 4 Lesson 21 — internal or intra-unit transactions

- **Source:** Official UN *System of National Accounts 2025 — White Cover Version*, Chapter 4, §§4.59–4.64: https://unstats.un.org/unsd/nationalaccount/docs/2025_SNA_Pre-edit.pdf
- **Coverage:** §4.59 definition; §4.60 units acting as producers and final consumers; §4.61 household own-use goods and services within the production boundary, including owner-occupied housing; §4.62 government/NPISH and central-bank non-market services and separate household social transfers in kind; §4.63 own-account fixed assets and depreciation as production cost; §4.64 establishment deliveries cross-referenced to §7.114.
- **Clarification:** Household own-use production is subject to the SNA production boundary. Government/NPISH internal final expenditure and household social transfers in kind are separate entries.
- **Key lesson:** Internal transactions are constructed within a single institutional unit to represent production and final use even without exchange between separate units.
- **Limitations:** Introductory only; detailed production boundary, valuation and depreciation methodology remain open.
- **Documentation:** Updated the [2025 SNA Study and Resumption Checkpoint](2025-SNA-STUDY-AND-RESUMPTION-CHECKPOINT.md), [Current State](CURRENT-STATE.md) and this Research Log.
- **Next action:** Chapter 4, Lesson 22 — externalities and illegal actions, §§4.65–4.72.


## 2026-11-22 — 2025 SNA study: Chapter 4 Lesson 22 — externalities and illegal actions

- **Source:** Official UN *System of National Accounts 2025 — White Cover Version*, Chapter 4, §§4.65–4.72: https://unstats.un.org/unsd/nationalaccount/docs/2025_SNA_Pre-edit.pdf
- **Coverage:** §§4.65–4.69 externalities, pollution, private/social costs and SEEA; §§4.70–4.72 illegal market transactions, theft/violence and other-flow treatment of significant asset redistribution/destruction.
- **Key lesson:** Illegality alone does not exclude a mutually agreed market transaction. Theft and violence lack mutual agreement; significant asset effects are other flows. Externalities are not automatically transactions and are not simply imputed into the central accounts.
- **Limitations:** Introductory only; externality valuation and SEEA methods remain open. Detailed other-flow classifications follow in §§4.73–4.81.
- **Documentation:** Updated the [2025 SNA Study and Resumption Checkpoint](2025-SNA-STUDY-AND-RESUMPTION-CHECKPOINT.md), [Current State](CURRENT-STATE.md) and this Research Log.
- **Next action:** Chapter 4, Lesson 23 — other flows and other changes in volume, §§4.73–4.81.


## 2026-11-22 — 2025 SNA study: Chapter 4 Lesson 23 — review of other flows

- **Source:** Official UN *System of National Accounts 2025 — White Cover Version*, Chapter 4, §§4.73–4.81: https://unstats.un.org/unsd/nationalaccount/docs/2025_SNA_Pre-edit.pdf
- **Coverage:** §§4.73–4.75 other flows and account structure; §§4.76–4.78 appearance/disappearance of assets and liabilities; §4.79 externalities, uncompensated removal and disasters; §4.80 reclassification of units/sectors and assets/liabilities; §4.81 residence-status changes affecting existing claims/liabilities.
- **Correction:** The live lesson's paragraph references did not consistently match the official White Cover. The checkpoint records the verified paragraph sequence. Lesson 23 overlaps Lesson 3 and is a reinforcement review, not new coverage.
- **Key lesson:** Distinguish transactions, other changes in volume and revaluations as different explanations for changes in asset/liability positions.
- **Next action:** Chapter 4, Lesson 24 — stocks, economic benefits and ownership, §§4.84–4.93.


## 2026-11-23 — Establish Historical Events, Structural Change and Long-Term Effects Intelligence

- **Purpose:** Preserve a cross-cutting capability for investigating how past events and long-running processes shape present conditions, how their consequences continue to unfold, and what they may mean for the future.
- **Architecture:** Created [Historical Events, Structural Change and Long-Term Effects Intelligence](HISTORICAL-EVENTS-STRUCTURAL-CHANGE-INTELLIGENCE.md), covering event and process scope, consequence/aftermath records, structural change, transmission and interaction mapping, emerging effects, future scenarios, opportunity/risk implications, investigation workflow, source discovery and causal safeguards.
- **Registry:** Created [Historical Event and Process Registry](HISTORICAL-EVENT-AND-PROCESS-REGISTRY.md) as an open-ended discovery inventory with suggested record fields, evidence statuses and detailed investigation outline. No event was pre-populated as a verified finding.
- **Position:** Cross-cutting capability serving Workstreams A–E; not a sixth workstream or chronological history course. Linked it from the project README and Research Methodology.
- **Evidence safeguards:** Temporal order and correlation do not establish causation; distinguish direct observations, inferences, hypotheses and scenarios; investigate baseline conditions, alternative explanations, distributional effects and evidence of persistence before claiming structural change.
- **Status:** Architecture and governance documentation established. No historical case study, event catalogue, causal finding, automated system or software implementation was completed or approved by this change.
- **Next useful action:** When resuming, select a present-day question or historical lead with clear explanatory value and investigate it using the documented method. Do not start by trying to catalogue all history or create an obligatory chronological sequence.


## 2026-12-08 — Preserve monetary power, purchasing power, and distributive fairness as a future research direction

- **Origin:** The user explained that the idea of product- or service-specific money arose from a broad concern that general-purpose money and the concentration of purchasing power may allow some actors disproportionate influence over access to resources, creating unfairness and inequality. The intended objective is greater balance and fairness, not merely a new payment technology.
- **Repository review:** The Global Financial System Exploration Map already covers wealth concentration, money and credit creation, credit allocation, ownership and control, institutional power, distribution, access, and allocation. ECAI already covers consequences, distributional effects, alternatives, leverage, and agency. These foundations are to be reused; the topic does not justify a new workstream or a duplicate general theory of money or inequality.
- **Gap identified:** The existing records do not yet hold this focused connecting question and design space in one place: how monetary arrangements distribute purchasing power and influence over real-resource access; how creation, distribution, and allocation differ; and whether alternative arrangements—including restricted or product-/service-specific purchasing entitlements—could improve fairness or instead create new restrictions and concentrations of power.
- **Artifact created:** [Monetary Power, Purchasing Power, and Distributive Fairness](MONETARY-POWER-PURCHASING-POWER-AND-DISTRIBUTIVE-FAIRNESS.md), a provisional research note preserving the motivation, core question, distinctions, candidate arrangements to compare, evaluation dimensions, workstream routing, and future resumption point.
- **Integration:** Added a focused subsection to the [Global Financial System Exploration Map](GLOBAL-FINANCIAL-SYSTEM-EXPLORATION-MAP.md) and a navigation entry to the [README](README.md). The topic is routed through existing Workstreams A–E and connects to ECAI where useful.
- **Boundary:** No new workstream, new core indicator, Workstream A Concept 33, currency design, policy proposal, technical build, or conclusion about the causes of inequality has been approved. Product-specific money remains an informal originating imagination, not an established category or selected solution. No focused literature review, case comparison, measurement, legal analysis, or design evaluation has yet been completed.
- **Next useful action when explicitly resumed:** Conduct a bounded conceptual and evidence review of how monetary and broader economic power become concentrated, then compare documented arrangements for distributing or restricting purchasing power and assess observed outcomes, trade-offs, and unintended effects. Do not begin implementation or reduce the question prematurely to vouchers or programmable money.


## 2026-12-09 — Preserve price, value, cost, and distribution as a future conceptual exploration

- **Origin:** While reading the 2025 System of National Accounts, the user noticed that many economic concepts—including taxes, subsidies and different valuation terms—appear connected to prices. The user speculated that goods, services, skills and prices may form a central set of economic concepts, and that many economic decisions may target prices directly or indirectly.
- **Refinement:** Preserved the insight as a provisional hypothesis: economic activity transforms resources and capabilities into goods and services; institutions and transactions organize production, exchange, distribution and use; and prices, costs, incomes, purchasing power and other valuation concepts help coordinate and shape these processes. Economic decisions may also target quantities, access, ownership, productive capabilities, risk, rights and distribution, so the economy cannot be reduced to prices.
- **Artifact created:** [The Economics of Price, Value, Cost, and Distribution](PRICE-VALUE-COST-AND-DISTRIBUTION-EXPLORATION.md). The note distinguishes price, value, cost, income, wealth, purchasing power, quantity, productivity and access; introduces basic, producer and purchasers' price as simplified SNA valuation perspectives; records possible transmission mechanisms and future questions; and identifies evidence safeguards.
- **Integration:** Added a navigation entry to the [README](README.md) and a contextual cross-reference in the [Global Financial System Exploration Map](GLOBAL-FINANCIAL-SYSTEM-EXPLORATION-MAP.md). The note reuses existing Workstreams A–E, the SNA study and retrieval foundation, the financial-system map, the monetary-power research note, and ECAI where relevant.
- **Boundary:** This is a parked cross-workstream conceptual lens, not a new workstream, replacement foundation, new core indicator, new Concept number, universal economic law, policy proposal, or mandatory research sequence. No existing foundational model, workstream definition, six core indicators, prior decision, or current project architecture was changed. No empirical analysis or detailed SNA paragraph verification was performed as part of this documentation update.
- **Next useful action when a concrete question warrants it:** Retrieve the relevant official SNA provisions and existing concept records, then test one bounded mechanism. A possible starting example is tracing one product's basic, producer and purchasers' prices alongside relevant product taxes, subsidies and trade/transport margins, while distinguishing price changes from quantity and distributional changes. This is optional, not scheduled.


## 2026-12-13 — Document the end-to-end product economic investigation framework

- **Origin:** The user wanted to move from the abstract relationships among price, value, cost and distribution to a practical investigation that follows one product through its entire economic life.
- **Artifact created:** [One Product, Its Entire Economic Life: An End-to-End Economic Investigation](ONE-PRODUCT-END-TO-END-ECONOMIC-INVESTIGATION.md). It defines a reusable method spanning resource foundations, production, aggregation, processing, logistics, wholesale and retail, final use, institutions, wider consequences and feedback.
- **Analytical coverage:** The framework distinguishes physical quantities from monetary values; prices from costs, revenue, income and profit; and basic, producer and purchasers' price as formal valuation perspectives requiring verification against the 2025 SNA. It also covers taxes, subsidies, margins, income distribution, household purchasing power, evidence classification and uncertainty.
- **Integration:** Added a navigation entry to the README. The framework reuses existing Workstreams A–E, the 2025 SNA study and retrieval resources, the Global Financial System Exploration Map, and the Price, Value, Cost, and Distribution exploration note.
- **Boundaries:** No product, country, state, market, producer or supply chain was selected. No empirical investigation, policy recommendation, business direction, new workstream, core indicator, concept number or change to the existing economic foundation was approved.
- **Next useful action when explicitly resumed:** Select a product and define its form, unit, geographic boundary, period and market; then map the evidence-accessible system before investigating specific price or cost mechanisms. Product selection is intentionally open.

## 2026-12-13 — One-product end-to-end economic investigation framework documented

- **Trigger:** A practical extension of the price, value, cost and distribution exploration: investigate one real product through the connected activities and relationships that bring it into existence and make it available to users.
- **Artifact:** Created and reviewed [One Product, Its Entire Economic Life: An End-to-End Economic Investigation](ONE-PRODUCT-END-TO-END-ECONOMIC-INVESTIGATION.md).
- **Method preserved:** Define the product and boundary; trace relevant resources and capabilities, production, aggregation, processing, logistics, wholesale, retail and final use; examine prices, costs, margins, quantities, taxes, subsidies, income, purchasing power, access, institutions, risks and wider consequences; and map feedback rather than assuming a simple linear chain.
- **Evidence safeguards:** Distinguish verified facts, documented transactions or quotations, estimates, inferences, hypotheses, unverified signals and unknowns. Keep physical quantities alongside monetary values; distinguish formal SNA valuation concepts from industry price labels; verify exact 2025 SNA provisions before technical use; and do not equate price differences with profit or statutory tax liability with economic incidence.
- **Integration:** The framework is linked from README and connected to the existing price/value/cost exploration, 2025 SNA resources, and Workstreams A–E.
- **Boundaries:** No product, country, region, market, firm, supply chain or first case has been selected. No empirical investigation, market study, business decision, policy recommendation or implementation is claimed. This is a reusable cross-workstream method, not a new workstream or economic foundation.
- **Status and resumption:** Method documented; product and geographic selection intentionally remain open. Resume only when a product case is chosen, then define its form, unit, geography, period and evidence-accessible scope before making substantive claims.


## 2026-12-15 — Establish reusable visual-asset strategy for the Bank Money Creation documentary

- **Production:** [When a Bank Makes a Loan, Where Does the Money Come From?](publishing/productions/bank-money-creation.md), production ID LIFE-PUB-001.
- **Decision:** The user approved a documentary-wide visual strategy based on a small reusable library of (1) real-world footage, (2) explanatory graphics and (3) text/atmospheric elements. Do not assume every shot or scene requires a unique image or clip.
- **Practical method:** Inventory existing approved assets first; map each asset's primary and suitable secondary scene uses; reuse footage through appropriate segment selection, crop/reframing or overlays; reuse master explanatory diagrams with controlled changes in emphasis or values; source/create new assets only where the existing library cannot explain the point adequately. Reuse must preserve accuracy, relevance, clarity, rights and context.
- **Scene application:** The bank-and-borrower balance-sheet graphic is planned for Scenes 2, 3 and 5, with a principal-repayment adaptation for Scene 9. Scene 8 uses a deposit-claim graphic. Scene 4 uses illustrative economic-activity footage. Scene 1 retains its provisional four-shot, approximately 13-second plan, but one or two suitable clips may cover multiple shots.
- **Framework review:** The [Universal Video Production Framework](https://github.com/rotji/video-production-mastery/blob/main/UNIVERSAL_VIDEO_PRODUCTION_FRAMEWORK_MASTER.md) already contained the governing principles of reuse before rebuilding, capability before tools, cost governance, storyboarding, shot/asset planning and asset management. An operational clarification was added to Stage 03 (visual-asset economy and cross-scene reuse) and Stage 05 (visual acquisition priority). This is an application refinement, not a new capability or production level.
- **Current status:** No new footage or graphics have been sourced or created, no media has been imported into the current ChatCut project, and nothing has been placed on the timeline. The next design task is the reusable bank-and-borrower balance-sheet graphic.
- **Open reconciliation:** The script body currently exposes Scenes 1–5 and 8–9 while its metadata records an original seven-scene narration. Recover the exact Scene 6–7 content and check the actual audio/recording status before assigning visuals. Do not invent missing scene content.
- **Continuity:** The production record is the detailed execution checkpoint. Update it whenever a meaningful production decision, asset, task result, blocker or resumption point changes; keep this log for meaningful chronological events rather than every minor action.


## 2026-12-15 — Parked exploration: interconnected financial claims and physical/electronic money

Reviewed the existing Global Financial System Exploration Map and Global Financial Assets and Liabilities Accounting Foundations. The broad sector-balance-sheet and counterpart-claim architecture already existed; the new question is an expansion and a more explicit investigation path, not a new programme. Added a bounded, parked future-investigation section to the map covering who holds claims on whom across households, businesses, financial institutions, governments, central banks, and the rest of the world. Added a corresponding accounting-foundations extension distinguishing physical currency, customer deposits, bank vault cash, central-bank reserves, cash loans, and account-credit loans.

The extension explicitly protects the active documentary, *When a Bank Makes a Loan, Where Does the Money Come From?*: continue production; do not let the broader exploration derail it. Return to the parked topic after the documentary checkpoint, except where a verified clarification is needed for a current scene. The cash/deposit entries are recorded as introductory accounting intuition requiring instrument- and framework-specific verification before being used as authoritative worked examples.

Updated:
- `GLOBAL-FINANCIAL-SYSTEM-EXPLORATION-MAP.md` — bounded future investigation, scope, guardrails, and return sequence.
- `GLOBAL-FINANCIAL-ASSETS-AND-LIABILITIES-ACCOUNTING-FOUNDATIONS.md` — future extension on physical currency, deposits, vault cash, reserves, and cash versus account-credit lending.

No change to the active documentary script or production status.


## 2026-12-17 — Parked future exploration: global networks, systems, and ecosystems

- **Origin:** The user extended the financial-claims discussion into a broader question: whether the global economy contains multiple networks (financial, trade, production, energy, information, human, logistics, environmental and others), and how these networks connect and influence one another.
- **Conceptual distinction established:** A **network** maps nodes and relationships; a **system** examines interacting components, processes, rules, constraints and feedback; an **ecosystem** examines the wider, evolving community of actors, institutions, resources, infrastructure and conditions. These are overlapping analytical lenses, not mutually exclusive object categories.
- **Artifact created:** [Global Networks, Systems, and Ecosystems — Future Exploration Framework](GLOBAL-NETWORKS-SYSTEMS-AND-ECOSYSTEMS-EXPLORATION.md). It preserves the definitions, provisional candidate network domains, connection types, cross-network transmission questions, mapping dimensions, evidence safeguards, possible methods, relationships to existing Lifeconomist work, and a flexible future resumption sequence.
- **Integration:** The framework is a cross-cutting lens that reuses existing Workstreams A–E and existing financial-system, accounting, product-life, price/value/cost/distribution and monetary-power records. It does not create a new workstream or duplicate the financial claims investigation.
- **Priority boundary:** This exploration is explicitly parked. The active documentary, *When a Bank Makes a Loan, Where Does the Money Come From?*, remains the production priority. No global network inventory, dataset, causal analysis, technical implementation or new production task was started. Resume this exploration only when the user explicitly chooses to do so, after checking the documentary checkpoint.
- **Status:** Conceptual framework documented; candidate taxonomy is provisional. No empirical cross-network relationship has been validated.


## 2026-12-17 — Document provider-neutral visual-asset production system

Created [Reusable Visual-Asset Production System](publishing/REUSABLE-VISUAL-ASSET-PRODUCTION-SYSTEM.md) for Lifeconomist documentaries. The system defines a capability-based, provider-neutral workflow from script analysis through visual planning, reuse, batch creation, review, rights/provenance, library registration, assembly and QA. No permanent selection of Canva, DaVinci Resolve, ChatCut, a particular image generator, storage provider or automation platform is made. Tools are provisional and evaluated against quality, editability, portability, cost, rights, hardware, reliability and lock-in risk. The first pilot is the content specification and reusable master design for LIFE-PUB-001-V03 (bank-and-borrower balance-sheet graphic). No visual asset or automation has yet been created under this system.


## 2026-12-27 — First Lifeconomist documentary completed and TikTok upload recorded

- **Production:** Completed the first Lifeconomist documentary, *When a Bank Makes a Loan, Where Does the Money Come From?* (working title; exported file: `HOW BANKS CREATE NEW MONEY.mp4`).
- **Repository review:** Inspected the existing publishing capability, production record, reusable visual-asset system, test production plan and future-episode register. The production record still described planning-only status and an unstarted timeline; that was a stale checkpoint from 2026-12-17.
- **Completed outcome:** The video was exported and uploaded through TikTok Studio. The Posts list showed one post, zero drafts, privacy **Everyone**, and initially zero views, likes and comments. The upload screen reported 1080p and 47.27 MB; the duration display differed slightly between upload and Posts list (approximately 03:13 versus 03:12), so exact runtime is not asserted here.
- **Platform checks:** TikTok's music copyright check and content check lite both displayed **No issues found** at upload. These checks do not guarantee that later moderation will not occur. The video preview played correctly in the Studio review.
- **Distribution boundary:** TikTok is recorded as listed under Posts, with public playback not independently verified during this update. The user also confirms uploading the video to YouTube and LinkedIn. Their public post URLs and playback are not yet recorded or independently verified.
- **Documentation changes:** Updated [the Bank Money Creation production record](publishing/productions/bank-money-creation.md) and [the publishing capability checkpoint](publishing/README.md). Earlier production and asset checkpoints remain historical records.
- **Next useful action:** Verify the live posts and covers on TikTok, YouTube and LinkedIn, and record their URLs. Record links and material production lessons when verified; do not reopen the edit for minor cosmetic changes without a demonstrated viewing problem.


## 2026-12-27 — Distribution confirmation: YouTube and LinkedIn

The user clarified that the completed *How Banks Create New Money* video was also uploaded to **YouTube** and **LinkedIn**, in addition to TikTok. Treat all three uploads as user-confirmed. Their public URLs, visibility and playback have not yet been independently checked or recorded. Update the production record and publishing checkpoint accordingly; do not describe YouTube or LinkedIn as unconfirmed uploads again unless new evidence changes this status.


## 2026-12-27 — Record direct publication links for the first documentary

The user supplied the direct URLs for the completed *How Banks Create New Money* video:

- **YouTube:** https://www.youtube.com/watch?v=ADvQrd-IzIc
- **LinkedIn:** https://www.linkedin.com/feed/update/urn:li:activity:7542677873455722496/
- **TikTok:** https://www.tiktok.com/@rotji_john/video/7723797814869806337

All three uploads are user-confirmed. These URLs are now preserved in the [Bank Money Creation production record](publishing/productions/bank-money-creation.md) and the [publishing capability checkpoint](publishing/README.md). The links are recorded as supplied; public accessibility, playback, current visibility and metrics have not been independently verified.

## 2026-12-28 — Document Episode 02 Nigerian bank outreach and GTBank QuickCredit findings

- **Active investigation:** Episode 02, *When You Take a Bank Loan, What Exactly Are You Signing?*, remains in Nigeria-first research. No script or production is approved.
- **GTBank product scope:** After an earlier product clarification, the research was deliberately restarted around **QuickCredit for individual customers**. Do not mix this case with QuickCredit for Business, MaxAdvance, MaxPlus or Salary Advance.
- **GTBank public evidence:** The official QuickCredit page was reviewed. The information reported from the page includes a ₦5,000–₦10 million range, up to 12 months, 2.95% monthly interest, one-off 1% credit-insurance and 1% management fees, equal monthly instalments and pre-liquidation without penalty. Public application guidance describes USSD (`*737*51*51#`), Internet Banking and GTWorld acceptance routes.
- **GTBank gaps:** The reviewed material did not show an effective/revision date, KFS, blank offer/agreement specimen, acceptance-record retention process, or confirmation of a separate promissory note, bill of exchange or other repayment instrument. It refers to salary/income domiciliation, lien/set-off/account deductions, a 48-hour document-review waiver, and transfer of defaulting accounts to third-party recovery agencies. The latter does not establish assignment or sale of the receivable. The borrower-side non-assignment wording does not settle the Bank's assignment rights.
- **GTBank contact outcome:** The support chat did not supply the missing documents or confirm whether separate instruments are used; it stated it could not refer the request internally. This is not a formal bank confirmation that such documents/instruments do not exist. Product-specific details and caveats are recorded in [Episode 02 — Nigeria-First Research and Evidence Log](publishing/future-episodes/episode-02-research-and-evidence-log.md).
- **Access Bank and UBA outreach:** The user reports that messages requesting loan documentation have been sent to both banks; neither had replied as of this update. The exact Access Bank submission channel/scope was not captured. UBA was approached for standard Personal Loan documentation. Do not record a response or delivery confirmation that has not been received.
- **Editorial decision:** No interviews at this stage. The evidence-led approach uses official legal/regulatory documents, authentic bank materials, relevant real-world footage/images, original explanatory graphics, narration and on-screen source references.
- **Research boundary:** Absence of a public document or a bank response is not proof that a promissory note or assignment does not exist. No conclusion has been reached that ordinary bank lending is a purchase of borrower-issued securities. Continue with the common document checklist when Access Bank or UBA responds; do not repeat the same GTBank request without a new route or evidence.


## 2026-12-28 — Continue Episode 02 research without waiting for bank replies

- **Decision:** Access Bank and UBA outreach remains open, but neither response is a prerequisite for continuing independently available Nigerian legal and regulatory research. No script or production is approved.
- **Research reviewed:** CBN Consumer Protection Regulations 2019 provisions on customer documents, pre-contract disclosure, KFS, draft-contract review/cooling-off and credit-contract information were flagged for exact clause-by-clause re-verification. The 2024 CBN revised-regulations document is an exposure draft and must not be presented as enacted law without a final instrument.
- **CBN credit-facility circular:** The 26 August 2019 circular on new offer-letter wording was recorded as prescribing a repayment undertaking in covered bank offer letters/loan agreements. It does not prove that a borrower issues a negotiable promissory note or that a bank purchases one.
- **Nigeria Tax Act correction:** Corrected the earlier research-log reference: section 129, not section 128, is the Act's promissory-note provision for Chapter Five purposes. Section 128 concerns bills of exchange in that tax chapter. Keep the tax definition distinct from the general negotiable-instrument analysis under the Bills of Exchange Act.
- **Next work:** Verify the authoritative current Nigerian Bills of Exchange Act text and amendments; recheck exact CBN regulatory wording and status; read relevant Nigeria Tax Act provisions/schedules; then compare authentic public lender forms already located. Access Bank and UBA responses can be integrated later.
- **Guardrails:** No interviews at this stage; no unsupported claim that a bank purchases a promissory note; unknown means unknown, not non-existence. GitHub remains the canonical continuity record, and meaningful findings/corrections/decisions/next actions are to be documented before moving on.


## 2026-12-28 — Episode 02 research checkpoint and documentation rule

Continued the Nigeria-first research for Episode 02, *When You Take a Bank Loan, What Exactly Are You Signing?* Access Bank and UBA requests remain unanswered, but the user decided not to wait for them before proceeding with independent legal/regulatory research.

**Material statutory correction:** The Nigeria Tax Act 2025 provisions were checked again against the official National Assembly Gazette. Section 128 concerns bills of exchange; section 129 concerns promissory notes. The section 129 definition is expressly for Chapter Five (taxation of dutiable instruments) and must not be treated as the general Bills of Exchange Act test for a negotiable promissory note. Earlier references assigning the tax promissory-note definition to section 128 are superseded.

**Research position:** The CBN 2019 credit-facility circular prescribes repayment undertaking wording in covered offer letters/loan agreements; it does not establish that every borrower issues a negotiable note or that the bank purchases one. The CBN Consumer Protection Regulations 2019 provisions on disclosure, KFS, contract review/cooling-off and credit-contract information require exact clause/status verification before any script-level claim. The 2024 revised-regulations document located is an exposure draft, not proof of enacted replacement rules. Union Bank's cash-backed form and Daylight Microfinance Bank's form remain limited product/institution examples requiring provenance, currentness and legal-effect checks.

**Next research action:** Verify the current authoritative Nigerian Bills of Exchange Act text and amendment history; then compare its formal requirements with the real lender documents already located. Continue checking the tax Act provisions/schedules and CBN rule status. Bank replies may be incorporated if received, but are not a blocker.

**Standing workflow rule confirmed by the user:** document every meaningful research finding, decision, source correction, uncertainty and next action in GitHub before moving to the next stage. GitHub is the canonical continuity record for resuming work without repeating investigations. No interviews at this stage; no script or production until the evidence gates are met.


## 2026-12-28 — Episode 02: Nigerian Bills of Exchange Act and case-law research

Reviewed the PLAC 2004 Laws of Nigeria text of the Bills of Exchange Act (Cap. B8). It reproduces the 1917 Act and displays an amendment reference to 1964 No. 20. PLAC's FAQ confirms the LFN 2004 compilation is revised only to 31 December 2002 and has not been updated as a compilation. No later amendment/repeal was identified in this search, but the post-2002 legislative history remains open; do not claim a conclusive current-status verification.

Key provisions recorded in the Episode 02 evidence log: s2 definitions of delivery, holder and issue; s85 promissory-note formal requirements; s86 delivery to payee/bearer; s90 maker liability; s91 application of relevant bill provisions to notes; and ss31–32 on negotiation/endorsement/delivery as relevant through s91. A loan repayment covenant should not be labelled a negotiable promissory note without testing the actual wording and all relevant requirements.

Three case-law leads were reviewed and documented with limits:
- *Beloxxi & Company Ltd & Anor v South Trust Bank & Ors* [2014] NGCA 27: a specific corporate/export-finance loan included a separate promissory note and letter agreement; a guarantee/subrogation and later assignment of loan documents were also involved. The decision is useful to distinguish the note, loan, guarantee, subrogation and assignment; it does not prove ordinary retail bank lending is a purchase of borrower notes.
- *F.S.B. International Bank Ltd v Imano Nigeria Ltd & Anor* (SC 25/1995, 6 July 2000): borrower-issued notes to a seller and bank confirmation/signatures were disputed; the Supreme Court allowed the appeal because the bank had a real defence requiring trial. It is not a final merits ruling that the bank guaranteed/endorsed the notes.
- *Chief Obaseki v African Continental Bank Ltd & Anor* (FSC 538/1963, 17 November 1965): signature per procuration and actual authority; useful only for agency/signature questions.

**Interpretive update:** Separate promissory notes do occur in some Nigerian corporate-credit transactions, but the cases do not establish universal practice or a general “bank purchases the note” mechanism. The note's creation/delivery at origination must be kept separate from any later transfer/assignment/subrogation.

**Next:** test the Union Bank and Daylight MFB public forms against ss85–86, including whether a payee and delivery are evidenced; then verify exact CBN consumer-protection provisions/current status and relevant Nigeria Tax Act provisions/schedules. Access Bank and UBA replies remain non-blocking. No interviews; no script/production yet.


## 2026-12-28 — Episode 02: compare public Union Bank and Daylight MFB forms

Reviewed the bank-hosted Union Bank cash-backed facility PDF and the Daylight Microfinance Bank one-page loan request form against the Bills of Exchange Act ss85–86 test.

- **Union Bank:** the cash-backed offer is explicitly framed as a loan facility (overdraft or time loan), with amount/tenor, repayment of facility amount plus capitalised interest at tenor end, lien over fixed-deposit/investment funds, set-off/comfort, conditions precedent and signed offer acceptance. No separate promissory note was identified in the pages reviewed. This is a limited product example; the 2020 file path and no visible revision date mean current use is not confirmed.
- **Daylight MFB:** the bank-hosted one-page form contains a section printed “PROMISORY NOTE” and says the borrower promises to repay principal plus interest. However, the specimen leaves the amount and borrower identity blank; the note paragraph does not itself state a payment date/maturity; its relationship to the offer-letter schedule is unclear; and the extracted layout does not establish separate execution or delivery. The form is evidence of an intended note section, not conclusive proof that a completed instrument meets every statutory requirement.
- **Comparison:** the documents differ by institution type and product. Union Bank's reviewed form is a loan offer with repayment and collateral terms; Daylight's form explicitly includes a promissory-note section. Neither proves that a lender purchased a note from the borrower. Do not generalise either example to all Nigerian lending.

**Next:** verify the exact CBN Consumer Protection Regulations 2019 clauses/current status, then read the relevant Nigeria Tax Act 2025 chargeable-instrument and loan-capital provisions/schedules. Preserve the distinction between tax treatment, negotiability, collateral, assignment and purchase. Access Bank/UBA replies remain non-blocking; no interviews, script or production yet.


## 2026-12-28 — Correct statutory numbering and verify CBN consumer-protection clauses

A direct line-by-line check of the official National Assembly-hosted Nigeria Tax Act 2025 Gazette copy identified an error in the preceding checkpoint. **Correct numbering:** s127 bill of exchange; s128 promissory note (both for Chapter Five tax purposes); s136 duty on loan capital (with exclusions for overdrafts and loans not exceeding 12 months, plus an on-lending rule); s137 marketable security; s138 appraisements. The Act states commencement on 1 January 2026. The Ninth Schedule lists promissory notes at 0.1% ad valorem and loan capital at 0.125%, subject to the full charging provisions and schedule conditions. The s128 tax definition is expressly purpose-limited and is not the Bills of Exchange Act negotiability test. The previous entry reversing sections 128/129 and shifting 137/138 is superseded.

Source: official Gazette, Nigeria Tax Act 2025, Act No. 7 of 2025, National Assembly-hosted copy: https://www.nass.gov.ng/documents/download/11249.

Rechecked the official CBN Consumer Protection Regulations 2019. Relevant exact clauses include 4.1.1–4.1.6 (document clarity/durability, oral explanation where needed, written disclosure and explanation of technical terms); 4.3.1, 4.3.4–4.3.6 (pre-contract disclosure, consumer-loan KFS, two-day draft review unless waived in writing, three-working-day cooling-off unless waived in writing); 4.4.3–4.4.4 (minimum credit-contract content and free monthly loan statements); 4.5.1 (specific credit-facility disclosures); and 5.2.2–5.2.3 (repayment-capacity and credit-history checks).

The CBN's 8 February 2024 letter calls Revised Consumer Protection Regulations 2.0 an exposure draft. CBN's reforms page and a 27 November 2025 CBN circular reference the 2019 Regulations, supporting the view that the 2019 instrument was still being relied on by CBN in late 2025. Continue checking for any final replacement instrument before making an unqualified current-status claim.

**Next:** finish reading relevant Nigeria Tax Act charging provisions and Ninth Schedule carefully; verify whether any later CBN final revised instrument has been issued; then proceed to the UK comparison only after Nigeria's document and legal analysis is sufficiently grounded. GitHub remains the canonical work record.


## 2026-12-28 — Final Gazette verification of Nigeria Tax Act numbering and schedule scope

A direct check of the official National Assembly-hosted Gazette arrangement and operative text establishes the correct numbering: **s127 bill of exchange; s128 promissory note; s136 duty on loan capital; s137 marketable security; s138 appraisements.** Section 128's definition is expressly for Chapter Five tax purposes. This final Gazette check supersedes earlier contradictory notes in the research chronology; use the Gazette rather than conflicting search snippets or secondary summaries.

The Ninth Schedule lists bill of exchange of other kinds at 0.10% ad valorem and promissory notes (cross-referenced to bills of exchange) at 0.10%. Loan-capital duty is 0.125%, with listed exclusions including bank overdrafts, loans not exceeding 12 months and on-lending arrangements. Section 136 is framed around loan capital of a company and debt raised by a corporation/company/body established in Nigeria; do not apply it indiscriminately to ordinary individual consumer loans. A tax/stamp-duty category or rate does not prove that a particular loan covenant is a negotiable promissory note or that a bank purchases it.

Official source: https://www.nass.gov.ng/documents/download/11249 (Nigeria Tax Act 2025, Act No. 7, Gazette No. 117, 26 June 2025).


## 2026-12-28 — Nigeria Tax Act CTC reconciliation and CBN consumer-protection status

A source discrepancy was found between the Nigeria Revenue Service website's linked Nigeria Tax Act PDF and the copy released by the National Assembly as the Certified True Copy (CTC) in January 2026. The National Assembly's 5 January 2026 statement says the certified Acts released by the National Assembly are the only authentic/authoritative versions and asks the public to disregard other non-certified versions. The accessible CTC/final approved copy linked from Premium Times' 4 January 2026 CTC download page gives Chapter Five numbering: s127 bill of exchange; s128 promissory note; s136 duty on loan capital; s137 marketable security; s138 appraisements. The NRS-hosted PDF currently shows shifted numbering (s128 bill, s129 promissory note, and subsequent provisions shifted). This discrepancy is documented; do not speculate about its cause. Use the National Assembly CTC as the working primary text, and seek a direct certified copy from the Clerk if needed for formal legal reliance.

CTC Chapter Five findings: s123 charges duties on specified instruments executed in Nigeria or relating to Nigerian property/matters; s124 provides duty-denotation methods; s125 requires stamping chargeable instruments within 30 days of execution; s126 generally excludes unstamped dutiable instruments from court/arbitration/evidentiary use, subject to a criminal-proceeding exception; s127 defines bill of exchange for Chapter Five; s128 defines promissory note for Chapter Five; s136 defines qualifying loan capital and excludes overdrafts, loans not exceeding 12 months and specified on-lending; s137 addresses instruments made to issue marketable securities. Ninth Schedule: promissory note (see bill of exchange) 0.1% ad valorem; bill of exchange of any other kind 0.10%; loan-capital duty 0.125% with listed exclusions; separate conversion/consolidation loan-capital duty 0.1%. Do not invent the missing/unclear person-liable field for the promissory-note row.

Key interpretation: tax classification and stamp-duty rates do not prove that a particular loan covenant is a negotiable note, nor that a bank purchases one. Section 136 concerns defined corporate/body loan capital, not a blanket tax on individual consumer loans. Section 137 does not turn every ordinary loan agreement into a marketable security. The Bills of Exchange Act remains the separate source for negotiability/formalities.

CBN status: the 2019 Consumer Protection Regulations remain hosted by CBN; its 2024 revised regulations are still described as an exposure draft. CBN's 27 November 2025 advertising-compliance circular expressly cites the 2019 Regulations, and CBN's 2026 Nigeria Payments System Vision 2028 publication also refers to them. No final replacement instrument was located in this pass. This is evidence of continued CBN reliance, not an absolute certification that no later amendment exists.

Exact CBN provisions rechecked: 4.1.1–4.1.6 (document clarity/durability, explanation, written terms and technical language); 4.3.1, 4.3.4–4.3.6 (pre-contract disclosure, KFS, two-day review unless written waiver, three-working-day cooling-off unless written waiver); 4.4.3–4.4.4 (minimum credit-contract terms and free monthly loan statements); 4.5.1 (specific credit-facility disclosures); 5.2.2–5.2.3 (repayment capacity and credit history).

Sources: National Assembly CTC release statement https://von.gov.ng/house-of-reps-releases-tax-acts-to-public/ ; CTC download page https://www.premiumtimesng.com/news/top-news/847380-download-certified-true-copies-of-nigerias-new-tax-laws.html ; direct accessible CTC PDF https://media.premiumtimesng.com/wp-content/files/2026/01/Final-Approved-Copy-for-Print-NIGERIA-TAX-ACT-2025.pdf ; NRS tax law page https://www.nrs.gov.ng/tax-laws/nigeria-tax-act ; CBN 2019 Regulations https://www.cbn.gov.ng/out/2019/ccd/cbn%20consumer%20protection%20regulations.pdf ; CBN 2025 circular https://www.cbn.gov.ng/Out/2025/CD/COMPLIANCE%20WITH%20REGULATORY%20PROVISIONS%20ON%20ADVERTISEMENT%20AND%20IMMEDIATE%20WITHDRAWAL%20OF%20NON-COMPLIANT%20ADVERTISEMENTS.pdf ; CBN 2026 Payments System Vision 2028 https://www.cbn.gov.ng/Out/2026/CCD/Nigeria%20Payments%20System%20Vision%202028.pdf.

**Next:** obtain a direct National Assembly CTC if possible; check post-commencement amendments/regulations; finish the Bills of Exchange Act legislative-history check; then synthesise Nigeria evidence by loan/product category before moving to the UK comparison. No interviews, script or production.


## 2026-12-28 — NRS Information Circular 2026/04 and Bills of Exchange Act status

Reviewed the Nigeria Revenue Service's Information Circular 2026/04, published 29 June 2026. It replaces FIRS Circular 2021/12 and explains administration of stamp duties under Chapter Five and the Ninth Schedule of the Nigeria Tax Act 2025. It sets out the 30-day stamping rule, the NRS/State-FCT allocation of collection responsibility, and broad categories of chargeable instruments. It lists promissory notes at 0.1% ad valorem, with the liable-person cell blank in the schedule. It also describes a general fixed ₦1,000 duty for agreements/contracts subject to listed exclusions; whether a specific credit document falls within this entry or a specific instrument/exemption requires document-level analysis.

The circular's loan-capital summary uses broad “any person” language, while the National Assembly Gazette CTC s136(1) refers to loan capital of a company and s136(2) defines the debt by reference to a corporation, company or body of persons formed/established in Nigeria. Use the Act's exact wording as primary law and do not broaden its scope based solely on circular shorthand. The CTC Ninth Schedule lists borrower as liable for loan-capital duty; the circular's beneficiary-of-disbursement example relates to the statutory on-lending proviso and must not be generalised to all loans.

The NRS circular itself cites s123, Chapter Five and the Ninth Schedule, which aligns with the National Assembly CTC and differs from the differently edited/renumbered Chapter Five extracted from the NRS-hosted Act PDF. Keep the source discrepancy on record; do not speculate about the cause. The NRS circular does not establish that banks purchase borrower promissory notes.

Bills of Exchange Act: PLAC's text is the 1917 No. 38 enactment and shows 1964 No. 20 amendment markers. Sections 85–91 govern promissory notes; s85 is the correct definition (a 2026 secondary article mis-cited s83). CAMA 2020 s97 addresses company execution of bills/notes and refers to the Act but is not a general change to the s85 test. PLAC/LFN 2004 and Nigeria Law Check both describe the text as LFN 2004 / law as at 31 December 2002. No post-2002 amendment or repeal specifically changing the Act was located in this pass, but that is not conclusive proof of none.

Sources: PLAC Act https://placng.org/lawsofnigeria/print.php?sn=50 ; Nigeria Law Check s85 https://nigerialawcheck.com/laws/bills-of-exchange-act-cap-b8/85 ; CAMA 2020 s97 https://ng.brownledger.com/companies-and-allied-matters-act-2020/ ; NRS circular https://www.nrs.gov.ng/uploads/INFORMATION_CIRCULAR_ON_CLARIFICATION_ON_DUTIABLE_INSTRUMENTS_30_05_2026_98e1159e24.pdf ; National Assembly CTC https://nass.gov.ng/documents/download/11249.

**Next:** build a product-category evidence matrix for consumer personal loans, salary-backed/digital loans, overdrafts, cash-backed loans, SME/corporate lending and microfinance. Track documents, separate notes, covenants, collateral, assignment, stamp-duty treatment and evidence of any sale/purchase. Keep post-2002 legislative-history verification open. Access Bank and UBA replies are non-blocking. No interviews, script or production.


## 2026-12-28 — Episode 02 Nigeria evidence matrix, Part 1: consumer personal loans

Reviewed current public bank pages and available blank/sample borrower documents for GTBank QuickCredit, Access Bank Personal Loan, Access Bank Small Ticket Personal Loan (STPL), and UBA Personal Loan. This is a document-availability review, not a representative survey of all bank lending.

**GTBank QuickCredit:** prior public review recorded digital acceptance through USSD/Internet Banking/GTWorld, loan terms, salary/income domiciliation, lien/set-off/account deduction and third-party recovery. No public blank KFS/full agreement specimen or separate promissory note was located. Customer-service chat did not resolve whether a separate note exists. Mark that question unknown, not “no note”.

**Access Personal Loan:** current product page describes up to 36 months and salary-based eligibility. Current four-page application form asks for borrower/employment/loan details and contains employee/employer salary-domiciliation undertakings. It says the loan is governed by the application and attached terms, with written offer/acceptance to follow. The form allows Access Bank to transfer its interest in the facility and associated security to another lender/bank/institution without first seeking borrower permission, and contains set-off/account-combination wording. The downloaded four-page PDF does not include the full terms/offer. No promissory-note heading or separate note appears in the pages reviewed. Source: https://www.accessbankplc.com/personal/borrowing/personal-loan ; https://www.accessbankplc.com/access/media/Media-PDF-Attachment/Personal-Loan-Application-Form.pdf.

**Access STPL:** current product page describes a digital salary-linked 12-month loan with no collateral/conventional paperwork. The current linked terms identify a time loan, 360-day tenor, 7% monthly interest, 1% management fee and 1.2% credit-life insurance; salary domiciliation, account debit and BVN-linked account sweep; electronic acceptance through USSD/ATM/apps/Internet Banking; CBN-style repayment covenant; set-off; and bank assignment rights. The terms include a clause allowing the lender to convert the facility to “overdraft, advances, commercial papers and other money market instruments available to the Lender”. A search of the eight-page terms found no “promissory” reference or separate note. The March 2024 KFS is explicitly not an offer/contract and gives a ₦100,000 sample, 54.02% APR, total repayment ₦153,282.39, and total credit cost ₦53,282.39; the sample is dated and not a guarantee of current individual terms. Sources: https://www.accessbankplc.com/personal/borrowing/small-ticket-personal-loans ; https://www.accessbankplc.com/access/media/documents/Small-Ticket-Personal-Loan-T-C.pdf ; https://www.accessbankplc.com/access/media/documents/Small-Ticket-Personal-Loan_Key-Facts-Statement.pdf.

**Interpretive caution on Access STPL conversion clause:** it does not expressly say that the borrower issues commercial paper or a promissory note, nor that the bank purchases such an instrument. It is ambiguous on its face and should be put to Access Bank: what “convert” means, what new instrument/document (if any) is created, whether fresh consent is needed, and how the original obligation changes. Assignment rights in the same document are separate from a sale/purchase of a borrower note.

**UBA Personal Loan:** current product page states up to ₦30m, up to 60 months, 1% management fee, salary account, approved employer, and an executed offer letter detailing terms before disbursement to the salary account. The public two-page consumer loan application form (July 2022 URL path) includes personal loan, salary advance and revolving overdraft options, amount/tenor/purpose, account and other-borrowing information, repayment mode and applicant signature. It does not include a full offer letter/facility agreement and no promissory-note reference was found in the form or product page. The date/path means it should be treated as an older specimen pending confirmation that it remains current. Sources: https://www.ubagroup.com/nigeria/personal-banking/loans-payments/personal-loan/ ; https://www.ubagroup.com/nigeria/wp-content/uploads/sites/3/2022/07/Consumer-Loan-Application-Form-reviewed.pdf.

**Cross-product finding:** the reviewed public packs frame consumer products as loan applications/facilities or time loans, with offer/acceptance, repayment covenants, salary/account repayment arrangements and set-off/security. Access's forms also contemplate assignment/transfer of the bank's interest in the facility. No separate promissory note was located in the specific public consumer documents reviewed. This does not establish that no customer ever executes one, because the complete accepted agreements and customer-specific records are not publicly available. No document reviewed establishes that the bank purchases a borrower promissory note at origination.

**Priority follow-up:** Access Bank — clarify the STPL conversion clause, whether a separate note/commercial paper is issued, whether conversion requires fresh acceptance, the precise scope of assignment, and whether customers receive accepted terms/acceptance records. UBA — confirm whether the 2022 form remains current and provide blank current offer/KFS/facility/security documents, including any note. GTBank — clarify whether QuickCredit uses any separate electronic or paper note and what acceptance record is given to the customer. No outreach sent in this checkpoint; these are questions for the pending institutional responses.

**Next:** compare overdrafts and cash-backed facilities, then SME/corporate and microfinance. Keep Nigeria first. No interviews, script or production.


## 2026-12-28 — Episode 02 Nigeria evidence matrix, Part 2: overdrafts and cash-/asset-backed facilities

Reviewed public product pages and bank-published forms/terms for UBA personal overdraft, Stanbic IBTC digital overdraft, Access Bank Cash-Backed Loan, UBA Asset-Backed Loan and an older Union Bank Cash-Backed Facility specimen. This is a limited document review, not a survey or legal opinion.

**UBA personal overdraft:** current product page describes up to ₦3m on a current account for up to six months; 5% of amount borrowed repaid every 30 days when salary is paid, with outstanding balance due at the end of six months. Salary-linked eligibility. No full agreement or separate promissory note specimen linked. Source: https://www.ubagroup.com/nigeria/personal-banking/loans-payments/overdraft/.

**Stanbic IBTC digital overdraft:** bank-published short terms define an overdraft as a limit marked on the customer's account; drawings due within 30 days; payable on demand; payment waterfall applies interest then fees then principal; bank may reduce limit on notice; set-off, legal recovery and credit-bureau clauses. No separate promissory note appears in this short PDF. The document appears older (circa 2017 in search indexing); current use unconfirmed. Source: https://www.stanbicibtcbank.com/static_file/Nigeria/nigeriabank/Downloads/Overdraft_Ts%26Cs.pdf.

**CBN Guide to Charges:** the extant 2020 Guide took effect 1 January 2020 and replaced the 2017 Guide. A revised CBN Guide PDF dated 21 April 2026 is expressly marked **EXPOSURE DRAFT**, with comments invited by 8 May 2026. Its overdraft checklist (borrower details, purpose, limit, APR, variable-rate notice, penalties, collateral, insurance, repayment/call-in rights, tenor) is useful as proposed disclosure guidance but must not be presented as a binding final rule. No final replacement was established in this pass. Sources: https://www.cbn.gov.ng/out/2019/ccd/guide%20to%20charges%20by%20banks%20other%20financial%20and%20non-financial%20institutions%20eff%20jan%201%202020.pdf ; https://www.cbn.gov.ng/Out/2026/CCD/Signed%20Guide%20to%20Charges%20April%202026.pdf.

**Access Bank Cash-Backed Loan:** current digital product page says eligible customers with qualifying Access fixed deposits may borrow up to 85% of investment value (product cap ₦10m), with maximum 12-month tenor. Repayment due every 30 days; automatically due on investment pre-liquidation or maturity; automatically deducted; if account unfunded, recovery from later inflows and/or collateral investment. Full accepted digital contract/lien document not public on the product page. Source: https://www.accessbankplc.com/personal/borrowing/cash-backed-loan.

**UBA Asset-Backed Loan:** current page describes secured credit against fixed deposits, Treasury Bills or Federal Government Bonds, without liquidating the investment; up to 12 months with rollover. Listed documents include loan application, request letter, original investment certificate, letter of lien/set-off and memorandum of charge over investment; FAQ says executed lien/set-off/charge and offer-letter acceptance. This is direct evidence of a loan secured by an asset charge, not evidence the bank buys the investment or a promissory note. Full facility/charge specimens are not linked. Source: https://www.ubagroup.com/nigeria/personal-banking/loans-payments/asset-backed-loan/.

**Union Bank Cash-Backed Facility:** older 2020 public PDF has application and offer/acceptance sections. Facility type can be ticked as overdraft or time loan; offer describes a loan facility with amount, tenor, interest and fees; security includes lien on fixed-deposit/investment account and letter of set-off/comfort; drawdown requires accepted offer and executed lien form. Later pages authorize lien and set-off against pledged investment/deposits on default. No separate note appears in reviewed pages. Current status of the specimen is unconfirmed. Source: https://unionbankng.unionbankng.p.azurewebsites.net/wp-content/uploads/2020/11/CASH-BACKED-APPLICATION-FORM-FD-_-TBILLS.pdf.

**Cross-product conclusion:** overdrafts are presented as account credit limits with contractual repayment obligations; cash-/asset-backed products are presented as loans secured by liens, set-off rights or a memorandum of charge over deposits/investments. A security interest or set-off right is not by itself a sale/purchase of the collateral or a promissory note. Where securities such as T-bills/bonds are pledged, the actual charge, custody/registration and enforcement documents are needed to identify the bank's precise rights. No separate borrower promissory note was located in the specific public documents reviewed, but complete customer agreements were not available; absence in a public specimen is not proof of universal absence. No evidence of bank purchase of borrower note found.

**Next:** investigate SME/corporate term lending and microfinance, where separate notes, guarantees and debentures may appear. Keep product categories distinct; no interviews, script or production.


## 2026-12-28 — Episode 02 Nigeria evidence matrix, Part 3: SME and corporate lending

Reviewed public business-lending material from Access Bank, Sterling Bank and Standard Chartered Bank Nigeria. Source quality varies; this is not a representative survey or legal opinion.

**Access Bank Instant Business Loan:** bank-published terms describe a 180-day time loan for registered businesses/corporate account holders, with repayment from account inflows and debit mandate. Conditions include executed offer letter, board resolution for a body corporate, incorporation documents, promoter/majority-shareholder personal guarantee and notarised net-worth statement, lien/set-off and direct debit mandates. Clause 12 permits conversion into overdraft, advances, commercial papers and other money-market instruments; this is ambiguous and does not prove the borrower issues commercial paper or that the bank purchases a note. Assignment clause permits the bank to assign facility rights/title/interest/obligations without borrower consent; this is permission, not evidence of an actual transfer. A text search of the PDF found no “promissory” reference. Source: https://investorrelations.accessbankplc.com/AccessBankGroup/media/Documents/Instant-Business-Loan-T-C.pdf.

**Access MSME Finance Loan:** published terms describe working-capital and asset-finance facilities, with bank approval and offer-letter terms, repayment from business cash flow and bank assignment rights. The web page did not expose complete readable terms in the research tool. No note or sale agreement established from accessible text. Source: https://cashflow.accessbankplc.com/terms-and-condition.

**Sterling SME products:** current product page lists Business Support Facility, distributorship finance (expressly an overdraft), contract finance (local purchase-order finance, contract finance and invoice discounting), and asset finance. Documentation varies by product and can include MSME application, bank statements, stock position, registration records, audited financials, board resolution, confirmed invoices, purchase orders and contracts. The page does not publish complete facility/security contracts or promissory-note specimens. Invoice discounting must be investigated under its own operative purchase/assignment and recourse documents; do not assume it is a true sale or a promissory-note purchase. Source: https://sterling.ng/sme/loan-products/.

**Standard Chartered Business Banking General Terms (2018-vintage):** booklet identifies as BB_Booklet_NG_2018_v1, publication-date field placeholder. Treat as historical framework, not confirmed current. It describes facility letter plus application, product terms and general terms as the facility agreement; bank may require separate collateral documents; borrower agrees to repay money lent, interest and costs; security may include mortgage, charge, pledge, lien or security assignment. Trade lending may involve the bank paying suppliers directly, so loan proceeds need not be credited to the borrower's account. Text search for “promissory note” found no match in the general booklet, but product-specific documents may differ. Source: https://www.sc.com/global/av/ng-business-banking.pdf.

**Cross-product finding:** SME/corporate credit is heterogeneous: time loans, working-capital loans, overdrafts, asset finance, contract finance, invoice discounting and trade facilities. Board resolutions, promoter guarantees and collateral instruments are additional approvals/security, not proof of a negotiable note. Assignment rights are not evidence that an assignment actually occurred and are distinct from negotiation of a promissory note. No public source reviewed establishes bank purchase of a borrower promissory note as the standard origination mechanism for ordinary SME/corporate credit.

**Unresolved:** Access's conversion clause; precise assignment/transfer under business facilities; Sterling invoice discounting true-sale/recourse status; current Standard Chartered terms; whether separate notes/debentures are required for specific products. Need operative facility, security, receivables assignment/purchase, and any note specimens before conclusions.

**Next:** review microfinance lending separately. Use only blank/public institutional documents; do not reproduce personal customer data from online offer letters or account-specific pages. Then synthesize Nigeria evidence and open documentary requests before UK comparison. No interviews, script or production.


## 2026-12-28 — Episode 02 Nigeria evidence matrix, Parts 3–4: SME/corporate and microfinance lending

**SME/corporate review:** Access Bank Instant Business Loan terms describe a 180-day time loan, account-inflow repayment, offer letter, corporate board resolution, incorporation documents, promoter guarantee, lien/set-off and direct debit. A clause permits conversion into overdrafts, advances, commercial papers and other money-market instruments; it is ambiguous and does not prove borrower issuance or bank purchase of commercial paper/note. The bank may assign facility rights; permission is not evidence an assignment occurred. Source: https://investorrelations.accessbankplc.com/AccessBankGroup/media/Documents/Instant-Business-Loan-T-C.pdf. Access MSME Finance terms describe working-capital and asset-finance products but complete text was not accessible: https://cashflow.accessbankplc.com/terms-and-condition. Sterling lists working-capital, distributorship overdraft, contract finance, invoice discounting and asset finance, but no full contracts: https://sterling.ng/sme/loan-products/. Standard Chartered Nigeria Business Banking general terms booklet is 2018-vintage, not confirmed current; describes facility letter and security (mortgage, charge, pledge, lien, security assignment), and says trade lending may involve direct supplier payment: https://www.sc.com/global/av/ng-business-banking.pdf.

**SME/corporate interpretation:** product structures vary (time loans, working capital, overdrafts, asset finance, contract finance, invoice discounting and trade facilities). Board resolutions, guarantees and collateral are not themselves negotiable notes. Assignment clauses are not proof of actual transfer and are distinct from negotiation of a promissory note. Invoice discounting requires its operative agreement and recourse provisions before classifying as true sale or secured loan. No public source reviewed establishes purchase of a borrower promissory note as the standard mechanism for ordinary SME/corporate origination.

**Microfinance review:** CBN describes MFBs as licensed companies providing services including savings/deposits and loans; common microfinance features include small loans/savings, absence of asset-based collateral and simplicity, targeting low-income, underserved and informal-sector clients. This is a general description, not a universal loan-contract rule. Source: https://www.cbn.gov.ng/faqs/.

Daylight MFB's undated blank loan request form includes repayment covenant, guarantor spaces and a separately headed “PROMISORY NOTE” section promising repayment of principal plus interest. This is a notable explicit note-form example, but its date/current use, legal qualification under Bills of Exchange Act s85, completion/delivery in real transactions and any subsequent negotiation/transfer are unverified. The misspelling in the heading does not determine legal effect. Source: https://www.daylightmfb.com/images/Loan_request_letter.pdf.

Firmus MFB's online Buy Now Pay Later form/terms provide repayment plan, cheque/direct debit/standing order/electronic payment, credit-reference authority and default/recovery clauses. It allows assignment of rights/title/interest under the agreement to an external collection agency; this does not establish sale of the receivable or a promissory-note purchase. Its general terms page lists guarantor forms, offer letter, stock hypothecation, and cheques for repayment where applicable; a cheque is not automatically a promissory note. Sources: https://www.firmusmfb.com/buy-now/ ; https://www.firmusmfb.com/loan-terms-and-agreement/.

Wesley MFB's published digital terms say a binding loan agreement can be accepted electronically; a product Loan Offer and security documents form part of the complete contract. Security may include salary domiciliation, cash collateral, guarantors, movable/fixed assets, receivables or insurance. Bank may assign/transfer rights and obligations where lawful; text search of public terms found no “promissory” or “sale” match. Product-specific documents may differ. Source: https://wesleymfb.com/loan-terms-conditions/.

Light MFB's public application captures business ownership/activity, loan amount/tenor, purpose and repayment source; full agreement not located. Source: https://lightmfb.com/loan-application/.

**Cross-MFB finding:** microfinance public materials show contractual repayment promises, guarantees, cheques, hypothecation, salary/account mandates and digital acceptance. Daylight is a specific form containing express promissory-note wording; it is not proof all MFBs or all loans use notes. No reviewed source establishes an MFB purchasing borrower promissory notes as the standard origination mechanism.

**Next:** synthesize all Nigerian categories and map strong evidence, limited evidence, unknowns and unresolved documents before UK comparison. No interviews, script or production.


## 2026-12-28 — Episode 02: consolidated Nigeria evidence assessment

Consolidated evidence across consumer personal loans, overdrafts, cash-/asset-backed loans, SME/corporate lending and microfinance. This is a targeted public-document/case-law review, not a representative survey or legal opinion.

**Bills of Exchange Act:** PLAC searchable LFN 2004 compendium (https://www.placng.org/lawsofnigeria/view2.php?sn=50) states s85(1) promissory-note elements: unconditional written promise, signed by maker, to pay on demand or at a fixed/determinable future time, a sum certain in money to/order of specified person or bearer; s85(2) maker's own-order note requires maker endorsement; s85(3) pledge of collateral does not by itself invalidate note; s86 delivery to payee/bearer is necessary; s90 maker engages to pay according to tenor; s91 applies bill rules to notes with modifications; s98 preserves compatible common-law/merchant-law rules. **Source limitation:** PLAC's LFN 2004 compilation reflects law as at 31 December 2002; current official consolidation and exhaustive post-2002 amendment history have not yet been established. Treat as starting text, not final current-status proof.

**Court of Appeal: Beloxxi & Company Ltd & Anor v South Trust Bank & Ors (2014) NGCA 27:** https://sheriahub.com/cases/ng/caselaw/beloxxi-company-limited-anor-v-south-trust-bank-ors-l-894-of-2012-2014-ngca-27-27-february-2014. A Nigerian manufacturing company received a US$2.2076m export-finance loan in 2003; loan documents included a promissory note and letter agreement, plus personal guarantee. US Ex-Im Bank guaranteed the lender; after borrower default, Ex-Im paid and was subrogated, with loan/documents assigned through PEFCO. Court of Appeal upheld recovery based on loan documentation, note, guarantee and subrogation/assignment arrangement. This proves notes can accompany some corporate/export-finance loans and can be assigned/endorsed in a later guarantee/transfer structure. It is not evidence that ordinary consumer loans or all domestic commercial loans use notes, nor that the original bank purchased the note as the loan-origination mechanism. Distinguish the Court's reasoning from counsel submissions reproduced in the judgment.

**CBN Collateral Transactions Regulations 2014:** https://www.cbn.gov.ng/Out/2014/DFD/Collateral%20Registry%20Regulations%202014.pdf. Regulation 2 defines account receivable as a right to receive value from a third-party obligation/book debt but excludes negotiable instruments. Regulation 6 requires a security agreement to identify parties, secured obligation and collateral. Regulation 30 separately sets priority for qualifying holders of negotiable instruments; regulation 31 addresses assignees of account receivables; regulation 37 permits a secured creditor after default to collect/apply an account receivable, money or negotiable instrument taken as collateral. This framework reinforces distinctions among a security interest, receivable assignment and negotiable-instrument holding/transfer. Collateral possession/security is not automatically outright purchase.

**Category synthesis:** consumer personal loan packs reviewed (GTBank QuickCredit, Access Personal Loan/STPL, UBA Personal Loan) showed contractual loan/repayment structures; no separate note located in public packs. UBA/Stanbic overdraft material describes account facilities; no note located. Access/UBA/Union cash-/asset-backed material describes loans secured by lien, set-off or charge; no note located. SME/corporate material shows time loans, working capital, overdraft, asset finance, contract finance, invoice discounting and trade facilities; no public note specimen located in those product pages. Daylight MFB's undated blank form expressly contains a “PROMISORY NOTE” section, but current use, completion/delivery and legal qualification are unverified. Beloxxi is a separate corporate/export-finance court example. No reviewed evidence establishes purchase of a borrower's promissory note as the general mechanism for ordinary bank-loan origination.

**Interpretation:** loan agreement, repayment covenant, guarantee, debit mandate, lien, set-off, charge, assignment of facility rights, receivable sale, promissory note and endorsement/negotiation are different concepts. A contractual assignment clause is permission, not proof of an actual transfer or a sale for value. Invoice discounting requires operative purchase/assignment and recourse documents. Accounting entries alone do not prove legal sale.

**Evidence needed to establish a purchase/transfer:** executed loan/facility contract; original note and endorsements/delivery/custody; sale/purchase/discount/assignment agreement specifying asset and consideration; corporate approvals; security/charge and registry records; debtor notices/acknowledgements; evidence of payment/consideration and recourse/repurchase terms; for securitisation, pool schedule, SPV and servicing documents.

**Open Nigeria gaps:** authoritative current Bills of Exchange Act consolidation and amendment history; current Daylight MFB note specimen and its use/transfer; Access explanation/specimens for conversion to commercial papers; Sterling invoice-discounting operative agreement and recourse; complete current facility/security packs; another domestic corporate note case/document if possible. Bank non-responses do not stop independent research.

**Research conclusion:** the original video's broad claim that ordinary bank loans are generally purchases of borrower promissory notes is **not established by reviewed Nigerian evidence**. Specific financing transactions can include separate notes, and later assignment/subrogation/endorsement can occur. Do not claim universal absence or impossibility. No script, interviews or production. Next: close the highest-value Nigeria legal/document gaps, then begin UK comparison.


## 2026-12-28 — Episode 02 Nigeria research close-out: statutory and document recheck

A direct inspection of the National Assembly-hosted Official Gazette for the Nigeria Tax Act 2025 (Act No. 7 of 2025) corrected earlier inconsistent transcriptions. Final numbering: **s127 bill of exchange; s128 promissory note (Chapter Five tax purposes only); s136 loan capital; s137 instrument for issuing marketable securities; s138 appraisements**. The Act states commencement 1 January 2026. Section 136(2) defines loan capital and excludes overdrafts, loans not exceeding 12 months and specified on-lending loans. This is stamp-duty/tax classification, not a general negotiability test or proof of purchase. Official source: https://www.nass.gov.ng/documents/download/11249.

**Bills of Exchange Act:** PLAC's Cap B8 LFN 2004 compendium remains the available statutory starting text; source history says law as at 31 December 2002. It reproduces s85 requirements for an unconditional written promise, signature, sum certain, payee/order/bearer and demand or fixed/determinable future payment; s86 requires delivery; s90 maker's liability; s91 application of bill rules to notes. Targeted search did not locate a later amendment to the promissory-note provisions or a newer official consolidated text. This is not proof no later amendment exists. Record current-law status as not conclusively certified. CAMA 2020 s97's corporate instrument reference is not itself an amendment to the Bills of Exchange Act. Source: https://www.placng.org/lawsofnigeria/view2.php?sn=50.

**Daylight MFB:** its current website still lists micro/group/SME/asset-acquisition products, but the hosted loan request PDF is undated and search-indexed as an older document. It includes a separately headed “PROMISORY NOTE” section, blank principal-plus-interest sum, repayment timing referred to an offer letter, and one general signature block. It is an example of labelled note wording, not proof the current form is used or that a completed version satisfies s85 and is delivered. No evidence of endorsement, negotiation, discount, sale or assignment found. Sources: https://www.daylightmfb.com/ and https://www.daylightmfb.com/images/Loan_request_letter.pdf.

**Access Instant Business Loan:** October 2022 terms describe a 180-day time loan, account-inflow repayment, offer letter, board resolution for corporate borrower, guarantee, lien/set-off and debit mandate. Clause 12 allows the lender to convert the facility to “overdraft, advances, commercial papers and other money market instruments available to the Lender.” The clause is ambiguous and the terms do not explain whether this is a facility reclassification, funding instrument change or separate security issue. No borrower note/purchase is identified. The same terms state that signing the offer/loan agreement and drawing on the loan creates the repayment covenant; assignment permission is not proof of actual assignment. A separate FAQ describes digital requests and crediting the customer's Access account. Sources: https://www.accessbankplc.com/access/media/Media-PDF-Attachment/Instant-Business-Loan-T-C-Oct-2022.pdf and https://investorrelations.accessbankplc.com/AccessBankGroup/media/Documents/Instant-Business-Loan-FAQs.pdf.

**Invoice discounting:** Sterling's SME and corporate product pages describe a revolving line of credit/receivables finance with draws against invoices and repayment from invoice collections. Stanbic IBTC describes money advanced against invoices, proceeds domiciliation and personal guarantee support. These public descriptions support receivables-backed credit/advance structures but do not establish whether a particular product is a true sale, assignment by way of security, recourse loan or non-recourse purchase. Operative contracts and recourse provisions remain necessary. Sources: https://sterling.ng/sme/loan-products/ ; https://sterling.ng/corporate/loans/ ; https://www.stanbicibtcbank.com/nigeriabank/business/products-and-services/finance-your-business/business-loans/see-all-loans/invoice-discounting.

**Nigeria conclusion:** high-value public-source checks are complete enough to proceed to UK comparison, while preserving the statutory-currentness, Daylight use, Access conversion and invoice-discounting contract gaps. The broad claim that ordinary Nigerian bank loans are generally purchases of borrower promissory notes remains **not established by reviewed evidence**. No interviews, script or production.

**Next:** begin UK comparison using primary legislation, FCA materials and actual UK lender documentation, maintaining the same distinctions between loan agreement, promissory note, security, receivable assignment and purchase.


## 2026-12-28 — Episode 02 UK comparison, Part 1

Started UK comparison after recording the Nigeria research close-out. The UK Bills of Exchange Act 1882 ss83–84 defines a promissory note as an unconditional written, signed promise to pay a certain sum on demand or at a fixed/determinable future time to a specified person/order/bearer and requires delivery to the payee/bearer. Source: https://www.legislation.gov.uk/ukpga/Vict/45-46/61?view=plain.

The Consumer Credit Act 1974 Part V provides pre-contract disclosure, form/content and execution requirements for regulated consumer-credit agreements within scope: ss55, 55A, 55C, 60–63. FCA CONC 4.2.5 requires an adequate pre-contract explanation for regulated credit agreements; FCA consumer-credit guidance describes clear/non-misleading information, time for questions and affordability/creditworthiness assessment. Sources: https://www.legislation.gov.uk/ukpga/1974/39/part/V?view=plain ; https://handbook.fca.org.uk/handbook/conc4/conc4s2 ; https://www.fca.org.uk/firms/consumer-credit-sales-and-advice.

Reviewed public UK personal-loan specimens:
- MBNA/Lloyds February 2025 fixed-sum loan sample describes a CCA-regulated loan, amount/APR/repayments, bank payment into chosen UK bank account, principal-plus-interest repayment, direct debit and 14-day withdrawal. Text search did not find “promissory” or “assign”. Source: https://www.mbna.co.uk/assets/pdfs/loans/personal-loans-sample-agreement.pdf.
- Nationwide fixed-sum loan specimen describes amount/APR/repayments, payment into chosen account after processing signed electronic/paper agreement, interest on outstanding balance, and a clause allowing Nationwide to transfer agreement rights/duties to another party on 30 days' written notice. Text search did not find “promissory”. Source: https://www.nationwide.co.uk/-/assets/nationwidecouk/documents/loans/personal-loans-agreement-tcs.pdf.

These are specimens, not executed customer contracts or a representative sample. Nationwide's transfer clause is not proof of an actual assignment/sale or a promissory-note transaction.

Bank of England explains that commercial banks create deposits when they make loans, with constraints including capital, profitability, regulation and settlement. Sources: https://www.bankofengland.co.uk/explainers/how-is-money-created ; https://www.bankofengland.co.uk/quarterly-bulletin/2014/q1/money-creation-in-the-modern-economy.

**Preliminary finding:** the first UK public personal-loan specimens describe conventional fixed-sum loan agreements and payment to the borrower's account; no separate borrower promissory note was located in the reviewed specimen text. This does not establish universal absence or settle all loan products. No evidence in this pass establishes that ordinary UK personal bank loans are generally purchases of borrower promissory notes.

**Next:** examine UK mortgages, overdrafts/credit cards, assignment/receivables and securitisation, and court cases. Then prepare a Nigeria–UK comparison matrix. No interviews, script or production.


## 2026-12-28 — Episode 02 UK comparison, Part 2 documented

Created [Episode 02 UK Research Part 2](publishing/future-episodes/episode-02-uk-research-part-2.md), recording mortgage deeds/security, overdraft and credit-card agreements, legal/equitable assignment, loan-note assignment case examples, and securitisation of existing receivables. The analysis distinguishes loan origination, collateral security, later assignment/transfer and securitisation. Public evidence reviewed does not establish general purchase of borrower promissory notes at ordinary UK consumer-loan origination. Next: consolidate Nigeria/UK findings and test the video's use of “security”; no interviews, script or production.


## 2026-12-28 — Episode 02 conceptual analysis checkpoint

Created `publishing/future-episodes/episode-02-security-securities-accounting-analysis.md`. This records the distinction between negotiable instruments, contractual receivables, collateral, regulated securities and accounting financial assets; the Nigerian Investments and Securities Act 2025's treatment of corporate notes and specialised government-body promissory-note issuance; UK RAO article 77/FCA PERG; IFRS 9/IAS 32; and Bank of England's explanation of deposit creation through lending. Main conclusion: neither a loan asset nor a deposit credit nor a collateral charge proves that a borrower issued a negotiable note purchased by the bank. Next: resolve the remaining legal/documentary gaps and verify IFRS derecognition and UK note classification before scripting.


## 2026-12-28 — Episode 02 legal/documentary gap review checkpoint

Added `publishing/future-episodes/episode-02-legal-documentary-gap-review.md`. Key updates: PLAC's Bills of Exchange Act reproduction is based on the old LFN 2004 compilation and is not proof of complete current amendment status; Daylight's blank promissory-note form is old and cannot establish current use, s85 compliance or delivery; Access Instant Business Loan's commercial-paper conversion clause is unexplained; Access separately describes factoring as sale of receivables without recourse; Sterling publicly describes invoice discounting as a revolving credit line against receivables; UK RAO article 77 classification of a particular promissory note remains open; IFRS 9 derecognition requires transaction-specific analysis of rights/pass-through, risks/rewards, control and continuing involvement. Next: obtain operative documents and authoritative legal/accounting confirmation, then consolidate Nigeria–UK findings. No interviews, script or production.


## 2026-12-28 — Lifeconomist Episode 02: institutional outreach pause

For Episode 02, the user has decided **not to send any further emails or follow-up requests to banks/lenders while existing requests remain unanswered**. Access Bank and UBA requests remain pending; GTBank has responded consistently and its publicly available QuickCredit information has been reviewed. Do not send reminders or expand institutional outreach unless a recipient replies and a response is needed, or the user expressly changes this instruction.

Continue independent research using public primary sources, legislation, regulator materials, court decisions, published lender documents and accounting standards. Silence is not evidence that a document does not exist or is not used. Record unresolved requests as **Unknown / pending response**; distinguish “not found in public material reviewed” from “confirmed not used.”

Next: verify IFRS 9 derecognition and UK promissory-note regulatory classification, then consolidate the Nigeria–UK evidence matrix. No interviews, script or production at this stage.


## 2026-12-28 — Episode 02 accounting and UK perimeter verification

Episode 02 research checked IFRS 9 derecognition using the accessible AASB 9 Chapter 3 text (an IFRS-converged standard) and an IFRS Foundation post-implementation review paper. Initial recognition occurs when an entity becomes party to the contractual provisions; derecognition requires expiry of cash-flow rights or a qualifying transfer. A transfer may involve rights to cash flows or a qualifying pass-through, followed by risks/rewards and, where necessary, control analysis. Retained servicing can coexist with derecognition; retained risks or continuing involvement can prevent full derecognition. Sources: https://standards.aasb.gov.au/node/3986 ; https://www.ifrs.org/content/dam/ifrs/meetings/2022/september/iasb/ap3-other-matters-raised-in-pir-feedback.pdf. This is not yet confirmation of Nigerian adoption or any bank-specific accounting policy.

UK RAO 2001 Article 77 and FCA PERG 2.6.11 were checked. Article 77(1) covers specified private-debt instruments, including “any other instrument creating or acknowledging indebtedness”; Article 77(2)(b) expressly excludes cheques and other bills of exchange but does not expressly name promissory notes. FCA guidance describes Article 77 as the private-debt specified-investment category. Since a promissory note is distinct from a bill of exchange, the bill exclusion alone does not settle the treatment of all promissory notes. Equally, the catch-all does not establish that every note is a regulated debenture. Instrument-specific legal analysis remains necessary; specified-investment status does not prove a purchase or a regulated activity. Sources: https://www.legislation.gov.uk/uksi/2001/544/article/77/2025-12-10 ; https://handbook.fca.org.uk/handbook/perg2/perg2s6.

Next: consolidate the Nigeria–UK evidence matrix, with confidence labels, source limitations and unknowns. Institutional outreach remains paused pending existing replies. No interviews, script or production.


## 2026-12-28 — Episode 02 counterargument and evidence stress-test

The strongest counterexample to a blanket “banks never buy promissory notes” statement is Nigeria's corporate commercial-paper market. CBN's 18 November 2009 BA/CP Guidelines define CP as an issuer's promise to pay, require a Commercial Paper Note in the documentation pack, permit banks to invest, and distinguish own-funds investment (treated as a loan) from guarantees (contingent liabilities). FMDQ's January 2020 FAQ describes CP as corporate-issued promissory-note money-market paper that eligible investors can buy and trade. Sources: https://www.cbn.gov.ng/OUT/2009/PUBLICATIONS/BSD/GUIDELINE%20ON%20BA%20CP%20%2016.11.2009.PDF ; https://fmdqgroup.com/exchange/wp-content/uploads/2022/02/Commercial-Papers-FAQs-Jan-2020.pdf.

This is a real case where a bank may purchase/invest in a promissory-note instrument, but it is a distinct corporate money-market issuance, not evidence that ordinary retail borrowers issue notes which their originating bank purchases. Bankers' acceptances are a separate trade-finance instrument: a bill drawn on and accepted by a bank. CBN's 2008 Expanded Discount Window lists promissory notes as eligible collateral/instruments for bank liquidity operations, not as proof of retail-note purchases. Sources: https://www.cbn.gov.ng/OUT/CIRCULARS/BOD/2008/CIRCULAR%20AND%20GUIDELINES%20ON%20THE%20EXPANDED%20DISCOUNT%20WINDOW.PDF.

A CBN-hosted September 2019 BA/CP guidelines PDF is visibly marked DRAFT and is not treated as final operative regulation without confirmation: https://www.cbn.gov.ng/Out/2019/BSD/GUIDELINES%20ON%20ISSUANCE%20AND%20TREATMENT%20OF%20BAs%20and%20CPs_September%202019.pdf.

*Beloxxi & Company Ltd v South Trust Bank* [2014] NGCA 27 is a genuine specialised Nigerian corporate export-finance loan documented with a promissory note, guarantee, and later subrogation/assignment after the guarantor paid the lender. It shows that some loans include notes and rights may later transfer; it does not prove general retail loan origination by note purchase. A UK Financial Ombudsman decision also distinguishes a self-issued promise to pay from legal tender when a consumer attempted to tender a note against an existing loan. Sources: https://sheriahub.com/cases/ng/caselaw/beloxxi-company-limited-anor-v-south-trust-bank-ors-l-894-of-2012-2014-ngca-27-27-february-2014 ; https://www.financial-ombudsman.org.uk/decision/DRN-3152899.pdf.

Updated conclusion: banks can invest in corporate CP/promissory-note instruments; particular lending transactions can include borrower notes; instruments may be endorsed, discounted, assigned or used as collateral. Those special cases do not establish that ordinary Nigerian or UK retail bank loans are generally purchases of borrower promissory notes at origination. Keep the finding qualified: **not established by reviewed evidence**, not “never happens.” Next: integrate this stress-test into the Nigeria–UK matrix and audit each proposition in the supplied video. No further institutional outreach while requests remain pending; no interviews, script or production.



## 2026-12-28 — Episode 02 continues without external-video link

The user confirmed the supplied YouTube link was the completed Lifeconomist Episode 01, not the external source video behind the promissory-note argument. The user has elected to continue Episode 02 research without the external video. The exact-source audit is waived as a dependency; continue a proposition-level audit using only claims already recorded in the research brief. Do not present paraphrases as exact quotations or attribute timestamps, examples or citations to the missing video.

Legal verification checkpoint: PLAC's accessible LFN 2004 Bills of Exchange Act text contains s.85's promissory-note test and s.86's delivery requirement. PLAC's FAQ says the LFN 2004 compilation reflects laws as at 31 December 2002 and has not been comprehensively updated; a 1964 No.20 amendment is visible. No definitive official consolidated current text or complete amendment history has yet been found. Accordingly, describe ss.85–86 as the text in the LFN 2004 source, disclose the consolidation limitation, and do not claim the Act is unchanged or that no later amendments exist. Sources: https://lawsofnigeria.placng.org/view2.php?sn=50 ; https://lawsofnigeria.placng.org/faq.php ; https://archive.gazettes.africa/archive/ng/1964/ng-government-gazette-supplement-dated-1964-06-17-no-53-part-a.pdf.

Keep Nigeria Tax Act 2025 ss.128–129 purpose-limited to Chapter Five; they are not the general negotiability test under the Bills of Exchange Act. Source: https://www.nrs.gov.ng/uploads/NIGERIA_TAX_ACT_2025_ef6bb812a5.pdf.

Next: check current status of CBN 2009 BA/CP guideline; complete IFRS 9 primary-source analysis; compare public Nigerian retail-loan documents; consolidate evidence matrix and readiness gate. No additional bank outreach while Access/UBA requests are pending; no interviews, script or production.

## 2026-12-28 — Episode 02: current CP framework and IFRS 9 distinctions

New primary-source check: CBN's 2022/2023 Monetary, Credit, Foreign Trade and Exchange Guidelines, section 3.3.7, says banks shall continue complying with the CBN BA/CP Guidelines dated 11 September 2019. This means the 2009 guideline is historical, not the best current reference. The CBN-hosted 2019 PDF found in research is visibly marked DRAFT, creating a source-status conflict; a secondary legal database reproduces a full 2019 text but is only a reading aid pending an authenticated final CBN copy. The CBN's 2016 circular requires CPs dealt in by banks to be registered on authorised securities exchanges. SEC's 23 December 2024 New Rules on Issuance of Commercial Papers and 25 June 2025 circular require prior SEC review/approval for new CP issues from 1 July 2025. These sources confirm CP as a formal capital-market product; they do not transform ordinary consumer loans into CP issues. Sources: https://www.cbn.gov.ng/Out/2022/MPD/Credit%20Guidelines%202022%20-2023%2020.05.2022.pdf ; https://www.cbn.gov.ng/Out/2019/BSD/GUIDELINES%20ON%20ISSUANCE%20AND%20TREATMENT%20OF%20BAs%20and%20CPs_September%202019.pdf ; https://app.gavelonai.com/law/cbn/guidelines-on-the-issuance-and-treatment-of-bankers-acceptances-and-commercial-papers-bsd-dir-gen-lab-12-044 ; https://www.cbn.gov.ng/out/2016/bsd/mandatory%20registration%20and%20listing%20of%20commercial%20papers.pdf ; https://sec.gov.ng/documents/1322/Executed-Rules-Dec-2024.pdf ; https://sec.gov.ng/for-investors/keep-track-of-circulars/circular-on-review-and-processing-of-applications-for-commercial-papers/.

IFRS 9 primary-source check: IFRS Foundation says recognition occurs when the entity becomes party to the contractual provisions; classification depends on business model and contractual cash-flow characteristics. Derecognition requires expiry of cash-flow rights or a qualifying transfer under the standard's risk/reward/control tests. HMRC's CFM21900 summary (updated 27 August 2026) is explanatory UK tax guidance, not Nigerian law. Accounting recognition/derecognition does not by itself prove a negotiable note, legal assignment, or a purchase at loan origination. Sources: https://www.ifrs.org/issued-standards/list-of-standards/ifrs-9-financial-instruments/ ; https://www.gov.uk/hmrc-internal-manuals/corporate-finance-manual/cfm21900 ; https://www.ifrs.org/news-and-events/updates/ifric/2021/ifric-update-september-2021/.

Next: finish the retail-loan document comparison and consolidate the final Nigeria–UK evidence matrix and readiness gate. No outreach while Access/UBA requests remain pending; no interviews, script or production.

## 2026-12-28 — Access Bank response: redirected to Partnerships

Access Bank responded positively to the Lifeconomist research enquiry, thanking the user for the educational research project and acknowledging the subject as the legal/contractual structure of its Personal Loan products. The bank did not process or reject the substance of the request through the channel originally used. It instructed the user to forward a formal request to **partnerships@accessbankplc.com** for review by the appropriate team.

**Status:** Access Bank outreach is no longer simply unanswered. It is **awaiting formal referral to the designated Partnerships channel**. This is a specific invitation from the bank, so forwarding the same narrowly scoped request is consistent with the existing rule not to send unsolicited repeated follow-ups. Do not broaden the request, contact additional teams, or send reminders. The request remains for current, blank, officially releasable standard Personal Loan documentation: Key Facts Statement/pre-contract disclosure; offer letter and acceptance; full loan agreement/facility terms and incorporated schedules; applicable lien, set-off, security or guarantee documents; whether a separate promissory note/bill/negotiable instrument is used and, if so, a blank specimen; effective dates/version and how acceptance is recorded. Ask the bank to identify which documents are unavailable for external release if it cannot provide the full pack.

**Next action:** forward the original request, unchanged in substance, to partnerships@accessbankplc.com. Record the date sent and any acknowledgement/reply. No further follow-up unless Partnerships responds or the user explicitly changes the outreach instruction. UBA remains pending; no further UBA follow-up.


## 2026-12-29 — Episode 02 waiting-period work completed

Created [Nigerian Retail-Loan Document Comparison](publishing/future-episodes/episode-02-nigerian-retail-loan-document-comparison.md), consolidating the already-reviewed public documents for GTBank QuickCredit, Access Bank STPL/Payday/standard Personal Loan, UBA Personal Loan, Daylight MFB and Sterling invoice discounting. The comparison distinguishes product descriptions, applications, KFS, offer/acceptance, facility agreements, security/set-off, assignment and negotiable promissory notes, and labels gaps rather than treating public absence as proof of non-existence.

Access Bank has redirected the request to Partnerships; the formal referral has been sent and is pending. UBA remains pending. No further outreach was made. Next: source verification and research-readiness review, then decide whether the evidence supports a carefully qualified script. No interviews, script or production yet.


## 2026-12-29 — Episode 02 Nigeria legal-source verification

Created [Episode 02 Nigeria Legal-Source Verification](publishing/future-episodes/episode-02-nigeria-legal-source-verification.md). Key verified points: accessible Bills of Exchange Act LFN 2004 ss.85–86 distinguish a negotiable promissory note from a generic repayment covenant and require delivery, but PLAC warns the compilation reflects law as at 31 December 2002 and is not a current consolidated text. Current complete amendment history remains unresolved.

**Statutory correction:** the National Assembly-hosted Nigeria Tax Act 2025 copy gives s.127 (bill of exchange) and s.128 (promissory note for Chapter Five tax purposes). Earlier s.129 references are superseded. The NRS-hosted PDF located in research shows shifted numbering; this discrepancy is recorded and the National Assembly-hosted copy is used for the current checkpoint.

**CP framework:** a non-watermarked CBN-hosted copy of the 11 September 2019 BA/CP Guidelines was located, and CBN 2022/23 Guidelines s.3.3.7 refers banks to that framework. A duplicate CBN PDF is marked DRAFT; no signed issuance record found. **Consumer protection:** CBN's 27 November 2025 circular refers to the 2019 Consumer Protection Regulations as existing requirements. **Accounting:** IFRS Foundation Nigeria profile and CBN sources confirm IFRS application to banks, making IFRS 9 relevant; accounting recognition/derecognition does not establish note purchase or negotiability.

Next: correct older superseded statutory references in canonical files, integrate this checkpoint into the evidence matrix, and complete evidence-readiness assessment. No further outreach while Access/UBA requests remain pending; no interviews, script or production.


## 2026-12-29 — Episode 02: legal-source status refinement

The 17 June 1964 Federal Government Gazette containing the Bills of Exchange Act 1964 was located. Its subject is banker payment of unendorsed cheques/prescribed instruments and protection of collecting bankers, not a demonstrated rewrite of the core promissory-note definition. Section 5 makes commencement dependent on a ministerial order; the relevant order and complete current amendment history have not yet been located. Details and source links are in [Episode 02 Nigeria Legal-Source Verification](publishing/future-episodes/episode-02-nigeria-legal-source-verification.md#8-supplementary-source-status-verification--2026-12-29).

A clean, non-watermarked CBN-hosted copy of the 11 September 2019 BA/CP Guidelines was inspected. It invokes CBN Act s.33(1)(b), defines CP as an unconditional promise, requires a Commercial Paper Note, and describes a bank's own-funds CP investment as an on-balance-sheet loan. CBN's 2022/23 Guidelines s.3.3.7 directs banks to continue complying with the 2019 framework. This verifies official recognition for the 2022/23 policy period, but not necessarily unchanged status through 2026. Another CBN-hosted duplicate is visibly marked DRAFT; preserve the source-provenance note.

The two source questions no longer block the conceptual analysis but remain bounded limitations. Next workstream: accounting mechanics. No new bank outreach, interviews, script or production.


## 2026-12-29 — Episode 02 Workstream B: accounting mechanics

Created [Episode 02 Accounting Mechanics: Bank Loans and Deposits](publishing/future-episodes/episode-02-accounting-mechanics-bank-loans-and-deposits.md). The note records the conceptual double-entry model for bank loan origination and principal repayment; distinguishes loan assets, deposit liabilities, interest, impairment, same-bank payments, interbank settlement, non-bank lending and later assignment/securitisation; and explains why IFRS recognition does not prove a separate negotiable promissory note was issued or purchased.

Next: cross-check the accounting explanation and build the four-transaction comparison (ordinary personal loan; collateralised loan; purchase/investment in CP or a note; later assignment/securitisation). No script, interviews or production yet.


## 2026-12-29 — Episode 02 four-transaction comparison

Created [Episode 02 Four-Transaction Comparison](publishing/future-episodes/episode-02-four-transaction-comparison.md). The document distinguishes ordinary personal loans, collateralised loans, purchase/investment in separately issued CP/promissory-note instruments, and later assignment/securitisation of existing receivables. It covers who owes whom, which rights are acquired, document roles, deposit/payment mechanics, accounting recognition, collateral enforcement, CP issuance/investment, SPV/ABS structures and IFRS 9 derecognition.

**Working conclusion:** public evidence reviewed does not establish that ordinary Nigerian retail personal loans are generally originated by the bank purchasing a separate borrower promissory note. CP purchases and later receivables transfers are real but distinct structures. Avoid saying a separate note is never used. Next: evidence-readiness review and verification of current SEC securitisation-rule status/transaction-specific public evidence. Access Bank and UBA requests remain pending; no further outreach, interviews, script or production.


## 2026-12-29 — Episode 02 four-transaction comparison and source update

Created [Episode 02 Four-Transaction Comparison](publishing/future-episodes/episode-02-four-transaction-comparison.md). It compares ordinary personal loans, collateralised loans, CP/note investment and later assignment/securitisation of existing receivables. It separates the loan repayment claim, collateral rights, separately issued CP Notes and SPV-issued ABS notes.

Source refinement: the CBN National Collateral Registry identifies the Secured Transactions in Movable Assets Act 2017 as the Registry's statutory basis. A 2026 specialist Nigerian securitisation guide identifies consumer-contract receivables, including personal loans, as securitisation asset classes. This supports the conceptual model but does not prove a named bank's completed transaction. Current SEC rule status and a transaction-specific Nigerian example remain open.

Working conclusion: reviewed public evidence does not establish that ordinary Nigerian retail personal loans are generally originated by purchase of a separate borrower promissory note. Avoid universal claims. Access Bank Partnerships and UBA requests remain pending; no additional outreach, interviews, script or production.


## 2026-12-29 — Episode 02 evidence-readiness review

Created [Episode 02 Evidence-Readiness Review](publishing/future-episodes/episode-02-evidence-readiness-review.md). Verdict: **YELLOW — strong research foundation, not cleared for final script**. The review checks the central claims, Nigeria bank-document evidence, legal and accounting sources, counterarguments, securitisation examples, SEC Rules status under ISA 2025 and remaining blockers.

New transaction examples: SEC-filed CERPAC Receivables Funding SPV Plc Series 3 Pricing Supplement (2021), showing SPV bonds backed by assigned CERPAC receivables (not bank personal loans); and a legal-adviser announcement of a completed US$60m Nigerian fintech car-loan receivables securitisation (2024), without underlying transaction documents in the announcement. These establish relevant Nigerian securitisation examples but not bank purchase of borrower notes at ordinary loan origination.

Next: inspect the full CERPAC shelf prospectus and seek publicly available underlying documents for the 2024 car-loan securitisation. Continue waiting for Access Bank Partnerships and UBA without follow-up. No interviews or production.
