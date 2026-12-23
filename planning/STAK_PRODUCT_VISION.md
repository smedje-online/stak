# Stak — Product Vision

**Version:** `0.2.1`\
**Date:** 2026-12-23\
**Status:** Documentation revision collectively approved on 2026-12-23. Vision approved on 2026-12-09 as part of `0.2.0`; text unchanged.\
**Strategic basis:** Stak Strategic Decision Register, `0.2.0`

## 1. Vision

Stak is an independent, open-source and extensible teaching and learning platform.

Stak connects version-controlled teaching content, flexible teaching delivery, practical learning activities, formative feedback and continuous teaching improvement in a coherent educational workflow.

Teaching is organised around Cohorts, while learning is organised around the individual student.

Stak preserves Content as Code, content portability, established external workflows and the separation between content development and concrete teaching delivery.

Stak provides a common foundation for teaching and learning across educational disciplines, with the ability to accommodate discipline-specific needs through extensions.

Stak is developed through small, independently useful releases driven by practical educational needs and validated experience.

## 2. Product identity and purpose

Stak is an independently developed Smedje product initiated and owned by Lars Nysom. Its development, validation and adoption are institution-independent.

Stak addresses the need for a coherent learning environment in which students can access teaching materials, work on practical activities, submit work, including technical solutions and receive academically meaningful feedback. It complements Microsoft Teams rather than replacing it as a communication and meeting platform.

Stak does not replace established content production workflows. Instead, it connects externally maintained teaching content with the practical delivery of education.

## 3. Intended users and value

| Users | Intended value |
|---|---|
| Students | Intuitive navigation, clear activity requirements, individual and group work, submissions, including technical artefacts, formative feedback and opportunities for iterative learning. |
| Teachers | Reuse of existing materials, flexible delivery, reduced administration, configurable activities and feedback, and evidence for targeted guidance and teaching adaptation. |
| Teaching content developers | Versioned, reusable content and structured observations from actual teaching runs to inform subsequent revisions. |

Teaching and content development are distinct responsibilities, even when performed by the same person. Teachers need not maintain repositories or revise shared content to use Stak.

## 4. Product principles

### Content as Code

Teaching materials, activity definitions, question banks, submission specifications, automated tests, evaluation criteria and recommended teaching plans are maintained externally in version-controlled repositories. Content remains independently usable, with openly documented, versioned content specifications and import contracts. Adoption should minimise unnecessary migration of existing materials.

Git is authoritative; hosting and repository organisation remain independent. Imported snapshots support delivery without continued source availability, subject to withdrawal, licensing, access and deletion requirements. Stak validates and processes imported content, supports pre-publication inspection and preserves source traceability and academic meaning.

### Adaptive teaching delivery

Teachers adapt the recommended plan to the progression of a concrete cohort. Materials and activities can be published incrementally and independently for each Course Run. Published content is versioned, traceable and immutable; corrections require a new version, while withdrawal and necessary deletion remain possible. Stak supports different teaching methods rather than imposing one.

### Practical and iterative learning

Learning activities support individual and group work, optional or required submissions, and teacher-defined submission formats, including technical artefacts such as container images. Manual and automated evaluation can be combined with feedback and configurable submission attempts. Untrusted workloads execute outside the Stak core. Ordinary submissions and manual feedback remain available without requiring discipline-specific extensions or automated evaluation infrastructure. Discipline-specific processing and evaluation capabilities evolve incrementally in response to concrete educational needs.

### Formative learning, not surveillance

Formative assessments and evaluation results help students reflect on their learning and teachers identify opportunities for guidance or teaching adaptation. Analysis can take place at cohort, individual and question levels. Stak presents academic evidence rather than automatically profiling students or monitoring passive behaviour. It does not provide summative grading or formal examination delivery.

### Privacy by Design and controlled access

Published content is restricted to relevant cohorts. Access follows membership, teaching responsibility, legitimate educational purposes and applicable data protection requirements. Stak minimises manual user administration and supports institution-independent identity management.

Cohort Membership is for students; Teaching Responsibility determines teacher access. Course Run responsibility grants bounded, non-transitive academic read access, including current students’ individual learning history across previous Cohorts and Course Runs. Activity responsibility alone grants no Cohort-level access. Learning data follows stable student identity and retains original context. Historical associations grant no additional access or feedback write rights.

Derived academic access is bounded by current Teaching Responsibility and the students covered by that responsibility. Historical Cohort Membership does not independently establish access to former students.

Learning data is retained only for legitimate purposes within defined retention policies, with centrally managed deletion. Automated detection of personal data and secrets is a preventive control, not a guarantee of anonymisation. Core learning functionality remains usable without external commercial processing of student learning data. Learning data is not collected or retained for secondary purposes such as product analytics, AI model training or research.

### Continuous teaching improvement

Stak connects teaching experience to content development through automatically generated Course Run documentation and structured teacher observations linked to content versions. Observations and evaluations can be exported for review in the teaching repository without requiring teachers to perform Git operations. Exports must exclude identifiable student data. Content developers need no Stak account or access to learning data. Content developers assess observations and decide on improvements through external review and pull requests.

## 5. Conceptual product model

Stak distinguishes three information areas:

| Area | Purpose | Responsibility |
|---|---|---|
| Content | What is taught: reusable materials, activities, assessments and evaluation definitions. | External version-controlled teaching repositories. |
| Delivery | How teaching is organised and conducted: cohorts, Course Runs, publication, groups, deadlines and observations. | Stak, under teacher control. |
| Learning Data | Evidence of student work: submissions, evaluation results, feedback and assessment responses. | Stak, subject to access and retention policies. |

This is a conceptual distinction, not a decision about services, databases or deployment architecture.

## 6. Product boundaries

Stak is not intended to become:

- A replacement for Teams as a communication and meeting platform.
- A core teaching content authoring, Git-based revision, Git hosting or backlog management platform. Future extensions are possible but not committed.
- A summative grading or formal examination system.
- A behavioural surveillance, engagement scoring or automated student profiling system.
- A permanent archive of anonymised student submissions or a secondary-use learning data collection platform.
- A digital rights management system or an automated group formation system.

Bundling belongs to a separate Inator product. Glimt presents existing slides and compiles student PDFs. Smedje products remain independently usable. Stak must also remain operational without direct integration with institutional student administration systems or directories.

## 7. Development strategy

Stak follows Smedje Development Practices and evolves through small, independently useful releases. Scope expands incrementally based on practical teaching needs and validated experience. Access control is required in the first usable release.

The long-term vision is not a first-release specification. Capabilities such as automated evaluation, formative assessment and Course Run documentation are strategic directions whose implementation order will be determined through domain modelling, architecture and roadmap work.

Technology education serves as the initial focus for product development and practical validation, reflecting the educational experience and concrete needs driving the project.

This focus does not restrict Stak's applicability to other educational disciplines. General teaching and learning capabilities are developed independently of discipline-specific requirements wherever this is practical and justified.

Extension mechanisms evolve incrementally in response to concrete educational needs.

## 8. Intended outcomes

The product should help students find relevant materials and understand what to do next; enable teachers to adapt teaching without duplicating content or administrative work; support iterative learning through meaningful feedback; and make teaching experience available for systematic content improvement without exporting identifiable student data.

These are qualitative product outcomes, not validated results or quantitative success targets.

## 9. Strategic traceability

| Vision area | Principal decision references |
|---|---|
| Identity, purpose and users | STR-02–09, STR-175–180, STR-20, STR-126–128 |
| Content as Code | STR-04, STR-06, STR-181–189, STR-105–107, STR-162–164 |
| Adaptive delivery | STR-14, STR-22–25, STR-37–38, STR-40–46, STR-49–54, STR-109–110, STR-133–135 |
| Practical learning | STR-55–71, STR-84–92, STR-136–140, STR-147–151, STR-179 |
| Formative learning | STR-93–104, STR-152–158 |
| Privacy and access | STR-11–16, STR-18–19, STR-21, STR-26–27, STR-29, STR-31–32, STR-165–174, STR-72–83, STR-131–132, STR-141–146 |
| Continuous improvement | STR-111–123, STR-125, STR-159–161, STR-190–193 |
| Conceptual model | STR-108, STR-114 |
| Development strategy | STR-09, STR-15, STR-128 |

The Strategic Decision Register remains authoritative for individual decisions. This vision summarises accepted directions and introduces no new binding requirements. Rejected and superseded proposals are not reinstated. Technology stack, architecture, licence selection, deployment, detailed retention periods and release scope remain unresolved. The strategic baseline was approved on 2026-12-09; this document does not establish legal compliance or claim that the described capabilities have been implemented.

## Revision history

- `0.1.0-draft.1`: individually approved without changes.
- `0.1.0` (2026-12-09): baseline candidate; metadata and current strategic reference aligned. No substantive vision changes.

- `0.1.0` (2026-12-09): collective approval granted; no substantive vision changes.

- `0.2.0-rc.1`: revised vision and development strategy; collective approval pending.

- `0.2.0-rc.2` (2026-12-09): approved SR-04.3 findings incorporated; collective baseline approval pending.

- `0.2.0` (2026-12-09): collective approval granted by the product owner in SR-04.4; no substantive changes from rc.2. Git publication and project reference synchronisation pending.
