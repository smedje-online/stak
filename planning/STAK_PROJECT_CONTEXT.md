# Stak — Project Context

**Version:** `0.2.1`\
**Date:** 2026-12-23\
**Status:** Maintenance revision collectively approved on 2026-12-23.\
**Purpose:** Persistent working context for the Stak ChatGPT project and handover between project conversations.

## 1. How to use this document

Continue from the documented project state rather than restarting settled discussions. Read the relevant authoritative documents and current evidence before proposing changes. Distinguish accepted decisions, proposals, open questions and verified implementation facts. Do not silently reopen decisions, infer approval from discussion, or treat examples as specifications.

This document summarises the project and its working practices. It is not a substitute for the Strategic Decision Register, a software specification, or an implementation-agent instruction file. Where information is missing or inconsistent, identify the gap and ask for clarification when necessary.

## 2. Product identity and transition

Stak is an independent, open-source extensible teaching and learning platform across educational disciplines, initially focused on technology education, initiated and owned by Lars Nysom as a Smedje product. Development, validation and adoption are institution-independent.

Stak complements Microsoft Teams rather than replacing communication and meetings. Its purpose is intuitive access to teaching materials, practical activities, submissions (including technical artefacts), formative feedback and continuous teaching improvement, with minimal unnecessary administration.

The previous Stak CLI bundler is a separate legacy product direction. Bundling belongs to a separate Inator product; its final name and repository transition remain open. The legacy context, implementation history and reviewed version 0.1.0 should be preserved separately. The legacy TypeScript/Bun stack, configuration model and Build Planner roadmap are not decisions for the new LMS. Do not assume that the LMS has an implemented baseline or that legacy code has been migrated.

Glimt presents existing slides and compiles student PDFs; it is not a presentation authoring tool. Smedje products remain independently usable. No mandatory dependency between Stak, Glimt and Inators is implied.

## 3. Strategic product foundation

The approved Product Vision summarises six principles:

- **Content as Code:** externally maintained, version-controlled materials, activities, assessments, submission specifications and evaluation definitions; open, versioned import contracts and independently usable content.
- **Adaptive teaching delivery:** teachers adapt the plan for each Course Run to the needs of its participating Cohorts. Publication is explicit and incremental. Published academic content is immutable, subject to withdrawal and necessary deletion.
- **Practical and iterative learning:** individual and group activities, teacher-defined submission formats, manual and automated evaluation, configurable attempts and feedback. Untrusted execution remains outside the Stak core; manual workflows remain usable without evaluation infrastructure.
- **Formative learning, not surveillance:** academically relevant evidence at cohort, individual and question levels; no summative grading, formal examination delivery, passive behavioural tracking or automated student profiling.
- **Privacy by Design and controlled access:** restricted cohort access, responsibility-based management, institution-independent authentication, minimal administration, data minimisation and centrally managed retention and deletion.
- **Continuous teaching improvement:** version-linked observations and Course Run documentation feed external content revision without requiring teachers to perform Git operations or exporting identifiable student data.

These are long-term product directions, not a first-release feature list. Access control is required in the first usable release (STR-15). Develop small, independently useful releases in accordance with STR-128.

Git is authoritative and hosting-provider independent. Repository organisation is distinct from Course organisation. Published snapshots remain usable without source availability, subject to applicable restrictions. Import includes validation and pre-publication inspection. Content processing and discipline-specific evaluation may evolve through incremental extensions, without speculative frameworks. External content developers need no Stak identity or academic access.

## 4. Conceptual domain orientation

The accepted distinction between Content, Delivery and Learning Data (STR-108) is conceptual, not a prescribed service or database architecture.

| Area | Responsibility |
|---|---|
| Content | External teaching repositories are authoritative for reusable source content and recommended plans. Imported snapshots and source revisions support traceability. |
| Delivery | Stak manages cohorts, Course Runs, operational adaptation, publication, activities, deadlines, groups and teaching observations. |
| Learning Data | Stak manages submissions, evaluations, feedback and formative responses under access and retention policies. |

Cohorts are independent of courses; interdisciplinary activities and multiple teachers are supported. Cohort Membership represents students only. Teaching Responsibility for a Course Run grants bounded, non-transitive academic read access to participating Cohorts and current students’ individual learning history across earlier Cohorts and Course Runs. Activity responsibility alone grants no Cohort-level access. Learning data follows stable student identity and preserves original context. Read access does not imply management or feedback rights; legitimate educational purpose, privacy and retention requirements apply. Administrative privileges do not automatically confer unrestricted learning-data access.

Derived academic access is bounded by current Teaching Responsibility and the students covered by that responsibility. Historical Cohort Membership does not independently establish access to former students.

STR-12 describes teaching content visibility (Private or Published). Import does not publish. Unpublished teaching content exists independently of a Publication. An established Publication has two lifecycle states: Published and Withdrawn (DM-04.5). Published academic content is immutable. Corrections require a new Publication; supersession is a relationship between Publications.

Publication applies to the Course Run (DM-04.6). Students in all participating Cohorts may access published content subject to academic access, privacy and retention rules. A supplement may address one Cohort’s needs without restricting access to that Cohort (STR-42, DM-04.7).

Group sets may be reused across activities, with submission-time membership snapshots and group-level attempt accounting. Validation, academic evaluation and feedback must be distinguished. Rejected validation and infrastructure failures must not penalise students through attempt consumption as specified in the register.

Course Runs document concrete delivery. A Run Manifest records available delivery evidence, not proof that teaching actually occurred. Observations are not approved backlog entries. Export requires privacy validation and authorised review; content revision takes place externally.

## 5. Product boundaries

Content authoring, Git hosting and revision, and backlog management are outside the core product; future extensions are not committed. Stak is not a Teams replacement, a formal examination or grading system, a DRM system, an automated group formation system, or a permanent archive of anonymised student submissions. Learning data is not collected or retained for secondary purposes such as product analytics, AI training or research. Core learning functionality must remain usable without external commercial processing of student learning data or direct institutional directory/student administration integration.

Automated detection of personal data and secrets is preventive, not a guarantee of anonymity. Controlled sanitisation and false-positive handling must preserve academic integrity and mandatory controls. Do not introduce real student data before the relevant privacy, security and governance prerequisites have been resolved.

## 6. Working roles and development practice

Follow Smedje Development Practices. The established collaboration model is:

- Lars: product owner, decision-maker and approval authority; controls repository changes and release decisions.
- ChatGPT: architecture and domain-design partner, critical sparring partner, task-definition assistant and independent reviewer; not the primary implementation agent.
- Implementation Assistant: a tool-independent role for bounded, approved implementation tasks, including code, tests and review evidence. The tool may be selected or changed as needed (for example, JetBrains Junie, OpenCode or GitHub Copilot). The same scope, acceptance criteria, testing, documentation and review requirements apply regardless of the tool. No implementation assistant, IDE, runtime or technology stack is mandated by this context.

OpenCode served as the implementation assistant for documentation consolidation. The role remains tool-independent.

Discuss responsibilities, design and acceptance criteria before substantial implementation. Prefer small, testable iterations; avoid speculative frameworks and unnecessary process overhead. Prepare copyable implementation tasks with explicit scope, exclusions, acceptance criteria, tests and expected review evidence. Preserve the established user-controlled commit/push workflow; do not assume authority to commit, push or release.

For review, inspect actual diffs, relevant source and tests. Separate demonstrated defects, risks, unresolved questions and preferences. Report evidence and verification limitations; do not treat an implementation agent's test counts as proof of correctness. Avoid repeated cosmetic review cycles. Use the repository's dedicated `review/` directory, preferably grouped by iteration, and exclude root `/review/` from Git. Apply the current approved Smedje practices rather than inventing additional mandatory gates.

Keep handovers short and actionable: current state, decisions, open issues, evidence and next step. Support resumption after pauses without requiring the user to reconstruct the project history. Use Danish for collaboration, English for code and repository documentation; Danish is the established preference for user-facing guidance and UI, with localisation possible. This is a working convention, not a new LMS localisation requirement.

## 7. Documentation and authority

Git is the intended authoritative home of approved project documentation; ChatGPT project files are working reference copies. Do not claim synchronisation or repository changes without verification.

| Document | Role |
|---|---|
| `STAK_STRATEGIC_DECISIONS.md` | Authoritative strategic decisions, stable STR identifiers and status history. |
| `STAK_PRODUCT_VISION.md` | Approved product purpose, users, value and boundaries. |
| `STAK_PROJECT_CONTEXT.md` | Working context, collaboration and handover conventions. |
| `STAK_PROJECT_STATUS.md` | Current phase, completed work, open issues and next actions. |
| `STAK_DOMAIN_MODEL.md` | Domain decisions, concepts, relationships, invariants, open questions and modelling work plan. |
| `STAK_ARCHITECTURE.md` | Future architecture and technical design. |
| `STAK_ARCHITECTURE_DECISIONS.md` | Future architecture decision history. |
| `STAK_ROADMAP.md` | Future incremental release priorities. |
| `STAK_BACKLOG.md` | Future actionable development work. |

Use the Strategic Decision Register for individual strategic requirements. Rejected and superseded decisions are historical records, not active requirements. Later approved decisions may supersede earlier ones explicitly. The status document and verified repository evidence govern implementation status; neither overrides approved strategy. Resolve conflicts explicitly rather than silently editing documents. Keep document versions distinct from software release versions.

## 8. Project conversation organisation

| Conversation | Purpose |
|---|---|
| Stak \| Vision og strategi | Product direction, strategic decisions and baseline approval. |
| Stak \| Domænemodel | Domain concepts, relationships, invariants and terminology. |
| Stak \| Arkitektur | Architecture alternatives, technical decisions and trade-offs. |
| Stak \| Roadmap og backlog | Prioritisation and release scope. |
| Stak \| Iteration <identifier> | Bounded implementation planning, handoff, review and closure; a separate conversation per iteration. |

These are working-room conventions, not a requirement to create every conversation immediately. Use shared approved documents to transfer decisions between conversations. Record changes in the relevant document rather than relying solely on conversation history.

## 9. Current state and next steps

Strategic baseline `0.2.0` supersedes `0.1.0`. It was collectively approved on 2026-12-09 and published in Git. FIND-01 synchronised the tracked documents with the approved archive. Collective approval of documentation revision `0.2.1` closed FIND-02 on 2026-12-23. External ChatGPT project reference synchronisation remains pending.

The product owner collectively approved DM-01 through DM-04. The published [domain model](STAK_DOMAIN_MODEL.md) is `0.1.0-draft.4`. DM-05 — Learning Activities is the next modelling block. Architecture, roadmap and LMS implementation remain pending. See [Project Status](STAK_PROJECT_STATUS.md) for publication evidence and next actions.

## 10. Deferred decisions and safeguards

Resolve domain relationships for interdisciplinary activities, historical group access, group splits/merges, attempt accounting, deadlines after rejection or infrastructure failure, and immutable content versus operational configuration. Resolve identity protocols, import/export formats, execution isolation, storage, backup and deletion mechanisms, deployment, hosting, licence and legacy repository separation in their appropriate phases. Establish lawful processing, responsibilities and retention requirements before real student use. No particular technology stack, first-release scope or compliance claim is established by this context.

## 11. Sources and revision notes

Based on the consolidated Strategic Decision Register `0.1.0-draft.2`, approved Product Vision `0.1.0-draft.1`, the legacy `STAK_CHATGPT_PROJEKTKONTEKST.md` (2026-11-13) for transferable collaboration practices, and the established Smedje working conventions. The legacy product-specific technical decisions are deliberately excluded. The document structure, conversation handover conventions and authority guidance were editorial proposals subsequently approved with the revised context; they introduce no new binding strategic product requirements.

Revision `0.1.0-draft.2`: removed the fixed selection of JetBrains Junie following product owner feedback; the Implementation Assistant role and its responsibilities are tool-independent. No other substantive changes.

Revision `0.1.0` (2026-12-09): baseline candidate; current state and approval metadata aligned. The source versions above are historical provenance. No new working requirements.

Revision `0.1.0` (2026-12-09): collective approval granted; current state updated. No new working requirements.

Revision `0.2.0-rc.1`: candidate context aligned with strategic revision; collective approval pending.

- `0.2.0-rc.2` (2026-12-09): approved SR-04.3 findings incorporated; collective baseline approval pending.

- `0.2.0` (2026-12-09): collective approval granted by the product owner in SR-04.4; no substantive changes from rc.2. Git publication and project reference synchronisation pending.

- `0.2.1` (2026-12-23): collectively approved by the product owner following independent review. Updated publication terminology, collaboration history and modelling progress through DM-04.

Historical provenance: the product owner confirmed unchanged Git publication of `0.1.0`; no independent comparison was performed. SR-01–03.5 approved STR-165–193 and consolidation. Baseline `0.2.0` incorporated the approved SR-04.3 findings.
