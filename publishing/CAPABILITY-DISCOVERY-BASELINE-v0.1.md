# Lifeconomist Capability Discovery — Existing Tools Baseline v0.1

**Status:** Initial capability inventory; based on tools exposed in the current ChatGPT session and current official product documentation inspected on 2 January 2027. Not a final tool selection, integration design or pilot approval.  
**Date:** 2027-01-02  
**Parent:** [AI, Agentic Automation and Production Systems Assessment](AI-AGENTIC-AUTOMATION-AND-PRODUCTION-SYSTEMS-ASSESSMENT.md)  
**Workflow reference:** [Workflow Inventory — Discovery Draft](WORKFLOW-INVENTORY-DISCOVERY-v0.1.md)

## 1. Purpose and evidence boundary

Before adding software, determine what the current environment can already do, what requires manual work, and what is genuinely missing.

This baseline distinguishes:

- **Available in this ChatGPT session:** a connector or capability is exposed to the assistant here and can be invoked when the task and user permission allow.
- **Existing project tool, not connected here:** the user has previously used or identified it, but no callable connector is exposed in this session.
- **Documented product capability:** the vendor currently documents the feature, but its availability in the user's account, plan, local installation or workflow has not been verified.
- **Unverified gap:** a task cannot currently be completed end-to-end using the observed tools, or the required reliability has not been demonstrated.

The inventory records capability, not assumed quality. A tool being callable does not prove it is suitable for Lifeconomist's source standards, low-cost constraints or production style. Actual pilots must measure outputs, review effort, errors and time.

## 2. Existing capability inventory

### 2.1 ChatGPT and the current connected environment

Available in this session:

- Web search and page retrieval for public-source discovery and current product documentation.
- Project/conversation file search and reading for uploaded and project knowledge.
- Python and container-backed processing for inspecting, transforming and analysing files where their formats and libraries are supported.
- GitHub connector for repository search and file retrieval/creation/update; issues and pull requests; branches, commits, review information and selected Actions/CI inspection.
- Descript connector for project/media search, project inspection, transcription, transcript/timeline export, AI editing through Underlord, clip creation and project publishing.
- Canva connector for design discovery, reading, creation, editing, brand/template access, assets, resizing, image operations and selected video-generation workflows.
- Automation tools for creating and managing scheduled task automations. Event-trigger options and their connected sources still need separate discovery.
- Skills/instructions library, including Descript workflows, which can standardise repeatable tasks.

**Important limitation:** Tool access in this assistant session is not the same as a persistent autonomous production system. Calls can be coordinated in a conversation, but that alone does not establish durable background agents, independent multi-agent execution, robust retries, event-driven orchestration, long-running state management or safe end-to-end approvals. Those capabilities must be tested in the actual environment proposed for use.

### 2.2 GitHub and the Lifeconomist repository

**Observed capability in this session:** repository search; read files; create/update files; work with issues and pull requests; inspect branches, commits, reviews and selected Actions/CI information.

**Potential Lifeconomist use:**
- canonical research, evidence, decision and production records;
- stable links between subject findings, episode claims, scripts and production assets;
- reusable instructions and workflow documentation;
- issue/PR-based review for structured changes where useful;
- repository history for auditability and recovery.

**Not established by this connector inventory:** a full agent runtime for research, OCR, video editing or autonomous workflow dispatch. The connector exposes useful GitHub operations, but it does not itself turn the repository into a production orchestrator.

### 2.3 GitHub Copilot app — candidate coordinator, not yet validated

GitHub's current official documentation describes the Copilot app as a desktop application for agent-driven development. It documents:
- parallel agent sessions and isolated workspaces using dedicated Git worktrees and branches;
- projects that can span repositories or focus on tasks without a repository;
- interactive, plan and autopilot session modes;
- global instructions, MCP servers and agent skills;
- recurring automations;
- GitHub issues, pull requests and CI workflow integration;
- Windows support, including WSL 2 for agent sessions.

Official source: https://docs.github.com/en/copilot/concepts/copilot-surfaces/github-copilot-app

**Lifeconomist assessment:** This makes Copilot app a credible candidate for coordinating repository-aware tasks and parallel research/production workstreams. However, GitHub describes it primarily as an agent-driven development environment. The existence of projects that do not require a repository is promising, but it does not prove that the app is the best general research/documentary orchestrator.

**Still to test:** non-coding research tasks; long-document and PDF handling; source citation/page traceability; quality of independent challenge; durable project memory; non-GitHub integrations; cost/usage limits; Windows/hardware impact; safe write permissions; and whether parallel agents actually reduce total human time after reconciliation.

The user has previously experimented with Copilot app on a weather-app software demonstration. That establishes familiarity with one coding workflow, not suitability for Lifeconomist's research workflow.

### 2.4 Descript — connected production capability

**Observed connector capability in this session:**
- search projects, folders and media;
- inspect project compositions and media;
- import media and transcribe audio/video;
- export transcripts and subtitles;
- export timeline files for other editors;
- ask Descript's Underlord agent to edit an existing project from natural-language instructions;
- create social clips;
- publish a composition and retrieve its share/download results.

Descript's current official material describes Underlord as an AI video editor/co-editor, alongside text-based editing, transcription, filler/retake removal, audio enhancement and other editing capabilities.

Official sources:
- https://www.descript.com/underlord
- https://www.descript.com/features

**Lifeconomist assessment:** Descript already offers a substantial capability set for narration/audio/video tasks. It should be evaluated before adding a separate editing agent or custom audio/video automation. A bounded test should compare a copy of a short narration segment, with the original preserved, and assess edit accuracy, voice preservation, pacing and review time.

**Limits and unknowns:** This does not prove that Descript can replace the user's current ChatCut workflow, reproduce the project's exact documentary visual style, or handle source-heavy scene construction and complex visual timing without substantial human work. Descript editing is not a substitute for evidence verification.

### 2.5 Canva — connected visual design capability

**Observed connector capability in this session:**
- search and read existing designs;
- inspect pages and assets;
- create and edit designs;
- access brand kits and templates;
- autofill eligible templates;
- copy, merge and resize designs;
- upload and manage assets;
- generate images and perform selected image operations;
- create video through the available video-generation workflow.

Canva's current Help Centre says its AI Connector can connect supported assistants, including ChatGPT, Claude, Gemini and Microsoft Copilot, to Canva. Feature availability varies by plan; video generation through MCP is limited to eligible paid plans, and some template features also require paid plans.

Official sources:
- https://www.canva.com/help/mcp-agent-setup/
- https://www.canva.com/en_gb/help/mcp-canva-usage/
- https://www.canva.dev/docs/apps/mcp/

**Lifeconomist assessment:** Canva can already support reusable visual identity, thumbnails, diagrams and selected design workflows. It is a stronger candidate for editable design production than building a custom graphics system. The user's actual documentary graphics still need human inspection for factual accuracy, legibility, consistency and appropriate use of source evidence.

**Limit:** A generated visual is not documentary evidence. Generated video is not automatically suitable for the project's documentary style or factual standards.

### 2.6 ChatCut — existing user workflow, connector not observed

ChatCut is part of the documented Episode 01 editing workflow. No ChatCut connector or callable ChatCut action is exposed in the current tool inventory.

**Current classification:** user-operated/manual editing environment until its current capabilities, automation options, export/import formats and integration surface are verified.

Do not assume it has no automation features simply because no connector is present here. Equally, do not design a new integration before checking the current product and the user's actual editing steps.

### 2.7 n8n and other workflow platforms — not yet selected or connected

n8n remains a candidate only. No n8n connector or deployed workflow was observed in this session. Its necessity is not established while ChatGPT, GitHub, Descript, Canva and scheduled automation capabilities already cover parts of the workflow.

Before evaluating or installing a separate automation platform, identify a concrete cross-tool task that cannot be handled reliably by existing native features or a simpler manual process.

## 3. Workflow capability map

| Workflow stages | What existing capabilities can already assist with | What remains human-led or unproven |
|---|---|---|
| 1–3. Topic discovery, continuity and scope | ChatGPT reasoning and web search; GitHub repository search/read; file search; draft research briefs and scope maps. | Topic value, editorial scope, resolving competing priorities and approving changes. Persistent cross-episode memory/retrieval quality must be tested. |
| 4–5. Source discovery, retrieval and provenance | Web search; retrieval of public pages; project file handling; GitHub source registers and metadata records. | Source authority, authenticity, completeness, legal status and source rights. Reliable bulk retrieval/version monitoring is not yet established. |
| 6. PDF/document processing | File ingestion and reading; Python/container processing; possible scripted extraction where suitable libraries and input formats permit. | OCR accuracy, exact physical/printed page mapping, table/footnote fidelity and visual verification. A repeatable batch pipeline has not been proven. |
| 7–8. Claim mapping and independent challenge | ChatGPT can draft claim breakdowns, source mappings, counter-questions and verification searches; GitHub can preserve structured records. | Independent verification quality, precise passage support, contradiction resolution and approval. Separate agents are not yet proven to be genuinely independent. |
| 9. Deep subject understanding | ChatGPT can help compare mechanisms, construct explanations and identify unanswered questions; web search supplies further sources. | Human understanding and interpretation. No agent output can be treated as proof of understanding or authority. |
| 10–12. Teaching architecture, narration and reconciliation | ChatGPT can assist with structure, plain-language explanations, narration drafts and source-to-script mapping; GitHub can track versions and approvals. | Editorial direction, comprehension, voice, claim approval and final narration. Reliable automatic claim-to-script reconciliation needs a pilot. |
| 13–14. Visual research, asset planning and capture | Canva can create/edit visual assets; GitHub can hold asset registers; ChatGPT can draft scene and capture briefs; file/Python tools can help organise metadata. | Source-page authenticity, crop/context accuracy, visual meaning, licensing and final asset approval. Automated rights clearance is not established. |
| 15. Recording and audio | Descript can import/transcribe and process/edit audio; its Underlord agent can perform supported editing tasks. | User's recording/performance and approval that cleanup preserves meaning, voice and natural delivery. |
| 16. Video assembly/editing | Descript Underlord can assist with video editing; Canva can create certain video/design outputs; timeline export can support other editors. | Fit with current ChatCut workflow, documentary pacing, source-driven visuals, exact timeline control and reliable cross-tool hand-off. |
| 17. QA/export | Descript project/transcript inspection; Canva design inspection; GitHub records/checklists; ChatGPT can assist with structured QA. | Full human watch/listen, claim/visual consistency, final audio judgement and release approval. |
| 18. Publishing/adaptation | Descript can publish its composition; Canva can export supported design formats; ChatGPT can draft platform metadata. | User's YouTube, LinkedIn and TikTok publishing steps remain separate unless their platform integrations are verified. Platform-specific checks and release decision remain human-controlled. |
| 19. Feedback/learning | GitHub can preserve issues/decisions; scheduled automations can prompt recurring review; ChatGPT can classify supplied feedback. | Reliable audience-data collection and event-triggered feedback ingestion are not yet established. Human decides whether feedback warrants correction. |

## 4. Initial gap classification

These are gaps in the observed current workflow, not claims that no product in the market can solve them.

### Gap A — Reliable page-level document intelligence

We can read and process documents, but a repeatable process that batches legal/regulatory PDFs, preserves source identity, maps physical PDF pages to printed pages, extracts candidate passages, flags OCR uncertainty and generates a reviewable asset register has not been demonstrated.

**Why it matters:** Episode 02 and future financial investigations rely on exact legal and regulatory wording. This may be a high-value, reusable capability.

### Gap B — Durable, provenance-preserving research reuse

GitHub preserves records, and search tools can retrieve them. What has not yet been proven is a reliable retrieval process that finds the right Layer 1 findings, preserves source links and limitations, detects stale information and prevents old findings from being reused outside their original context.

**Why it matters:** This is central to the three-layer efficiency principle and avoiding repeated deep research.

### Gap C — Claim/evidence/script/asset traceability

The project has manual evidence logs and capture sheets. A dependable method to link a claim to its source passage, approved narration passage, exact production capture and final asset—with change impact when one item changes—has not yet been demonstrated.

**Why it matters:** It reduces repeated reconciliation and protects documentary accuracy.

### Gap D — Cross-tool orchestration with approval gates

The current ChatGPT environment can call connected tools and scheduled automation is available. A persistent coordinator that can track a multi-stage workflow, delegate bounded work, maintain task state, detect failures, enforce approval gates and hand approved outputs between GitHub, research/document tools and production tools has not yet been demonstrated.

**Why it matters:** This is where a separate orchestrator might be justified, but only after a concrete task and failure-handling requirements are defined.

### Gap E — Current editing workflow integration

Descript has connected AI editing capabilities; ChatCut is part of the user's existing workflow but has no connector visible here. The actual difference in quality, editing time, control and cost between the two workflows is unknown.

**Why it matters:** Do not add automation around an assumed editing bottleneck before testing whether the current editor, Descript or a hybrid workflow is best.

## 5. What this means for the tool strategy

1. **Do not start by installing n8n or building a custom orchestrator.** A cross-tool orchestration gap is plausible but not yet measured.
2. **Use ChatGPT + GitHub as the current research and knowledge working combination.** It already supports source discovery, analysis, file work and canonical record updates.
3. **Evaluate GitHub Copilot app as a candidate coordination environment, not as the automatic winner.** Its parallel agent/worktree, project, skills, MCP and automation features are relevant, but its suitability for research/documentary work must be tested.
4. **Evaluate Descript against actual narration/video tasks.** It already has a connected AI editing agent; avoid duplicating those capabilities elsewhere until a test shows a gap.
5. **Keep Canva for editable visual design workflows.** It already integrates with AI assistants and exposes useful design operations.
6. **Keep ChatCut in the comparison until the current workflow has been inspected.** No decision to replace it has been made.
7. **Only add another tool where an identified gap remains after testing the existing stack.**

## 6. Recommended bounded capability tests

No test below is an approval to change the production system. These are proposed low-risk experiments using copies or non-production outputs.

| Order | Test | Why start here | Evidence required to pass |
|---|---|---|---|
| 1 | Page-level document intelligence on one already-researched Episode 02 PDF | Tests a recurring task tied to the project's strict source/page standards. | Correct source metadata, exact physical and printed page mapping, extract quality, OCR uncertainty flags, review time and a human-checked page manifest. |
| 2 | Layer 1 research retrieval into one Layer 2 episode question | Tests whether prior work can be reused without repeating research or importing stale claims. | Correct relevant findings, direct source references, explicit limits, freshness flags and no unsupported claim promotion. |
| 3 | Claim-to-source-to-narration-to-capture mapping for one approved narration section | Tests the manual reconciliation and capture-sheet hand-off. | Every material claim traceable to exact evidence; exact capture list; clear unresolved items; human approval retained. |
| 4 | Copilot app on a non-code, bounded Lifeconomist task | Tests whether its project/agent model extends usefully beyond software development. | Source accuracy, clear task state, reviewable outputs, no uncontrolled writes, measurable reduction in total human effort. |
| 5 | Descript vs current editing workflow on a copied short narration segment | Tests existing AI editing before adding another editing system. | Voice and meaning preserved, acceptable pacing, usable visual result, edit/review time and total cost. |

**Pilot order rationale:** Start with the evidence/document bottleneck because it is repeatable across financial topics and directly affects the three-layer method. Do not start with a fully autonomous research-to-video workflow.

## 7. Unresolved questions before architecture decisions

- What PDF types dominate the workload: digitally generated, scanned, mixed, tables-heavy or image-heavy?
- What exact page mapping and evidence-register fields are mandatory for every document?
- What is the current time cost of processing one representative PDF manually?
- Can GitHub Copilot app handle a source-led research task with exact citations and durable outputs, not just a coding task?
- Can it use the relevant research/document and production tools through supported MCP connections, and what permissions would that require?
- Does the user want Descript to replace ChatCut, complement it or remain a separate narration/audio tool?
- Which publishing steps are still manual and which are worth automating?
- Which scheduled automations would be genuinely useful, and which connected event sources are supported?
- What are the actual plan limits, credit consumption, privacy settings and costs for each relevant tool?

## 8. Discovery checkpoint — 2 January 2027

**Verified in this session:** ChatGPT tool access to GitHub, Descript and Canva; file/Python/container support; scheduled automation tools; current official product documentation for GitHub Copilot app, Descript Underlord and Canva AI Connector.

**Not verified:** user-specific plan entitlements, all local software features, current ChatCut integration capabilities, Copilot app suitability for non-coding research, end-to-end OCR reliability, independent multi-agent research quality, durable cross-tool orchestration or any actual time savings.

**Initial conclusion:** Lifeconomist already has more usable capability than a blank-slate assessment would suggest. The immediate priority is not acquiring a new platform. It is testing whether the current stack can close the highest-value gaps—starting with page-level document intelligence and provenance-preserving reuse—before deciding whether a separate orchestrator or additional service is justified.

**Next step:** Run the first bounded document-intelligence test on one representative Episode 02 PDF, using a copy and a manual baseline. Record exactly what is automated, what still requires visual human review, the error types and total effort. No production workflow or standards change until that evidence is reviewed.
