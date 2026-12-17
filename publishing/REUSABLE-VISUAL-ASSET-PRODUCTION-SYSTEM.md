# Reusable Visual-Asset Production System

**Status:** Approved working direction; system design documented, not yet implemented as automation.  
**Applies to:** Lifeconomist documentaries and other visual explainers.  
**Initial pilot:** LIFE-PUB-001 — *When a Bank Makes a Loan, Where Does the Money Come From?*  
**Last updated:** 2026-12-17

## 1. Purpose

Establish a repeatable, provider-neutral process for turning an approved script into a small, reusable, quality-controlled visual asset library. The aim is to reduce repeated planning, tool switching, asset recreation and production delays without sacrificing factual accuracy, editorial judgement, rights management or visual quality.

The system should make each new episode easier. It should not become a large software project or require a fixed vendor, subscription or production application.

## 2. Tool- and provider-neutrality

Lifeconomist does not permanently select or depend on Canva, DaVinci Resolve, ChatCut, a particular image generator, stock library, AI service, cloud platform or file format.

Tools are replaceable capabilities. Select a tool for a defined task based on:
- whether it meets the required output and quality;
- editability and ability to revise later;
- interoperability and export formats;
- cost, free-tier limits, credits and recurring obligations;
- local hardware and connectivity requirements;
- rights, licensing, privacy and commercial-use conditions;
- reliability, learning effort and workflow friction;
- ability to preserve source files and migrate to alternatives.

Use existing tools when they are adequate. Introduce a new tool only when it solves a real production bottleneck better than the current arrangement. Do not rebuild an entire workflow merely because a new tool is fashionable. Avoid single-provider dependency: preserve portable source files, exports, prompts/specifications and asset metadata wherever practical.

## 3. Capability architecture

The production system consists of capabilities, not mandatory brands:

1. **Script and editorial analysis:** identify what the audience must understand, scene purpose, claims and evidence boundaries.
2. **Visual planning:** convert narration into visual concepts, shot/graphic requirements and reuse opportunities.
3. **Asset creation or acquisition:** generate original imagery, author diagrams, source licensed footage, or capture material.
4. **Structured graphic authoring:** create accurate diagrams, charts, labels and motion-ready components in editable form.
5. **Asset library and provenance:** store originals, production exports, source/licence records, metadata and versions.
6. **Assembly and motion:** arrange approved assets with narration, timing, transitions, captions and sound.
7. **Quality assurance:** verify factual, visual, technical, rights and accessibility requirements.
8. **Publishing and feedback:** export, publish, retain final project/source files and record lessons.

One application may cover several capabilities; several applications may be combined. The architecture does not prescribe a one-tool-per-stage arrangement.

## 4. Standard workflow

### Stage A — Script-to-visual breakdown
- Start only from the current script or an explicitly approved working draft.
- Identify each scene's communication purpose and the exact idea the viewer must understand.
- Classify the visual need: footage, still image, explanatory diagram, chart, text treatment, animation, screen capture or mixed composition.
- Separate illustrative atmosphere from evidence-bearing visuals.
- Identify possible reuse across scenes and future episodes.
- Flag unresolved narration, factual, source or rights questions before creating dependent assets.

**Output:** scene-to-visual plan and candidate asset list.

### Stage B — Search and reuse before creation
- Search the existing library and current project media before creating or acquiring anything.
- Check whether an existing master can be reused, adapted or re-emphasised.
- Reuse only when context, accuracy, resolution, rights and audience comprehension remain suitable.
- If a suitable asset exists, record its new intended use; do not create a duplicate.
- If no suitable asset exists, define the minimum new asset needed.

**Output:** reuse decisions and a bounded creation/acquisition queue.

### Stage C — Batch production
- Group assets by visual family, design system or production method to reduce repeated setup and tool switching.
- Create a master/template first where repeated use is likely.
- Produce variants from the master rather than recreating each version independently.
- Use generated imagery for illustrative visuals, not for precise financial figures, chart values, labels or accounting entries that require exactness.
- Keep editable structured sources for diagrams, charts and text-heavy graphics.
- Batch generation is a convenience, not a reason to create unnecessary assets.

**Output:** draft assets and editable source files.

### Stage D — Review and approval
Each asset must pass relevant checks before it enters the approved library:
- communicates the intended idea at normal viewing size;
- contains correct labels, figures, directionality and relationships;
- does not imply unsupported causality, events or evidence;
- is consistent with the script and source audit;
- has acceptable visual quality, legibility, contrast and aspect ratio;
- has known origin, rights, licence, attribution and usage restrictions;
- has a usable editable original or a documented reason why none exists.

Mark unresolved or rejected items clearly. A generated image is not automatically approved.

**Output:** approved asset or a recorded revision request.

### Stage E — Library registration and export
Store the editable original and production-ready export separately when possible. Record:
- stable asset ID and title;
- asset type and subject/tags;
- master, variant or episode-specific status;
- intended and actual scene/episode uses;
- source/origin and creation method;
- rights/licence/permission/attribution and verification status;
- editable source location and export location;
- dimensions, aspect ratio, frame rate or other relevant technical properties;
- version, approval status, reviewer/date and known limitations.

Use descriptive filenames and stable IDs. Do not put large media files in GitHub merely to make the library appear complete; GitHub should hold the system, specifications, metadata and links/references. Store media in an appropriate local or otherwise controlled asset store with backup.

### Stage F — Assembly and final checks
- Import only approved, correctly versioned assets.
- Assemble against actual narration and scene timing.
- Verify that visual reuse does not create misleading continuity or repetition.
- Check final output for factual consistency, legibility, synchronization, sound, captions, licensing and technical export requirements.
- Preserve project files and final exports, and record the production checkpoint.

## 5. Library structure

A portable starting structure (adapt to the chosen storage and editor; not a requirement to use a particular application):

```text
Lifeconomist/
  production-assets/
    master-templates/
      financial-diagrams/
      economic-diagrams/
      data-graphics/
      titles-and-transitions/
      motion-elements/
    reusable-visuals/
      banking/
      businesses/
      households/
      production-and-trade/
      institutions/
    episode-assets/
      LIFE-PUB-001-bank-money-creation/
        originals/
        exports/
        references-and-rights/
    asset-index/
```

Avoid duplicating a master asset into every episode folder. Keep the master in the shared library and record episode use in the asset index. Episode-specific adaptations should point back to their master.

## 6. Asset identity and status

Suggested ID pattern: `LIFE-[CATEGORY]-[SEQUENCE]-V[VERSION]` or, for an episode asset, the existing production ID plus a stable asset number (for example, `LIFE-PUB-001-V03`). Do not rename IDs after they have been cited in production records; use version numbers for revisions.

Suggested lifecycle:
- **Candidate:** identified but not created/acquired.
- **Draft:** created/acquired but not reviewed.
- **Needs revision:** review found a problem.
- **Approved:** passed required checks and can be used.
- **In use:** placed in an active production.
- **Archived:** retained for history but not recommended for new use.

Keep rights status separate from visual approval: for example, an excellent-looking asset with unverified rights is not cleared for publication.

## 7. Reuse and template strategy

Prioritise assets with high expected reuse:
- financial accounting and money-flow diagrams;
- economic production, distribution and exchange diagrams;
- charts and data-visualisation styles;
- titles, lower-thirds, labels and transitions;
- recurring visual metaphors and neutral backgrounds;
- recurring environments and illustrative footage.

A master should define the visual grammar and editable structure. Episode variants may change values, highlighted components, labels or animation states while preserving the underlying logic. Never reuse a graphic if the new context changes its meaning.

## 8. Automation policy

Automate repeatable clerical work where it is reliable and proportionate:
- script/scene inventory and asset-ID assignment;
- filename and folder creation;
- metadata/index updates;
- generation of standard export variants;
- checks for missing metadata, dimensions or rights fields;
- batch rendering or conversion when supported;
- production checklists and status reports.

Keep human approval for:
- economic and factual meaning;
- visual interpretation and causal implications;
- source and licence acceptability;
- editorial taste and final publication.

Do not build custom automation before a repeated manual bottleneck is observed. Start with templates, naming conventions, a checklist and a simple index. Add scripts or integrations only when they demonstrably save time and remain portable.

## 9. Tool evaluation and replacement

When a task requires a tool, compare available options against the capability and constraints above. Record the task, candidates checked, evidence, costs/limits, chosen option, reason, alternatives and any lock-in risk. A tool choice is provisional and revisable; it is not a permanent project standard unless separately justified.

Prefer open, common and portable formats where practical (for example SVG/PDF/PNG for graphics, WAV for audio, MP4 for delivery, and editable source formats where available). Choose formats according to the actual downstream workflow; no single format is mandatory for every asset.

## 10. Pilot application: LIFE-PUB-001

The first pilot will use the current documentary's master bank-and-borrower balance-sheet graphic (asset LIFE-PUB-001-V03).

Proposed sequence:
1. Confirm the current script wording and source-audit boundaries for the hypothetical $100 loan.
2. Define the accounting content and visual states before choosing an authoring tool.
3. Create an editable master diagram showing the bank and borrower separately.
4. Review labels, entries and matching relationships for accuracy.
5. Export a clean static version first; create animation or scene variants only where narration requires them.
6. Reuse the master in Scenes 2, 3 and 5; create a controlled principal-repayment adaptation for Scene 9.
7. Register source, export, version, rights/origin and approval status.
8. Test import into the existing video-editing environment only after the graphic is approved.

The diagram must preserve:
- Bank: loan receivable asset +$100; deposit liability +$100.
- Borrower: deposit asset +$100; loan liability +$100.
- The example is hypothetical and describes a common commercial-bank loan that credits a customer's account.
- Do not conflate customer deposits with central-bank reserves.
- Do not imply unlimited lending or that real resources are created by the accounting entries.
- Any arrows or transaction sequence must be explained in plain language.

No specific design application, image generator, video editor, storage provider or automation platform is selected by this document.

## 11. Current state and next action

**Established:** provider-neutral production architecture, reusable asset principles, workflow stages, quality/rights gates, suggested library structure, lifecycle statuses, automation policy and pilot sequence.

**Not yet done:** no new asset has been created or acquired under this system; no folder structure or automation has been implemented; no tool comparison has been completed for the first diagram; no visual has been approved or imported.

**Next action:** create the content specification and visual layout for LIFE-PUB-001-V03 before selecting the most suitable available authoring method. Preserve the existing production checkpoint's separate task to reconcile missing Scene 6–7 narration and Scenes 8–9 recording status; do not invent content or let that unresolved item alter the accounting graphic.

## 12. Change history

- **2026-12-17:** Documented a provider-neutral, reusable visual-asset production system at the user's request. Explicitly avoided permanent selection of Canva, DaVinci Resolve, ChatCut or any other provider. Established a capability-based tool selection policy and selected the bank-and-borrower balance-sheet graphic as the pilot asset specification task.
