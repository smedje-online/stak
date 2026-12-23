# Stak — Strategic Decision Register

Version: `0.2.1`\
Date: 2026-12-23\
Status: Maintenance revision collectively approved on 2026-12-23; `0.2.0` remains the approved strategic baseline.

## Purpose and provenance

This register concerns the new Stak LMS, not the legacy bundler. It consolidates draft.1 and the eight approved strategic review blocks. Accepted denotes an agreed strategic direction; Rejected denotes an excluded proposal; Superseded denotes a replaced decision. IDs remain stable. These decisions are not release commitments or a development backlog. Early entries STR-01–71 originated in a reconstruction from conversation summaries in draft.1; the subsequent review approved the register's treatment, but the original full turns have not been independently verified here.

The revision from baseline 0.1.0 incorporates the approved strategic decisions STR-165–193 and the consolidation outcomes from SR-01–03.5. Collective approval of baseline 0.2.0 was granted by the product owner on 2026-12-09.

## Product identity and principles

| ID | Status | Decision |
|---|---|---|
| STR-01 | Superseded | Stak is an LMS specialised for technology education. |
| STR-02 | Accepted | Complement Teams rather than replace it. |
| STR-03 | Accepted | Move bundling functionality to a separate Inator product. |
| STR-04 | Accepted | Retain existing material production workflows. |
| STR-05 | Accepted | Glimt presents existing slides and compiles student PDFs; it is not a presentation authoring tool. |
| STR-06 | Accepted | Content as Code is a fundamental product principle. |
| STR-07 | Accepted | Smedje products remain independently usable. |
| STR-08 | Accepted | Intuitive student navigation is a core product goal. |
| STR-09 | Accepted | Adopt Smedje Development Practices. |
| STR-10 | Superseded | Stak is not a content authoring platform. Teaching content is created and maintained externally. Stak supports the operational adaptation of teaching delivery without modifying the underlying source content. |
| STR-126 | Accepted | Stak is an independently developed Smedje product initiated and owned by Lars Nysom. It is designed for technology education and is institution-independent. Development, validation and adoption are not dependent on any particular educational institution. |
| STR-127 | Accepted | Stak aims to reduce teachers' administrative workload and avoid unnecessary duplication of work. |
| STR-128 | Accepted | Stak is developed through small, independently useful releases. Scope is expanded incrementally based on practical teaching needs and validated experience. |

## Access, identity and teaching organisation

| ID | Status | Decision |
|---|---|---|
| STR-11 | Accepted | Access control is a core requirement. |
| STR-12 | Accepted | Content is Private or Published; published content is restricted to relevant cohorts, not public. |
| STR-13 | Accepted | Do not implement DRM. |
| STR-14 | Accepted | Separate reusable content from concrete course offerings. |
| STR-15 | Accepted | Include access control in the first usable release. |
| STR-16 | Accepted | Stak supports authentication through external identity providers using open standards. |
| STR-17 | Superseded | Both teachers and students are cohort members. |
| STR-18 | Accepted | Minimise manual user administration. |
| STR-19 | Accepted | Stak supports bulk import of cohort memberships from externally maintained participant lists without depending on a specific student administration system. |
| STR-20 | Accepted | Stak is open source. |
| STR-21 | Accepted | Authentication must not depend on a particular institution, identity provider or institutional directory. |
| STR-22 | Accepted | A cohort may be associated with multiple courses. |
| STR-23 | Accepted | Support interdisciplinary activities. |
| STR-24 | Accepted | Model cohorts independently of courses. |
| STR-25 | Accepted | Activities need not belong exclusively to one course. |
| STR-26 | Accepted | Maintain student lists at cohort level. |
| STR-27 | Accepted | Multiple teachers may collaborate on activities and feedback. |
| STR-28 | Superseded | Cohort teachers may read all published materials for that cohort. |
| STR-29 | Accepted | Teachers manage only courses and activities for which they are responsible. |
| STR-30 | Superseded | Cohort teachers may read submissions from students in their cohort, including other courses. |
| STR-31 | Accepted | Derive access rights from membership and responsibility rather than individual permission assignments. |
| STR-32 | Accepted | Only responsible teachers may provide feedback. |
| STR-129 | Superseded | Teachers may read academic feedback associated with submissions from students in their cohorts. Only responsible teachers may provide or modify feedback within their area of responsibility. Access is subject to legitimate educational purposes and applicable data protection requirements. |
| STR-130 | Superseded | Teachers may access formative assessment results for students in their cohorts across courses, subject to legitimate educational purposes and applicable data protection requirements. |
| STR-131 | Accepted | System administration is separated from teaching responsibilities. Administrative privileges do not automatically grant unrestricted access to student learning data. |
| STR-132 | Accepted | Stak must be operationally usable without direct integration with institutional student administration systems or directories. |

## Reuse, publication and adaptation

| ID | Status | Decision |
|---|---|---|
| STR-33 | Accepted | Teachers may reuse and adapt others' materials with permission. |
| STR-34 | Accepted | Reuse by independent copy rather than an ongoing fork relationship. |
| STR-35 | Rejected | Preserve Git history when permitted. Rejected as a Stak product requirement; external content development practice is unaffected. |
| STR-36 | Accepted | Git copying and version management occur outside Stak. |
| STR-37 | Accepted | Publication is versioned. |
| STR-38 | Accepted | Published content is immutable, including minor corrections. |
| STR-39 | Superseded | Pin a cohort to a single complete course release; replaced by incremental, individual publication (STR-45–46, STR-51). |
| STR-40 | Accepted | Supplemental examples may be provided outside the published release. |
| STR-41 | Accepted | Valuable supplements may be incorporated into later content versions. |
| STR-42 | Accepted | Support cohort-specific supplements. |
| STR-43 | Accepted | Trace published content to its source commit. |
| STR-44 | Accepted | Preserve an independent imported snapshot. |
| STR-45 | Accepted | Publish content incrementally (drip publication). |
| STR-46 | Accepted | Adapt future materials to cohort progression, in either direction. |
| STR-47 | Superseded | Session-level publication lock; replaced by STR-51. |
| STR-48 | Superseded | Maintain an adaptable cohort-specific plan; superseded by STR-110. |
| STR-49 | Accepted | Publication need not require a formal Git release. |
| STR-50 | Accepted | Stak supports session-based teaching organisation without requiring all learning activities to belong to a teaching session. |
| STR-51 | Accepted | Publish and lock individual materials and activities. |
| STR-52 | Accepted | Support bulk publication. |
| STR-53 | Accepted | Solution materials are optional. |
| STR-54 | Accepted | Do not impose a particular pedagogical method. |
| STR-133 | Accepted | Published content is immutable but may be withdrawn. Corrected content is published as a new version. Security and privacy requirements may necessitate deletion. |
| STR-134 | Accepted | Importing content does not automatically publish it. Publication requires an explicit teacher decision. |
| STR-135 | Accepted | Publication and delivery adaptation are independent for each concrete teaching run. |

## Activities, submissions and evaluation

| ID | Status | Decision |
|---|---|---|
| STR-55 | Accepted | Teachers decide which activities offer feedback. |
| STR-56 | Accepted | Exercises and assignments share a common activity concept. |
| STR-57 | Accepted | Support voluntary and mandatory submission. |
| STR-58 | Accepted | Configure submission and feedback independently. |
| STR-59 | Accepted | Teachers define accepted submission formats. |
| STR-60 | Accepted | Support technical artefacts, including container images. |
| STR-61 | Accepted | Automated testing is integral to the submission and feedback concept. |
| STR-62 | Accepted | A submission may contain multiple artefacts. |
| STR-63 | Accepted | Distinguish evaluation from feedback. |
| STR-64 | Accepted | Combine manual and automated evaluation. |
| STR-65 | Accepted | Execute untrusted workloads outside the Stak core. |
| STR-66 | Accepted | Submission formats and evaluation mechanisms are extensible. |
| STR-67 | Accepted | Trace evaluations to the specific versions of task definitions, submitted artefacts, test suites, evaluation criteria and relevant evaluation environment. |
| STR-68 | Accepted | Teachers configure the number of attempts. |
| STR-69 | Accepted | Support single, limited and unlimited attempts. |
| STR-70 | Accepted | Repeated attempts support iterative learning through automated feedback. |
| STR-71 | Accepted | Retain previous attempts and evaluations while a legitimate educational need exists and within applicable retention policies. Large artefacts may have shorter retention than evaluation results. |
| STR-136 | Accepted | Submission requirements, deadlines, attempt policies and available feedback must be explicit and accessible to students before submission. |
| STR-137 | Accepted | Distinguish academic evaluation failures from evaluation infrastructure failures. Infrastructure failures must not penalise students or consume additional submission attempts. |
| STR-138 | Accepted | Teachers control the disclosure of automated evaluation results and underlying test definitions. |
| STR-139 | Accepted | Automated evaluation supports asynchronous execution, with evaluation status and results accessible to the student. |
| STR-140 | Accepted | Submission and manual feedback functionality must remain usable without automated evaluation infrastructure. |

## Privacy and data lifecycle

| ID | Status | Decision |
|---|---|---|
| STR-72 | Accepted | Privacy by Design is a fundamental product principle. |
| STR-73 | Accepted | Support automated detection and handling of personal data in submissions. |
| STR-74 | Accepted | Separate administrative identity data from submission artefacts. |
| STR-75 | Accepted | Prefer rejection to automatic modification of artefacts. |
| STR-76 | Accepted | Allow controlled sanitisation where academic integrity can be preserved. |
| STR-77 | Accepted | Separate submission validation from academic evaluation. |
| STR-78 | Accepted | Validation rejection does not consume an attempt. |
| STR-79 | Accepted | Include credentials and secrets detection in submission validation. |
| STR-80 | Accepted | Automate deletion under defined retention policies; revised from anonymisation-or-deletion proposal. |
| STR-81 | Accepted | Permanent archival of anonymised student submissions is outside current scope. |
| STR-82 | Accepted | Manage retention and deletion policies centrally rather than per teacher. |
| STR-83 | Accepted | Lifecycle management includes temporary artefacts, evaluation environments and backups. |
| STR-141 | Accepted | Automated detection of personal data and secrets is a preventive control, not a guarantee of anonymisation or absence of sensitive information. |
| STR-142 | Accepted | Rejected submissions are not retained as learning artefacts. Temporary processing data is removed as soon as operationally feasible. |
| STR-143 | Accepted | Submission validation supports controlled, activity-specific configuration and authorised handling of false positives without bypassing mandatory security and privacy controls. |
| STR-144 | Accepted | Student learning data is not collected or retained for secondary purposes such as product analytics, AI model training or research. |
| STR-145 | Accepted | Stak supports the responsible data controller in fulfilling applicable data subject rights and data protection obligations. |
| STR-146 | Accepted | Core learning functionality must remain usable without transferring student learning data to external commercial processing services. |

## Groups

| ID | Status | Decision |
|---|---|---|
| STR-84 | Accepted | Students may organise their own groups. |
| STR-85 | Accepted | Teachers may create groups and place students in new or existing groups. |
| STR-86 | Accepted | Support single-member groups. |
| STR-87 | Accepted | Automated group formation is outside scope. |
| STR-88 | Accepted | A cohort may have multiple concurrent group sets. |
| STR-89 | Accepted | Group sets may be reused across courses and activities. |
| STR-90 | Accepted | Record a snapshot of group membership at each accepted submission, subject to retention policies. |
| STR-91 | Accepted | Teachers may open and close group formation. |
| STR-92 | Accepted | Teachers may specify advisory group sizes. |
| STR-147 | Accepted | Learning activities support individual work with individual submissions, group work with individual submissions, and group work with shared submissions. |
| STR-148 | Accepted | Shared submissions, associated evaluation results and group feedback are accessible to all recorded submission participants, subject to applicable access and retention policies. |
| STR-149 | Accepted | Submission attempt policies apply to the submitting entity, whether an individual student or a group. |
| STR-150 | Accepted | A student may belong to at most one group within a given group set while participating in multiple group sets concurrently. |
| STR-151 | Accepted | Group sets may contain a subset of cohort members. Complete cohort participation is not a mandatory requirement. |

## Formative assessment and learning analytics

| ID | Status | Decision |
|---|---|---|
| STR-93 | Accepted | Standpoint tests are formative. |
| STR-94 | Accepted | Summative tests and grading are outside scope. |
| STR-95 | Accepted | Formative assessments provide evidence that helps teachers and students identify academic strengths, knowledge gaps and opportunities for further learning. |
| STR-96 | Accepted | Teachers can analyse test results at cohort and individual levels. |
| STR-97 | Accepted | Results support teaching adaptation and targeted guidance. |
| STR-98 | Accepted | Formal examination delivery is outside scope. |
| STR-99 | Accepted | Support academic progression, not systematic behavioural surveillance. |
| STR-100 | Accepted | Teachers can analyse results at question level. |
| STR-101 | Accepted | Show response counts and participation rates. |
| STR-102 | Accepted | Teachers may inspect concrete answers and answer-option distributions. |
| STR-103 | Accepted | Missing responses are not incorrect answers. |
| STR-104 | Accepted | Automated profiling and student risk classification are outside scope. |
| STR-152 | Accepted | Formative assessment results support student self-assessment and further learning through accessible, academically relevant feedback. |
| STR-153 | Accepted | Teachers control the timing and disclosure of formative assessment feedback, including correct answers and explanations. |
| STR-154 | Accepted | Teachers define attempt policies for formative assessments. Repeated attempts may support practice and reflection. |
| STR-155 | Accepted | Formative assessments support extensible question types appropriate for technology education. |
| STR-156 | Accepted | Formative assessment responses and results are traceable to the specific versions of questions, assessment definitions and evaluation criteria used. |
| STR-157 | Accepted | Assessment questions may be associated with academic topics or learning objectives to support academically meaningful analysis. |
| STR-158 | Accepted | Learning analytics are limited to academically relevant evidence generated through explicit learning activities. Passive behavioural tracking and engagement scoring are outside scope. |

## Content as Code and course delivery

| ID | Status | Decision |
|---|---|---|
| STR-105 | Accepted | Content as Code includes question banks and formative tests. |
| STR-106 | Accepted | Content as Code includes submission specifications, automated tests and evaluation criteria. |
| STR-107 | Accepted | Teaching content remains usable independently of Stak. Stak-specific metadata must not unnecessarily restrict the independent use of the underlying teaching content. |
| STR-108 | Accepted | Distinguish Content, Delivery and Learning Data. |
| STR-109 | Accepted | The repository contains the recommended teaching plan. |
| STR-110 | Accepted | Teachers may adapt the teaching plan for a concrete cohort in Stak. |
| STR-111 | Accepted | Document concrete teaching runs in Git. |
| STR-112 | Accepted | Preserve teacher observations and evaluations in the teaching repository as potential backlog entries. |
| STR-113 | Accepted | Content revision takes place outside Stak through branches, review and pull requests. |
| STR-114 | Accepted | Model a concrete teaching run as a Course Run. |
| STR-115 | Accepted | Stak can generate a Run Manifest automatically. |
| STR-116 | Accepted | Distinguish observations from approved backlog entries. |
| STR-117 | Accepted | Course Run exports must not contain identifiable student data. |
| STR-118 | Accepted | Teachers can record observations and evaluations directly in Stak. |
| STR-119 | Accepted | Support export of observations and evaluations to the teaching repository. |
| STR-120 | Accepted | Teaching delivery and content development are separate processes. |
| STR-121 | Accepted | The teaching role does not itself entail responsibility for revising shared content. |
| STR-122 | Accepted | Link observations to relevant content and its version. |
| STR-123 | Accepted | Recording an observation does not require an improvement proposal. |
| STR-124 | Superseded | Exclude backlog management and Git-based content revision from Stak. |
| STR-125 | Accepted | Using teaching content does not require repository write access. |
| STR-159 | Accepted | Stak supports continuous teaching improvement by connecting versioned teaching content, practical teaching delivery and structured teaching observations, while keeping content revision outside the platform. |
| STR-160 | Accepted | Course Run exports support privacy validation and authorised review before being transferred to external repositories. |
| STR-161 | Accepted | Course Run documentation can be exported independently of direct Git integration. Teachers are not required to perform Git operations. |
| STR-162 | Accepted | Imported teaching content is validated against supported content specifications, with actionable diagnostics for invalid or incompatible content. |
| STR-163 | Accepted | Stak uses openly documented, versioned content specifications and import contracts. |
| STR-164 | Accepted | Adoption of Stak should minimise unnecessary migration of existing teaching content and disruption of established content production workflows. |

## Strategic revision 0.2.0

Individually approved in SR-01–03.4; collectively approved in SR-04.4 on 2026-12-09.

| ID | Status | Decision |
|---|---|---|
| STR-165 | Accepted | Cohort Membership represents the organisational affiliation of students. Teachers are not members of Cohorts by virtue of their teaching responsibilities. |
| STR-166 | Accepted | A user's teaching function is derived from Teaching Responsibility for a Course Run or a Learning Activity rather than from Cohort Membership. |
| STR-167 | Accepted | Teaching Responsibility for a Course Run grants derived academic read access to its participating Cohorts, subject to legitimate educational purposes and applicable access, privacy and retention policies. Such access includes relevant published teaching materials and student learning data across Course Runs associated with those Cohorts. |
| STR-168 | Accepted | Teaching Responsibility for an individual Learning Activity grants access required to fulfil that responsibility but does not independently grant Cohort-level academic access. |
| STR-169 | Accepted | Derived academic access does not propagate through other Course Runs, Cohorts, teachers, students or organisational relationships. Management and feedback permissions remain restricted to the applicable Teaching Responsibility. |
| STR-170 | Accepted | Individual learning data is associated with the student's stable user identity rather than exclusively with Cohort Membership or a particular Course Run. |
| STR-171 | Accepted | Learning data retains its original academic and organisational context, including relevant Course Runs, activities, assessments and content versions, subject to applicable retention policies. |
| STR-172 | Accepted | Users with Teaching Responsibility for a Course Run may access the individual learning history of its current students across previous Cohorts and Course Runs, subject to legitimate educational purposes and applicable access, privacy and retention policies. |
| STR-173 | Accepted | Access to a student's historical learning data does not grant access to previous Cohorts, unrelated students or other academic information solely through historical associations. |
| STR-174 | Accepted | Stak supports continuity of individual learning across changes in organisational affiliation. Such continuity does not establish a requirement for indefinite retention, automated student profiling or secondary use of learning data. |
| STR-175 | Accepted | Stak is an independent, open-source teaching and learning platform. Its long-term product vision encompasses flexible teaching delivery, practical learning, formative feedback and continuous teaching improvement. |
| STR-176 | Accepted | Stak's primary purpose is to support meaningful learning and effective teaching. Content management, development tools and technical integrations are means of supporting this purpose rather than independent product goals. |
| STR-177 | Accepted | Stak is designed to support extensions that introduce additional educational capabilities, discipline-specific functionality and integrations without requiring modifications to the core product. Extensions must respect Stak's security, access control, privacy and content portability principles. Extensibility does not establish a commitment to implement any particular extension or extension framework within a specific release. |
| STR-178 | Accepted | Stak's core domain model and general teaching and learning capabilities must not impose unnecessary restrictions based on educational discipline. Technology education serves as an initial focus for development and practical validation rather than a restriction on product applicability. |
| STR-179 | Accepted | Stak supports discipline-specific validation, processing and evaluation of student submissions through extensible mechanisms. The core learning workflow remains usable with ordinary submissions and manual feedback without requiring discipline-specific extensions or automated evaluation infrastructure. |
| STR-180 | Accepted | Extension mechanisms and contracts are introduced incrementally in response to concrete educational needs. Extensibility must not lead to speculative abstractions, unnecessary infrastructure or delays in delivering independently useful releases. |
| STR-181 | Accepted | Git is the authoritative source of version-controlled teaching content, including content definitions, learning activities, formative assessments and evaluation specifications. Stak maintains imported content snapshots and manages teaching delivery and learning data independently of the source repository. |
| STR-182 | Accepted | Stak must remain independent of specific Git hosting providers and deployment models. Organisations and independent users determine where their teaching content repositories are hosted. Git hosting is an independent infrastructure capability rather than a responsibility of the Stak core product. |
| STR-183 | Accepted | Core content import and version traceability must not depend on proprietary Git hosting provider functionality. Provider-specific integrations may supplement core functionality through appropriate extension mechanisms. |
| STR-184 | Accepted | The availability and integrity of already published teaching content must not depend on the continued availability of its source Git repository. This principle remains subject to applicable access restrictions, content withdrawal, licensing and deletion requirements. |
| STR-185 | Accepted | Stak must not impose unnecessary restrictions on how organisations structure their teaching content repositories. Repository organisation and course organisation are distinct concerns. Content identification and import are governed by documented content specifications rather than an assumed one-to-one relationship between repositories and courses. |
| STR-186 | Accepted | Content authoring, content revision and Git repository management are not responsibilities of the Stak core product. Stak preserves established external content development workflows. Any future extensions supporting content development must respect Git as the authoritative content source and the separation between content development and teaching delivery. |
| STR-187 | Accepted | Stak supports the processing and presentation of teaching content through mechanisms that can be extended to accommodate additional content formats and educational needs. Content processing must preserve source traceability, content portability and the academic meaning of published content. |
| STR-188 | Accepted | Stak validates imported teaching content against applicable content specifications, compatibility requirements and security constraints. Validation provides actionable diagnostics. Content that fails mandatory publication requirements must not be published until those requirements are satisfied. Successful validation does not establish academic correctness or pedagogical quality. |
| STR-189 | Accepted | Users with appropriate Teaching Responsibility must be able to inspect imported teaching content before publication. Pre-publication inspection supports informed publication decisions without modifying the authoritative source content or making unpublished content available to students. |
| STR-190 | Accepted | Responsibility for developing, maintaining and revising teaching content is managed outside the Stak core product. Stak does not require the representation or assignment of Content Development Responsibility as a core domain concept. |
| STR-191 | Accepted | Authors, maintainers and developers of teaching content are not required to have user accounts in Stak. Content provenance and authorship metadata must not require a corresponding Stak user identity. |
| STR-192 | Accepted | Content development responsibility, content authorship and external repository permissions do not independently grant access to teaching delivery or student learning data in Stak. Teaching Responsibility does not independently grant content development responsibility or external repository permissions. |
| STR-193 | Accepted | Stak supports continuous teaching improvement through structured teaching observations and privacy-compliant export to external content development workflows. The assignment, prioritisation, approval and implementation of content improvements remain outside the responsibilities of the Stak core product. |

### Supersession references (SC-01)

- STR-01: replaced by STR-175, 178.
- STR-10: replaced by STR-186.
- STR-17: replaced by STR-165, 166.
- STR-28: replaced by STR-167–169.
- STR-30: replaced by STR-167–169, 172–173.
- STR-124: replaced by STR-186, 193.
- STR-129: replaced by STR-167–169, 172–173.
- STR-130: replaced by STR-167–169, 172–173.

### Approved interpretation notes (SC-02–03 and STR-42)

**Academic access interpretation**

Derived academic access under STR-167–173 must be interpreted in relation to current teaching responsibilities and the students covered by those responsibilities.

Historical associations do not independently establish academic access. Derived read access does not confer permission to create, modify or delete feedback outside the user's applicable Teaching Responsibility.

**Core product and extension boundaries**

Strategic decisions assigning content authoring, content revision, Git repository management and improvement workflows to external systems describe the responsibilities of the Stak core product.

These decisions do not prohibit future extensions consistent with STR-177–180, STR-181–186 and STR-190–193. They do not establish a commitment to develop such extensions.

**Cohort-specific supplements (STR-42)**

The product owner approved the following interpretation for Publication Scope (DM-04.6) and Supplemental Content (DM-04.7):

> Cohort-specific supplements refer to teaching content addressing the pedagogical needs of a particular Cohort. Such supplements do not require Cohort-specific access restrictions within a shared Course Run.

### Approved editorial reconciliation (RC-01–02)

STR-126 remains Accepted under SC-04. Its technology education wording is read as initial development and validation focus under STR-178, not a restriction on applicability. STR-186 does not remove operational adaptation under STR-110. These interpretations were approved in SR-04.3.

## Cross-cutting interpretation and deferred questions

The following notes explain review boundaries; they are not additional approved decisions.

- Publication: STR-38 and STR-51 prohibit overwriting published content; STR-133 permits withdrawal and necessary deletion. STR-12 describes visibility, not necessarily every lifecycle state. STR-110 permits operational adaptation, not source authoring (STR-186).
- Visibility and lifecycle: STR-12 describes teaching content visibility (Private or Published). Unpublished teaching content exists independently of a Publication. Under DM-04.5, an established Publication has exactly two lifecycle states: Published and Withdrawn. Supersession is a relationship between Publications.
- Evaluation: STR-61 establishes automated evaluation as a product capability, not a prerequisite for ordinary submissions (STR-140). STR-65 requires isolation of untrusted execution. STR-67 and STR-156 establish traceability, not indefinite retention (STR-71, STR-80).
- Access: derived academic reading rights (STR-167–173) differ from responsibility-based management and feedback rights (STR-29, STR-32). Legitimate purpose, applicable privacy requirements and historical group access must be resolved in the access model.
- Privacy: STR-73 and STR-79 are preventive controls, not guarantees (STR-141). Controlled sanitisation and false-positive handling (STR-76, STR-143) must preserve academic integrity and mandatory controls. Rejected artefacts are not retained as learning artefacts (STR-142).
- Course Run documentation: STR-111–112 and STR-119 specify the destination and purpose; STR-125 and STR-161 avoid mandatory teacher Git operations. STR-117 and STR-160 constrain exports. A Run Manifest records available delivery evidence; publication alone does not establish that teaching actually occurred.
- Domain modelling: resolve Course Run and interdisciplinary activity relationships, group splits/merges, historical access, attempt accounting, deadlines after rejection or infrastructure failure, and the boundary between immutable content and configurable delivery.
- Architecture: choose identity protocols, import formats, content contracts, runners, isolation, storage, backup/deletion mechanisms, export formats and deployment model. No stack is selected by this register.
- Governance: clarify open-source licence, legacy bundler separation, hosting and data-controller responsibilities, lawful processing, retention periods and required assessments before using real student data. This register does not establish legal compliance.
- Roadmap: prioritise small independently useful releases; not every accepted capability belongs in the first release. Illustrative UI designs and repository layouts from the review are not binding.

## Review outcome and revision history

- `0.1.0-draft.1`: initial register of 125 IDs; 56 Accepted, 67 Proposed, 2 Superseded.
- `0.1.0-draft.2`: all eight review blocks completed without outstanding objections. Adds STR-126–164; STR-35 Rejected; STR-39, STR-47 and STR-48 Superseded. All remaining entries Accepted. No implementation commitment or final baseline approval implied.

- `0.1.0` (2026-12-09): baseline candidate; metadata aligned with the four-document set. No decision rows changed. Collective approval pending.

- `0.1.0` (2026-12-09): collective approval granted by Lars Nysom; no decision rows changed.

- `0.2.0-rc.1`: 193 IDs; 181 Accepted, 11 Superseded, 1 Rejected. SR-01–03.5 approved; collective approval pending.

- `0.2.0-rc.2` (2026-12-09): approved SR-04.3 findings incorporated; collective baseline approval pending.

- `0.2.0` (2026-12-09): collective approval granted by the product owner in SR-04.4; no substantive changes from rc.2. Git publication and project reference synchronisation pending.

- `0.2.1` (2026-12-23): collectively approved by the product owner following independent review. Records the approved STR-42 interpretation and clarifies STR-12 in light of DM-04.5. All decision rows and statuses are unchanged.
