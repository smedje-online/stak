# Stak — Domain Model

**Version:** `0.1.0-draft.2`  
**Date:** 2026-12-09  
**Status:** Working draft — DM-01 and DM-02 decisions accepted; collective consolidation review pending  
**Strategic basis:** `STAK_STRATEGIC_DECISIONS.md` 0.2.0 (collective approval and publication reported by product owner on 2026-12-09; available reference and Git copies still labelled 0.2.0-rc.1)

## 1. Purpose and modelling approach

This document records accepted domain concepts, relationships, invariants and decisions, together with unresolved questions. It is not an architecture specification, database schema or release commitment. Accepted strategic decisions remain authoritative; changes require explicit approval. Examples are illustrative. Accepted blocks may be extended or explicitly revised as later modelling reveals new requirements.

Content, Delivery and Learning Data are conceptual information areas (STR-108), not prescribed bounded contexts, services or storage boundaries.

Guiding design principle: Stak is designed to support learning, not merely the distribution of teaching content. Domain concepts and product capabilities should be evaluated according to their contribution to meaningful learning, effective teaching and student autonomy. This is a modelling guideline consistent with the approved vision, not a new strategic requirement.

## 2. DM-01 — Teaching organisation

**Status:** Accepted and consolidated on 2026-12-09.

### 2.1 Ubiquitous language

| Concept | Definition | Information area |
|---|---|---|
| Course | A reusable academic teaching unit with a stable identity independent of individual Course Runs and content revisions. | Content (provisional placement) |
| Cohort | An organisational grouping of students with an independent identity and lifecycle. | Delivery |
| Course Run | A concrete delivery of exactly one Course to one or more Cohorts. | Delivery |
| Session | An organisational unit within a concrete Course Run, used to organise teaching materials and learning activities. | Delivery |

### 2.2 Relationships

```mermaid
erDiagram
    COURSE ||--o{ COURSE_RUN : delivered_as
    COHORT }|--o{ COURSE_RUN : participates_in
    COURSE_RUN ||--o{ SESSION : contains
```

| Relationship | Cardinality |
|---|---|
| Course to Course Run | A Course has zero or more Course Runs; a Course Run has exactly one Course. |
| Cohort to Course Run | A Cohort participates in zero or more Course Runs; a Course Run has one or more Cohorts. |
| Course Run to Session | A Course Run contains zero or more Sessions; a Session belongs to exactly one Course Run. |

The diagram expresses conceptual relationships only. Multiple Cohorts may share a Course Run, for example when two semester cohorts receive joint teaching for resource reasons. Their organisational identities remain distinct.

### 2.3 Accepted domain decisions

#### DM-01.1 — Course Run cardinality

**Status:** Accepted.

A Course Run represents a concrete delivery of exactly one Course to one or more Cohorts.

A Course may have zero or more Course Runs. A Cohort may participate in zero or more Course Runs, concurrently or sequentially.

Each Course Run maintains its own operational teaching plan, publication state and delivery configuration.

**Strategic references:** STR-14, STR-22, STR-24, STR-110, STR-114, STR-135.

#### DM-01.2 — Cohort independence and lifecycle

**Status:** Accepted (revised in Review 1).

A Cohort represents an organisational grouping of students with an independent identity and lifecycle.

The lifecycle of a Cohort is independent of Courses, Course Runs, semesters and formal educational programmes.

A Cohort may persist across multiple teaching periods, and its membership may change over time.

Completion of a Course Run does not automatically terminate its associated Cohorts.

Teachers are associated with Cohorts through Teaching Responsibility rather than Cohort Membership.

**Strategic references:** STR-22, STR-24, STR-26, STR-126, STR-132, STR-165–166.

#### DM-01.3 — Course identity and content independence

**Status:** Accepted.

A Course represents a reusable academic teaching unit with a stable identity independent of individual Course Runs and content revisions.

The identity of a Course is independent of the technical organisation and location of its teaching content, including repositories, repository paths and source revisions.

Changes to teaching content do not inherently create a new Course.

Operational teaching plans, publication state, deadlines and teaching responsibilities are not part of the reusable Course itself.

**Strategic references:** STR-06, STR-186, STR-185, STR-14, STR-43, STR-45, STR-107, STR-114, STR-135, STR-164.

#### DM-01.4 — Course Run identity and lifecycle

**Status:** Accepted.

A Course Run has a stable identity independent of its participating Cohorts, assigned teachers, teaching plan and planned teaching period.

A Course Run supports four lifecycle states: Planned, Active, Completed and Cancelled.

Lifecycle transitions are explicitly controlled by authorised users and are not automatically determined by calendar dates.

The lifecycle state of a Course Run is distinct from content publication, access control, submission policies and data retention.

Completion or cancellation does not inherently cause content withdrawal or deletion of learning data.

**Strategic references:** STR-14, STR-37, STR-45, STR-80, STR-110, STR-114, STR-115, STR-133, STR-134, STR-135.

| State | Meaning |
|---|---|
| Planned | Created and under preparation. |
| Active | Operational teaching delivery. |
| Completed | Teaching delivery has concluded. |
| Cancelled | Cancelled or discontinued without ordinary completion. |

Detailed allowed transitions, reopening, participation changes and access consequences remain open. No automatic publication follows creation or activation. Completion does not itself establish that feedback is finished or override applicable retention and access rules. Archiving is not a teaching lifecycle state.

#### DM-01.5 — Session identity and organisation

**Status:** Accepted (revised proposal).

A Session represents an organisational unit within a concrete Course Run, used to organise teaching materials and learning activities.

A Session has a stable identity and belongs to exactly one Course Run. A Course Run may contain zero or more Sessions.

Sessions represent academic and organisational structure rather than scheduled teaching events. Calendar dates and times are not part of the Session model.

Sessions may originate from the recommended teaching plan or be created and adapted during teaching delivery without modifying the underlying source content.

Sessions may organise different forms of study activity and are not restricted to teacher-led instruction or contact hours.

Session membership is not mandatory for teaching materials or learning activities.

A Session does not constitute a publication, versioning or access control boundary.

**Strategic references:** STR-186, STR-46, STR-50, STR-51, STR-54, STR-109, STR-110, STR-114, STR-126.

The Danish study activity model is a source of pedagogical inspiration (https://danskeprofessionshøjskoler.dk/studieaktivitetsmodel-2/). Its categories are not accepted mandatory domain concepts. Classification and expected effort are deferred to DM-05. Session scheduling is excluded; activity deadlines remain relevant under STR-136. Session Definition and Content Revision remain provisional terms pending DM-03/04.

### 2.4 Derived invariants and constraints

- Every Course Run has exactly one Course and at least one Cohort.
- Courses and Cohorts may exist without Course Runs.
- Every Session belongs to exactly one Course Run; Course Runs need not contain Sessions.
- Content revision does not inherently change Course identity.
- Course Run state is not automatically determined by calendar dates.
- Completing a Course Run does not automatically terminate Cohorts, withdraw content or delete learning data.
- Sessions are optional academic structures, not calendar events or publication, versioning or access boundaries.
- Operational adaptation must not overwrite immutable published content or modify the underlying source content.

## 3. DM-02 — Identity and responsibility

**Status:** Individual decisions accepted; consolidated document awaiting collective review (Review 3).

### 3.1 Ubiquitous language and relationships

| Concept | Meaning |
|---|---|
| User | A person with a stable domain identity independent of authentication identities. |
| External Identity | An externally authenticatable identity; detailed linking is deferred. |
| Cohort Membership | A continuous period of student affiliation with a Cohort. |
| Teaching Responsibility | Operational responsibility for a concrete Course Run or Learning Activity. |
| Administrative Authority | Administrative responsibilities independent of academic participation and teaching. |
| Content Developer | An actor responsible for content development outside the core product; not a required core entity. |
| Individual Learning History | Retained individual learning data associated with a stable User identity; a conceptual view, not a separate required entity. |

```mermaid
erDiagram
    USER ||--o{ COHORT_MEMBERSHIP : holds
    COHORT ||--o{ COHORT_MEMBERSHIP : includes
    USER ||--o{ TEACHING_RESPONSIBILITY : holds
    USER ||--o{ INDIVIDUAL_LEARNING_DATA : associated_with
```

Each Teaching Responsibility concerns a Course Run or a Learning Activity. Multiple Users may share responsibility for the same scope. The detailed activity relationships are deferred to DM-05. Administrative Authority is a distinct function, not a separate User type. The diagram does not prescribe storage or an authorisation implementation. Student and Teacher are derived contextual functions; no Teacher membership is required.

### 3.2 Accepted domain decisions

#### DM-02.1 — User identity and contextual roles

**Status:** Accepted (revised in Review 2).

A User represents a person interacting with Stak and has a stable domain identity independent of external authentication identities.

User identity is independent of email addresses, institutional identifiers and organisational affiliations.

Student and Teacher are contextual academic functions rather than mutually exclusive User types.

The Student function is derived from Cohort Membership. The Teacher function is derived from Teaching Responsibility.

Academic membership, teaching responsibility and administrative authority are distinct concepts and are not inherent properties of a User.

User information is limited to what is necessary for legitimate product purposes.

**Strategic references:** STR-16, STR-18, STR-21, STR-31, STR-72, STR-74, STR-126, STR-131–132, STR-165–166, STR-170.

#### DM-02.2 — Cohort Membership

**Status:** Accepted (revised in Review 2).

A Cohort Membership represents the organisational affiliation of a Student with a Cohort.

Each Cohort Membership relates exactly one User to exactly one Cohort.

A User may have zero or more Cohort Memberships, and a Cohort may have zero or more members.

A User may have at most one active membership within the same Cohort.

Cohort Membership represents student participation and does not establish Teaching Responsibility.

Participation in a shared Course Run does not create membership in other participating Cohorts.

A User must not simultaneously participate as a Student and hold Teaching Responsibility within the same Course Run or Learning Activity.

**Strategic references:** STR-19, STR-22, STR-24, STR-26–27, STR-31–32, STR-132, STR-165–169.

#### DM-02.3 — Membership lifecycle and history

**Status:** Accepted (revised in Review 2).

A Cohort Membership represents a continuous period of organisational affiliation between a Student and a Cohort.

A Cohort Membership has a stable identity and supports two lifecycle states: Active and Ended.

The beginning and end of a membership are recorded to support historical traceability.

Rejoining a Cohort after membership termination creates a new Cohort Membership rather than reactivating the previous membership.

A transition between Cohorts terminates the previous Cohort Membership and creates a new membership in the receiving Cohort without changing the User's identity.

Stak does not require the administrative or personal reason for membership termination to be recorded.

Historical memberships do not inherently grant continued access to teaching content or learning data.

Membership termination does not inherently cause deletion of associated learning data. Historical membership information and learning data remain subject to applicable retention and deletion policies.

**Strategic references:** STR-19, STR-26, STR-31, STR-71–72, STR-80–82, STR-145, STR-165, STR-170–174.

#### DM-02.4 — Teaching Responsibility

**Status:** Accepted (decision text unchanged).

Teaching Responsibility represents a User's operational responsibility for a concrete Course Run or Learning Activity.

Teaching Responsibility is distinct from Cohort Membership, system administration and responsibility for external content development.

Multiple Users may share responsibility for the same Course Run or Learning Activity.

A User responsible for a Course Run inherently has teaching responsibility for learning activities belonging exclusively to that Course Run.

Additional Teachers may be assigned responsibility for individual Learning Activities without being responsible for the associated Course Run.

Teaching responsibilities are additive within the applicable access and privacy constraints.

Sessions do not constitute independent teaching responsibility boundaries.

**Strategic references:** STR-27, STR-29, STR-31, STR-32, STR-120, STR-121, STR-127, STR-131, STR-166–169, STR-192.

Inheritance for interdisciplinary activities remains open (DM-05).

#### DM-02.5.1 — Membership and responsibility model

**Status:** Accepted (decision text unchanged).

Cohort Membership represents student participation in a Cohort.

Teaching Responsibility represents a User's function as a Teacher within a concrete Course Run or Learning Activity.

Academic functions are derived from domain relationships rather than separately assigned academic roles.

Teaching Responsibility does not require Cohort Membership.

Teaching Responsibility for a Course Run establishes an academic relationship with its participating Cohorts and provides cross-course academic reading rights, subject to legitimate educational purposes and applicable privacy and access constraints.

Teaching Responsibility assigned exclusively to individual Learning Activities does not establish cohort-wide academic reading rights.

A User must not simultaneously participate as a Student and hold Teaching Responsibility within the same Course Run or Learning Activity.

**Strategic references:** STR-27, STR-29, STR-31–32, STR-72, STR-165–169. See SC-02.

#### DM-02.5.2 — Academic reading scope

**Status:** Accepted (revised in Review 2).

Academic reading rights derived from Teaching Responsibility for a Course Run extend to the Cohorts directly participating in that Course Run.

These rights include relevant published teaching content and academic learning data associated with the Students covered by the current Teaching Responsibility.

Access to individual historical learning data is governed by DM-02.5.3 and is not restricted to the Student's current Cohort.

Academic reading rights do not grant teaching management, evaluation or feedback responsibilities outside the assigned Teaching Responsibility.

Derived academic reading rights do not grant permission to create, modify or delete feedback outside the applicable Teaching Responsibility.

Derived academic reading rights are non-transitive. Access to another Course Run or a Student's historical learning data does not establish academic reading rights for additional Cohorts or unrelated Students.

Historical associations do not independently establish current academic access.

All access remains subject to legitimate educational purposes, applicable privacy requirements and data retention policies.

**Strategic references:** STR-29, STR-31–32, STR-72, STR-131, STR-167–174.

**Interpretation reference:** SC-02.

#### DM-02.5.3 — Historical access and learning continuity

**Status:** Accepted (decision text unchanged).

Individual learning data is associated with the Student's stable User identity and retains its original academic and delivery context.

A Student's access to their own retained learning data is independent of current Cohort Membership and Course Run completion, subject to applicable access and retention policies.

Teaching Responsibility for a Course Run establishes academic reading rights for the Students currently belonging to its directly participating Cohorts.

These reading rights extend to the Students' retained individual academic learning history across Courses, Course Runs and historical Cohort Memberships.

Access to a Student's historical learning data does not establish access to other Students or historical Cohorts.

Historical Memberships and historical Teaching Responsibilities do not independently establish current access rights.

Course Run completion does not inherently revoke access.

All access remains subject to legitimate educational purposes and applicable privacy, retention and deletion policies.

**Strategic references:** STR-31, STR-71, STR-72, STR-95–97, STR-145, STR-152, STR-158, STR-167–174. See SC-02.

Shared learning data and unfinished feedback after departure remain open. Continuity does not imply indefinite retention, profiling or secondary use (STR-174).

#### DM-02.5.4 — Responsibility lifecycle and access conflicts

**Status:** Accepted (decision text unchanged).

Teaching Responsibility has a stable identity and represents a continuous period of responsibility within a defined academic scope.

Teaching Responsibility supports two lifecycle states: Active and Ended. Renewed responsibility creates a new assignment.

Academic access rights are derived from current valid domain relationships. Changes to these relationships affect the associated access rights.

Termination of a relationship revokes access rights derived exclusively from that relationship.

Historical Teaching Responsibilities do not independently grant current access.

A User must not hold Teaching Responsibility for a Course Run or Learning Activity in which the User participates as a Student.

Derived academic reading rights must not grant privileged access to learning data or restricted teaching content within Course Runs or Learning Activities in which the User participates as a Student.

Changes to domain relationships must preserve applicable access invariants.

**Strategic references:** STR-29, STR-31–32, STR-72, STR-131, STR-169, STR-172–173.

Direct conflicts are prevented; indirect conflicts restrict derived access. No advanced conflict-resolution workflow is implied.

#### DM-02.6 — Administrative authority and delegation

**Status:** Accepted (decision text unchanged).

Administrative Authority represents a User's administrative responsibilities within Stak and is independent of academic participation and Teaching Responsibility.

Stak uses a single administrative function without requiring configurable administrative roles or permission hierarchies.

Administrative Authority includes management of Courses, Cohorts, Cohort Memberships, Course Runs, Course Run participation and Course Run Teaching Responsibilities.

Teachers responsible for a Course Run may assign additional Teaching Responsibilities for Learning Activities within their applicable academic scope.

Delegation must preserve applicable access invariants.

Administrative Authority does not inherently grant academic reading, evaluation or feedback rights.

Administrative responsibilities remain distinct from teaching delivery and external content development.

**Strategic references:** STR-18, STR-19, STR-27, STR-29, STR-31, STR-82, STR-127, STR-131–132, STR-166–169, STR-192.

#### DM-02.7 — External Content Development Responsibility

**Status:** Accepted (Review 2).

Content Developer represents an actor responsible for creating, maintaining or revising teaching content.

Content Development Responsibility is managed outside the Stak core product and is not required as a core domain concept.

Authors, maintainers and Content Developers are not required to have User accounts in Stak.

Content provenance and authorship metadata are independent of Stak User identity and do not establish academic access rights.

Content Development Responsibility and external repository permissions do not independently grant access to teaching delivery or student learning data.

Teaching Responsibility does not independently grant Content Development Responsibility or external repository permissions.

A person may independently fulfil teaching and content development responsibilities.

Stak supports continuous teaching improvement through structured teaching observations and privacy-compliant export to external content development workflows.

Future extensions may support content development while preserving Git as the authoritative source and the separation between content development and teaching delivery. This does not establish a requirement for specific extensions or an extension framework.

**Strategic references:** STR-06, STR-107, STR-117, STR-120–121, STR-125, STR-160–161, STR-177–180, STR-181–186, STR-190–193.

**Interpretation reference:** SC-03.

### 3.3 Interpretation and derived invariants

Teaching is organised around Cohorts, while learning is organised around the individual student (STR-165–174, STR-176).

- Cohort Membership is student-only; teaching functions derive from Teaching Responsibility.
- At most one active membership per User and Cohort; ended memberships are not reactivated.
- Teaching Responsibility is additive for exclusively owned activities, without Session-level responsibility boundaries.
- Derived academic read access is bounded by current teaching responsibilities and the students covered; it cannot propagate through historical or other organisational associations (SC-02).
- Derived read access never independently grants creation, modification or deletion of feedback outside the applicable Teaching Responsibility (SC-02).
- Historical learning data follows the individual User but preserves original context. Retention and deletion limits apply.
- Direct conflicting academic functions are prohibited; indirect privileged read access in one's own student context is restricted.
- Administrative Authority and external content development do not independently grant academic access.
- Content authoring, revision, repository management and improvement workflows are external to the core; future compliant extensions are permitted but not committed (SC-03). Operational adaptation under STR-110 remains permitted.
- Technology education is an initial validation focus, not a core domain restriction (STR-178); extension contracts evolve incrementally (STR-180).

### 3.4 Access summary

This table summarises access bases, not an exhaustive authorisation specification. A dash means no access granted by that function alone. Privacy, legitimate purpose, retention, disclosure and conflict constraints always apply.

| Access or action | Student | Activity Teacher | Course Run Teacher | Administrator |
|---|---|---|---|---|
| Relevant published content | Yes | Yes | Yes | — |
| Own individual learning data | Yes | — | — | — |
| Learning data within teaching responsibility | — | Yes | Yes | — |
| Current students' individual learning history | — | — | Yes | — |
| Cross-course academic reading | — | — | Yes | — |
| Evaluation and feedback within responsibility | — | Yes | Yes | — |
| Teaching plan management | — | — | Yes | — |
| Activity responsibility delegation | — | — | Yes | — |
| Organisational administration | — | — | — | Yes |

### 3.5 Deferred modelling premise: feedback recipients

Group feedback concerns the shared work and is given to the group as a whole; the relevant participants receive the same feedback. Feedback directed to an individual concerning group work belongs to that individual and forms part of their individual learning history. Detailed recipient relationships, historical group access and shared artefacts remain for DM-06 and DM-08 (STR-90, STR-148).


## 4. Open questions

Open questions are not accepted capabilities. Partially resolved entries preserve the accepted principles and track remaining details. SR-OQ identifiers are source references, not separate entries.

| ID | Question | Target block |
|---|---|---|
| OQ-01 | Should learning activities be classified by initiator and teacher participation? | DM-05 |
| OQ-02 | Should activities have an expected workload? | DM-05 |
| OQ-03 | Should Stak communicate aggregate expected study intensity? | DM-04 / DM-05 |
| OQ-04 | Should student-initiated activities be represented in Stak? | DM-05 |
| OQ-05 | Partially resolved by DM-02. Remaining: access after membership or responsibility changes, unfinished feedback, import reconciliation, corrections and overlapping membership details. (SR-OQ-01) | DM-02 / DM-11 |
| OQ-06 | Where are Course metadata maintained, and how are Courses related to external content sources, repository references and revisions? (SR-OQ-03) | DM-03 |
| OQ-07 | How may Sessions be reordered, split or merged, including movement of published content and preservation of traceability? | DM-04 |
| OQ-08 | Can publication and deadlines differ by Cohort within a shared Course Run? | DM-04 |
| OQ-09 | How are interdisciplinary activities related to Course Runs, and how are cross-course Session associations handled if needed? | DM-05 |
| OQ-10 | Can groups span Cohorts within a shared Course Run? How are historical group submissions access and splits/merges handled? (SR-OQ-07) | DM-06 / DM-07 / DM-11 |
| OQ-11 | Can formative results be analysed separately by Cohort and jointly within a shared Course Run? | DM-09 |
| OQ-12 | Partially resolved by DM-02.5.4. What transitions are allowed for Course Runs, including reopening and adding/removing Cohorts while preserving cardinality and historical access? (SR-OQ-01) | DM-11 / DM-02 |
| OQ-13 | How are attempts and deadlines handled after validation rejection, infrastructure failure or group changes? | DM-07 / DM-11 |
| OQ-14 | How are traceability, historical access and longitudinal learning data reconciled with retention and deletion? (SR-OQ-10) | DM-11 |
| OQ-15 | Partially resolved by DM-02.1 and DM-02.5.3. How is identity continuity maintained across organisational changes, including identity linking, conflicts and residual historical access questions? (SR-OQ-02) | DM-02 / DM-11 |
| OQ-16 | How are source provenance and authorship metadata represented independently of Stak User identities? (SR-OQ-04) | DM-03 |
| OQ-17 | How are content processing changes reconciled with immutable publication and source traceability? (SR-OQ-05) | DM-03 / DM-04 |
| OQ-18 | How is authoritative source content distinguished from configurable operational delivery? (SR-OQ-06) | DM-04 / DM-05 |
| OQ-19 | How are discipline-specific submission, validation and evaluation mechanisms represented without restricting the core learning workflow? (SR-OQ-08) | DM-07 / DM-08 |
| OQ-20 | How are teaching observations and Course Run exports validated and reviewed for privacy compliance? (SR-OQ-09) | DM-10 / DM-11 |

## 5. Modelling work plan

The following is a working sequence, not a release roadmap or a commitment to particular entities.

| Block | Area | Status |
|---|---|---|
| DM-01 | Teaching organisation | Accepted |
| DM-02 | Identity and responsibility | Decisions accepted; collective review pending |
| DM-03 | Content and versioning | Next after collective review |
| DM-04 | Teaching planning and publication | Pending |
| DM-05 | Learning activities | Pending |
| DM-06 | Groups | Pending |
| DM-07 | Submissions | Pending |
| DM-08 | Evaluation and feedback | Pending |
| DM-09 | Formative assessments | Pending |
| DM-10 | Continuous teaching improvement | Pending |
| DM-11 | Cross-cutting domain rules | Pending |
| DM-12 | Consolidation | Pending |

## 6. Revision history and evidence

- `0.1.0-draft.1` (2026-12-09): initial working document consolidating five explicitly accepted DM-01 decisions and deferred questions from the domain modelling conversation. The guiding design principle and incremental documentation approach were accepted during consolidation. No new binding domain decisions introduced by editing.
- Strategic baseline approval is documented in the project reference files. Repository publication was reported by the product owner; repository accessibility was checked in conversation, but file-level synchronisation was not independently verified. This draft does not claim repository changes or implementation progress.

- `0.1.0-draft.2` (2026-12-09): Review 1 approved DM-01.2 correction; Review 2 approved revisions to DM-02.1–3 and DM-02.5.2, DM-02.7 and the open-question consolidation. All other accepted decision texts are preserved. Strategic references updated to active decisions. Review 3 (collective document approval) remains pending.
- The product owner reported collective approval and Git publication of strategic baseline 0.2.0. Both the reference files and Git reads available during resumption still showed 0.2.0-rc.1; final document equivalence and publication could not be independently verified. No changes were made to strategic documents or Git.

### 6.1 Superseded domain decision history

The following records preserve the substance of the superseded formulations; the full prior DM-01 text remains in draft.1 and full DM-02 proposals and approvals in the domain modelling conversation. Historical rules below are not active requirements.

| Decision | Historical formulation and reason for revision |
|---|---|
| DM-01.2 | Previously defined a Cohort as an organisational grouping of students and teachers. Replaced with student-only grouping under STR-165–166 (Review 1). Remaining lifecycle text unchanged. |
| DM-02.1 | Previously described Student and Teacher as contextual academic roles; now functions explicitly derived from Membership and Responsibility. |
| DM-02.2 | Previously allowed exactly one academic role (Student or Teacher) per membership and prohibited simultaneous Student/Teacher participation within a Course Run, including through different Cohorts. Teacher membership and the role attribute superseded; conflict restriction preserved through Teaching Responsibility. |
| DM-02.3 | Previously recorded a continuous membership period in a specific academic role; role changes ended the old membership and created a new one. Role-change rule superseded; other lifecycle rules retained. |
| DM-02.5.2 | Previously described published materials, submissions, feedback and formative results within Cohort scope; revised to explicitly include individual history under DM-02.5.3 and SC-02, without transitive or feedback write access. |
| DM-02.7 | Earlier external-only proposal was paused, never accepted; revised to distinguish the core product from optional extensions under SC-03. |
