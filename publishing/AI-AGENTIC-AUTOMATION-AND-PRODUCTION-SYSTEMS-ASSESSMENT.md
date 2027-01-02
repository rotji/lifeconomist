# Lifeconomist AI, Agentic Automation and Production Systems Assessment

**Status:** Ongoing research discovery — exploratory direction agreed; capabilities, feasibility, architecture and tool choices are not yet established.  
**Initiated:** 2027-01-02  
**Scope:** Project-wide; applies to Lifeconomist research, explanation, documentary production, publishing and learning workflows, not only Episode 02.  
**Canonical location:** This document records the investigation, its evolving findings, decisions, experiments and unresolved questions. It is not a final system design or an approval to install, purchase, build or automate anything.

## 1. Why this investigation exists

During work on Episode 02, the user identified that producing a deeply researched documentary is consuming substantial time, even before editing begins. The user wants to preserve the depth, accuracy and explanatory quality of the research while making the entire production operation faster and more sustainable across many future videos.

The user proposed examining the opportunities created by AI agents, agentic AI, orchestration, automation, GitHub Copilot app and other technologies or concepts that may not yet be known to the project.

On 2 January 2027, the user agreed with the direction of developing Lifeconomist into a **human-directed, AI-agent-orchestrated research and documentary production operation**. This is an agreed direction for investigation, not a conclusion that any particular technology is suitable or that the proposed operating model has already been proven.

The goal is to delegate and automate suitable research-support, document-processing, coordination, administrative and repetitive production tasks while retaining human responsibility for important decisions, verification, interpretation, editorial judgement and approvals.

## 2. Governing objective

> Preserve the depth of research and the quality of explanation while reducing avoidable labour, repeated work, coordination overhead and production friction through carefully evaluated agents, automation, orchestration and existing tools.

The investigation must not pursue speed by:
- reducing the depth needed to understand a subject;
- skipping primary-source inspection where it is required;
- treating AI-generated summaries as authoritative evidence;
- weakening claim verification or concealing uncertainty;
- rushing the teaching and comprehension process;
- removing user approval gates;
- producing content merely to meet a schedule; or
- introducing technology whose complexity and cost exceed its demonstrated benefit.

**Working distinction:** Automate labour around research where reliable; do not automate away the intellectual discipline that makes the research valuable.

## 3. Areas to investigate

The following are investigation categories, not confirmed requirements or selected solutions.

1. **Research agents:** discovery of primary and secondary sources, structured retrieval, comparison, synthesis and research task execution.
2. **Independent verification and challenge:** agents that test claims, locate contradictions, identify missing context, check source-to-claim fit and flag uncertainty.
3. **Document intelligence:** PDF and web-document ingestion, OCR, extraction, page and passage identification, indexing, comparison, metadata capture and draft evidence registers.
4. **Agent skills and reusable instructions:** specialist task instructions aligned with Lifeconomist's research, legal-source, financial-mechanism, teaching, script and production standards.
5. **Agent orchestration:** delegation, parallel workstreams, task dependencies, result collection, retries, review gates, status tracking and escalation.
6. **Workflow automation:** repeatable event-driven or scheduled tasks, repository administration, evidence logging, production checklists and hand-offs.
7. **MCP and integrations:** safe access to GitHub, research sources, document tools, Descript, Canva, ChatCut and other relevant services where supported.
8. **Knowledge and research reuse:** a durable, searchable source and findings library that reduces repeated investigation while preserving provenance, date, jurisdiction, limitations and revalidation requirements.
9. **Script and teaching support:** assistance with explanation design, examples, comprehension review, narration drafts and continuity checks without replacing editorial judgement.
10. **Visual and production preparation:** source-linked visual research, scene plans, graphics briefs, asset registers, captions, source overlays and editing instructions.
11. **Audio and video production:** existing and potential tools for narration, transcription, audio cleanup, assembly, editing, captioning, repurposing and export.
12. **Publishing and learning:** metadata preparation, selective adaptation, distribution workflows, audience feedback capture and post-publication learning.
13. **Measurement and observability:** record time spent, failure rates, rework, cost, evidence quality, review effort and actual time saved.
14. **Security, governance and resilience:** permissions, human approvals, secrets handling, source integrity, audit trails, vendor dependence, fallback procedures and data handling.

## 4. Initial workflow hypothesis

The following is a working model to test and revise, not an approved final architecture:

1. Topic intelligence and question selection.
2. Research planning and scope definition.
3. Deep subject research and source discovery.
4. Document capture, extraction and evidence organisation.
5. Claim verification, contradiction checks and uncertainty classification.
6. Knowledge-library reuse and freshness checks.
7. Teaching architecture, examples and comprehension design.
8. Narration and editorial review.
9. Visual research and production blueprint.
10. Narration recording, editing and video assembly.
11. Quality assurance, publication and selective adaptation.
12. Audience feedback, correction and learning.

An orchestration layer may coordinate agents and workflows across stages. Human approval gates remain in place at consequential transitions. The investigation must determine which stages should be automated, agent-assisted, manually performed or omitted for a particular episode.

## 5. Candidate tools and environments — not yet selected

Existing and possible tools to evaluate include:

- **GitHub and the Lifeconomist repository:** existing canonical project record for approved decisions, standards, research records and durable production documentation.
- **GitHub Copilot app:** candidate environment for agent sessions, parallel work, projects, skills, integrations and automations. Current capabilities, plan access, preview status, operating requirements and practical fit must be checked.
- **ChatGPT and available connected tools:** existing research, reasoning, file and connector capabilities. Determine what can already be done before adding another service.
- **Descript:** existing connected production tool; investigate transcription, narration workflows, editing capabilities, MCP integration and usage limits.
- **ChatCut:** existing video assembly/editing tool; verify its current capabilities and integration options before assuming which operations remain manual.
- **Canva:** existing connected design environment for visual assets and reusable design work.
- **n8n:** candidate workflow automation and integration platform; evaluate against simpler built-in alternatives.
- **Other agent frameworks, orchestration systems, document/OCR tools, research tools, reference managers and production services:** discover and compare where a real task justifies investigation.

This list is a discovery starting point. It is not a commitment to use every tool. Product capabilities, prices, licensing, plan limits and integrations change and must be verified from current authoritative documentation before decisions.

## 6. Evaluation criteria

Assess each candidate or capability against the task it is intended to improve:

- demonstrated Lifeconomist use case and expected benefit;
- actual capability, limitations and reliability;
- quality and traceability of source retrieval;
- ability to preserve source URLs, document identity, exact passages, page references, dates and jurisdiction;
- handling of conflicting sources, uncertainty and failed tasks;
- human review, permission boundaries and approval controls;
- integration with existing tools and formats;
- Windows compatibility and hardware requirements;
- initial setup, learning and maintenance burden;
- free-tier availability, subscription costs, usage credits and operating costs;
- data privacy, retention, security and terms;
- exportability, portability, open standards and vendor dependence;
- manual or alternative-provider fallback;
- measurable time saved after review and rework are included.

Do not rank tools by marketing claims or autonomy labels. Test whether the complete workflow is better, not merely whether one task can be demonstrated.

## 7. Human responsibility and automation boundaries

The following is an initial allocation hypothesis to validate:

**Potentially suitable for agents and automation**
- broad source discovery and retrieval;
- document classification, OCR and text extraction;
- candidate passage and page identification;
- draft metadata and evidence-register creation;
- parallel research on clearly separated questions;
- comparison tables and discrepancy flags;
- routine repository and checklist administration;
- scene-list and graphics-brief preparation;
- transcription, draft captions and repetitive editing assistance;
- status reporting and hand-off coordination.

**Requires human-led review or approval**
- authenticity and legal status of consequential sources;
- currentness and legal interpretation;
- whether a source actually supports a claim;
- resolution of material contradictions;
- financial reasoning and interpretation of mechanisms;
- deciding what the audience needs to understand;
- selecting claims, scope and editorial angle;
- final narration and visual meaning;
- rights, privacy and publication decisions;
- final factual, editorial and publication approval.

An agent may assist with these high-judgement tasks by preparing evidence and identifying issues, but its output is not itself approval.

## 7A. Workflow inventory — first draft

The initial workflow map has been created in [Lifeconomist Workflow Inventory — Discovery Draft v0.1](WORKFLOW-INVENTORY-DISCOVERY-v0.1.md). It reconstructs the end-to-end process from the documented Episode 01 production record and Episode 02 research/evidence and narration records. It separates documented friction from hypotheses and unknown time costs.

The inventory is not yet a measured time-and-motion study. Existing records do not reliably capture active hours, waiting time, repeated work or rework by stage. It therefore contains no invented time estimates or claimed savings.

The first candidate areas for closer investigation are repository continuity and research reuse, PDF/document intelligence, claim-to-source mapping, independent source challenge, and asset/production hand-offs. These remain hypotheses until the user validates the actual bottlenecks and bounded pilots test them.

## 7B. Governing three-layer efficiency method and agentic execution

The agentic-systems investigation must operate within the established Lifeconomist three-layer efficiency method:

1. **Layer 1 — Deep subject research:** understand the subject as a whole, including institutions, mechanisms, legal framework, history, relationships, risks and exceptions.
2. **Layer 2 — Episode-specific evidence:** select and verify the findings and source passages that support the claims in a particular episode.
3. **Layer 3 — Production evidence:** capture only the exact source pages, extracts, images, charts or other evidence needed for viewer understanding or claim substantiation.

The governing principle is: **research deeply once; preserve and organise the understanding; select and verify evidence for each episode; capture only what production needs.** Reuse always requires relevance and freshness checks. It must not weaken research depth or source verification.

These are research/evidence organisation layers, not agent layers. The end-to-end workflow describes what work happens and in what sequence; the three-layer method describes how knowledge and evidence are organised and reused; agents, automation and orchestration describe how suitable tasks may be executed and coordinated across that workflow. Orchestration is not a fourth layer.

The detailed mapping of all 19 workflow stages, agent assistance hypotheses, automation opportunities, human gates, hand-offs and provenance requirements is recorded in [Section 9 of the Workflow Inventory — Three-layer efficiency and agent-orchestration crosswalk](WORKFLOW-INVENTORY-DISCOVERY-v0.1.md#9-three-layer-efficiency-and-agent-orchestration-crosswalk).

**Non-negotiable control:** an agent output is a candidate until it passes the review required at its layer. Layer 1 findings feed Layer 2 through stable source/finding references; Layer 2 approved claims feed Layer 3 through exact source/page references; Layer 3 assets retain links to their claims and source versions. GitHub remains the canonical record. Do not duplicate whole research archives or allow unverified summaries to flow directly into production.

This crosswalk is an operating hypothesis to test, not a final architecture or approval to install, purchase or automate a workflow. Tool selection and pilots remain subject to the assessment stages and quality/time measurements above.

## 7C. Existing tool capability discovery — first baseline

The initial capability discovery has been documented in [Lifeconomist Capability Discovery — Existing Tools Baseline v0.1](CAPABILITY-DISCOVERY-BASELINE-v0.1.md). It inventories what is available in the current ChatGPT session, what the connected GitHub, Descript and Canva tools can already do, what is documented for GitHub Copilot app, and what remains manual or unproven.

**Initial finding:** Lifeconomist already has useful capabilities across research, repository continuity, document/file handling, design and video editing. The immediate priority is not to acquire a new platform. It is to test whether the current stack can close the most important gaps before introducing another orchestrator or custom system.

The first candidate gaps are:
- repeatable page-level document intelligence with accurate physical/printed page mapping and OCR uncertainty checks;
- provenance-preserving retrieval and reuse of Layer 1 research;
- traceability from claim to source passage, narration and production asset;
- persistent cross-tool orchestration with approval gates;
- fit between the existing ChatCut workflow and Descript's connected AI editing capabilities.

The baseline recommends a bounded document-intelligence test on one representative Episode 02 PDF, followed by Layer 1-to-Layer 2 retrieval and claim-to-production mapping tests. These are proposed experiments, not approved changes to the production system. No new platform, subscription, integration or autonomous permission has been selected.

## 8. Proposed investigation stages

1. **Workflow inventory:** map the real Lifeconomist workflow, using Episode 01 and Episode 02 as evidence. Identify tasks, hand-offs, waiting time, repetition, rework, bottlenecks and time consumed.
2. **Capability discovery:** research relevant current technologies and existing tool capabilities, including agentic AI, orchestration, MCP, automation, document intelligence, knowledge systems and production integrations.
3. **Task-to-capability mapping:** match each demonstrated bottleneck to the simplest credible solution, including doing nothing or improving the existing process.
4. **Tool and architecture evaluation:** compare candidates, costs, limitations, permissions, interoperability, security and fallback; design a provisional architecture only when evidence supports it.
5. **Small pilots:** test selected high-value workflows on bounded tasks. Keep a manual baseline and inspect outputs.
6. **Independent quality and time assessment:** measure total elapsed and active time, review/rework burden, cost, source traceability, error rates and research/teaching quality.
7. **Adoption decision:** adopt only proven capabilities; document rejected options and reasons; update project standards only after the operating approach is sufficiently tested.

No installation, purchase, custom software build, new subscription or permanent standard change is authorised merely by this discovery. Each requires a demonstrated need and an explicit decision.

## 9. Pilot success measures

Do not set an arbitrary production deadline before measuring the work. Establish a baseline from actual episode tasks, then compare pilots against it.

Measure at least:
- active human hours and elapsed calendar time per workflow stage;
- number of manual hand-offs and repeated operations;
- time spent locating, extracting and registering evidence;
- proportion of outputs accepted without correction, and the nature of corrections;
- source traceability and correct page/passage identification;
- unsupported claims, missed contradictions and false positives found during review;
- time required for human verification and rework;
- direct tool and infrastructure costs;
- whether explanation quality and user comprehension standards are preserved.

A workflow is not a success if it saves initial labour but creates more verification, correction or maintenance work later.

## 10. Relationship to existing Lifeconomist standards and records

This assessment supplements, and must not weaken:
- [Publishing and Production Capability](README.md);
- [Video Storytelling and Explanation Standard](VIDEO-STORYTELLING-AND-EXPLANATION-STANDARD.md);
- the project research methodology and source-verification standards;
- episode-specific architectures, evidence logs, claim-to-source matrices and production records.

GitHub remains the canonical record for approved project decisions, methodology, research state and durable findings. Other tools may provide working environments or indexes, but important conclusions, decisions, provenance and lessons must return to the repository.

Reuse verified research where appropriate, but recheck time-sensitive claims, legal status, source versions, jurisdiction and context for each new use. Reuse must not turn an old finding into an assumed current fact.

## 11. Initial checkpoint — 2 January 2027

**Agreed direction:** Investigate development of a human-directed, AI-agent-orchestrated Lifeconomist research and documentary production operation.

**Reason:** The current deep-research production process is too labour-intensive to scale sustainably across the planned body of videos. The user explicitly wants to preserve in-depth research and explanation quality and does not want shortcuts.

**Not yet established:**
- which tasks can be reliably delegated or automated;
- which agents, orchestration platforms or automation tools are best suited;
- whether GitHub Copilot app should become a central operating environment;
- whether n8n or another workflow platform is necessary;
- the final architecture, integrations, permissions or hosting model;
- the actual cost, time savings or quality impact;
- whether any new tool should be installed, purchased or built.

**Next action:** Complete the workflow inventory before selecting technologies. Identify the highest-cost tasks from the completed first documentary and the ongoing Episode 02 research, then assess capabilities against those specific bottlenecks.

**Status discipline:** Update this document incrementally as discoveries are verified. Label each item as a hypothesis, candidate, tested capability, verified finding, decision, rejected option or unresolved question. Record source links and dates for changing product claims. Do not present exploratory suggestions as established discoveries or an approved production system.
