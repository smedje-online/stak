# Stak — Domain Model

**Version:** `0.1.0-draft.4`\
**Date:** 2026-12-23\
**Status:** Working draft — DM-01 and DM-02 accepted; DM-03 collectively accepted by the product owner; DM-04 collectively approved by the product owner on 2026-12-23. DM-05 is next.\
**Strategic basis:** `STAK_STRATEGIC_DECISIONS.md` 0.2.0. The product owner confirmed collective approval and publication. The approved archive and the tracked 0.2.0-rc.1 register agree on all 193 decision rows; see §8 for publication evidence and limitations.

## 1. Purpose and modelling approach

This document records accepted domain concepts, relationships, invariants and decisions, together with unresolved questions. It is not an architecture specification, database schema or release commitment. Accepted strategic decisions remain authoritative; changes require explicit approval. Examples are illustrative. Accepted blocks may be extended or explicitly revised as later modelling reveals new requirements.

Content, Delivery and Learning Data are conceptual information areas (STR-108), not prescribed bounded contexts, services or storage boundaries.

Only Accepted strategic decisions apply. The preserved DM-03 reference ranges include STR-35 (Rejected) and STR-39 (Superseded) for historical context only. STR-45–46 and STR-51 govern incremental publication and adaptation.

Guiding design principle: Stak is designed to support learning, not merely the distribution of teaching content. Domain concepts and product capabilities should be evaluated according to their contribution to meaningful learning, effective teaching and student autonomy. This is a modelling guideline consistent with the approved vision, not a new strategic requirement.

## 2. DM-01 — Teaching organisation

**Status:** Accepted and consolidated on 2026-12-09.

### 2.1 Ubiquitous language

| Concept | Definition | Information area |
|---|---|---|
| Course | A reusable academic teaching unit with a stable identity independent of individual Course Runs and content revisions. | Content (provisional placement) |
| Cohort | An organisational grouping of students with an independent identity and lifecycle. | Delivery |
| Course Run | A concrete delivery of exactly one Course to one or more Cohorts. | Delivery |
| Session | A named, academically and pedagogically coherent unit of teaching and learning that contributes to progression within one Course Run. | Delivery |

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

**Status:** Accepted (revised during DM-04; previous formulation in §8.1).

A Session represents a named, academically and pedagogically coherent unit of teaching and learning within a concrete Course Run.

A Session provides a meaningful structure for related teaching materials and learning activities and contributes to the academic progression of the Course Run.

A Session has a stable identity and belongs to exactly one Course Run.

A Session may correspond to a scheduled teaching event in an external scheduling system but is not defined by its date, time or duration.

A Session may encompass preparatory activities, teacher-led instruction, independent student work and other related study activities.

Sessions may originate from the recommended teaching plan or be created and adapted during teaching delivery without modifying the underlying source content.

Sessions are not restricted to teacher-led instruction or contact hours.

Session membership is not mandatory for teaching materials or learning activities.

A Session does not constitute a publication, versioning or access control boundary.

Sessions constitute the primary pedagogical organisational structure of a Course Run, without requiring all teaching materials and learning activities to belong to a Session.

**Strategic references:** STR-186, STR-46, STR-50, STR-51, STR-54, STR-109, STR-110, STR-114, STR-126.

The [Danish Study Activity Model](https://danskeprofessionshøjskoler.dk/studieaktivitetsmodel-2/) provides pedagogical inspiration. Its categories are not mandatory domain concepts. Classification and expected effort remain for DM-05. Scheduling is external; activity deadlines remain relevant under STR-136. See DM-03.3 for Content Revision and DM-04.1 for Session Definition.

### 2.4 Derived invariants and constraints

- Every Course Run has exactly one Course and at least one Cohort.
- Courses and Cohorts may exist without Course Runs.
- Every Session belongs to exactly one Course Run; Course Runs need not contain Sessions.
- Content revision does not inherently change Course identity.
- Course Run state is not automatically determined by calendar dates.
- Completing a Course Run does not automatically terminate Cohorts, withdraw content or delete learning data.
- Sessions provide the primary pedagogical structure independently of scheduling. Materials and activities may remain outside Sessions. Sessions do not define publication, versioning or access boundaries.
- Operational adaptation must not overwrite immutable published content or modify the underlying source content.

## 3. DM-02 — Identity and responsibility

**Status:** Accepted; collective Review 3 of draft.2 approved by the product owner.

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


## 4. DM-03 — Content and versioning

**Status:** Collectively accepted by the product owner.

### 4.1 Ubiquitous language

| Concept | Meaning |
|---|---|
| Content Source | A registered Git source of teaching content. |
| Content Item | An identifiable, academically meaningful unit of reusable teaching content. |
| Content Revision | A specific immutable state of a Content Item. |
| Imported Content Snapshot | The preserved copy of a specific content revision. |
| Content Provenance | Information about content origin and authoritative source basis. |
| Content Import | A controlled operation retrieving and identifying content. |
| Content Validation | Checking content against applicable requirements. |
| Content Processor | A capability for processing or presenting content. |
| Content Representation | A derived usable form of content. |
| Integration Metadata | Separate, version-controlled metadata enabling Stak to understand teaching content. |

These concepts do not necessarily represent independent entities. Content as Code, Content and Presentation Separation, and Content and Integration Separation guide the model.

### 4.2 Relationships

```mermaid
erDiagram
    COURSE }o--o{ CONTENT_SOURCE : uses
    CONTENT_ITEM ||--o{ CONTENT_REVISION : has
```

| Relationship | Cardinality |
|---|---|
| Course to Content Source | Zero or more in both directions. |
| Content Item to Content Revision | A Content Item has zero or more revisions; each revision belongs to exactly one item. |

Content Items may be reused across Courses. Revisions may have multiple source references. Full cardinalities for these relationships, snapshots, provenance, processors and representations remain open. No storage or service architecture is implied.

For example, `course-materials.git/programming` may contain lectures for Programming while `programming.git` supplies its code examples; the former repository may also contain material for other Courses.

```mermaid
flowchart TD
    G[Authoritative Git source] --> I[Import and validation]
    I --> C[Content Item and Revision]
    C --> S[Imported Content Snapshot]
    C --- P[Content Provenance]
    S --> D[Teaching delivery]
    D --> R[Selected processor and derived representation]
```

Publication and processor selection belong to Delivery (DM-04.4–6 and DM-04.8). The diagram illustrates one possible use; content may also be presented in its original format.

### 4.3 Accepted domain decisions

#### DM-03.1 — Content Source

**Status:** Accepted.

A Content Source represents a registered Git source from which Stak can import version-controlled teaching content.

A Content Source has a stable domain identity independent of its hosting provider and current repository location.

A Course may be associated with zero or more Content Sources.

A Content Source may be associated with zero or more Courses.

Repository organisation and academic Course organisation are independent concerns.

Association with a Content Source does not inherently establish ownership of its content, repository permissions or academic access rights.

Changes to a Content Source's location or availability do not inherently change Course identity, previously imported content or published content.

Source traceability must be preserved across changes to Content Source references, subject to applicable retention and deletion policies.

Content Source does not represent a repository management or content development responsibility within the Stak core product.

**Strategic references:** STR-06, STR-14, STR-33–36, STR-43–44, STR-107, STR-125, STR-181–186, STR-190–192.

**Domain references:** DM-01.3, DM-02.7.

#### DM-03.2 — Content identity and granularity

**Status:** Accepted.

A Content Item represents an identifiable and academically meaningful unit of reusable teaching content.

A Content Item has a stable domain identity independent of its file names, repository paths, content revisions and use within Courses.

A Content Item may be represented by one or more source files and associated resources.

A source file does not necessarily constitute an independently identifiable Content Item.

A Content Item may be reused across multiple Courses without requiring duplication of its underlying source content.

Independent adaptation of reused content may establish a new Content Item identity.

Changes to the technical organisation of source content do not inherently establish a new Content Item identity.

Content identification and granularity are governed by documented content specifications rather than assumptions about repository or file structure.

**Strategic references:** STR-06, STR-14, STR-33–34, STR-43, STR-51, STR-105–107, STR-163–164, STR-178, STR-181, STR-185, STR-187.

**Domain references:** DM-01.3, DM-03.1.

#### DM-03.3 — Content Revision

**Status:** Accepted.

A Content Revision represents a specific state of a Content Item, including its constituent source content, associated resources and applicable definitions.

Each Content Revision belongs to exactly one Content Item.

A Content Item may have zero or more Content Revisions.

Content Revision identity is distinct from Content Item identity and Git commit identity.

Changes to a Git repository that do not affect a Content Item do not inherently establish a new Content Revision of that item.

Changes to the constituent content, resources or definitions of a Content Item establish a distinct Content Revision when the changed content is registered in Stak.

Content Revisions are immutable. Subsequent content changes establish new revisions rather than modifying existing revisions.

Content Revisions preserve traceability to their authoritative source revisions.

The creation or import of a new Content Revision does not inherently change previously imported or published content.

Content Revision immutability does not establish a requirement for indefinite retention.

**Strategic references:** STR-37–38, STR-43–44, STR-49, STR-51, STR-67, STR-122, STR-133–135, STR-156, STR-181–185, STR-187.

**Domain references:** DM-01.3, DM-03.1, DM-03.2.

#### DM-03.4 — Imported Content Snapshot

**Status:** Accepted.

An Imported Content Snapshot represents a preserved copy of the authoritative source content constituting a specific Content Revision.

A snapshot includes the constituent source content, resources and definitions required to preserve that revision's academic meaning and support its intended use.

A snapshot does not require preservation of the complete source repository or its Git history.

Imported Content Snapshots are immutable.

Changes to the authoritative source content do not modify existing snapshots.

Snapshots preserve source traceability independently of the continued availability of the authoritative source repository.

Snapshots may be reused across Courses and Course Runs without requiring independent copies for each teaching context.

Snapshot reuse does not establish publication or academic access rights.

Imported source content is conceptually distinct from representations generated through content processing.

Snapshot availability remains subject to applicable access, licensing, withdrawal, security, privacy, retention and deletion requirements.

Snapshot preservation does not transfer content authority from Git to Stak.

**Strategic references:** STR-06, STR-35 (historical rejected requirement), STR-37–44, STR-107, STR-133–135, STR-181–188.

**Domain references:** DM-03.1–3.

#### DM-03.5 — Content provenance and authorship

**Status:** Accepted.

Content Provenance describes the origin and authoritative source basis of teaching content.

Content Revisions and Imported Content Snapshots preserve traceability to the relevant Content Sources, source commits and source resource locations.

A Content Revision may be associated with multiple source references when identical content is obtained from different source revisions.

Historical source references are preserved independently of subsequent changes to repository locations.

Stak preserves relevant declared authorship, attribution, licensing and origin metadata where available.

Authorship metadata is distinct from Git commit authorship, Teaching Responsibility and Content Development Responsibility.

Authorship and attribution metadata do not require corresponding Stak User identities.

Independently adapted Content Items may preserve declared information about their original content without establishing an ongoing dependency or fork relationship.

Content Provenance does not establish ownership, academic access rights or repository permissions.

Stak does not require an internal author registry, automated licence compatibility analysis or management of intellectual property rights as part of the core domain.

Provenance and attribution information remain subject to applicable privacy, licensing, retention and deletion requirements.

**Strategic references:** STR-13, STR-33–35 (STR-35 historical rejected requirement), STR-43–44, STR-107, STR-122, STR-181–185, STR-187, STR-190–192.

**Domain references:** DM-02.7, DM-03.1–4.

#### DM-03.6 — Content import and validation

**Status:** Accepted.

Content Import represents a controlled operation through which Stak obtains and identifies version-controlled teaching content from registered Content Sources.

A Content Import may encompass one or more Content Items.

Content identification and import are governed by openly documented and versioned content specifications and import contracts.

Content Import, Content Validation, Content Processing and Publication represent distinct conceptual responsibilities.

Imported content is validated against applicable structural, referential, compatibility, metadata and security requirements.

Validation produces actionable diagnostics and distinguishes blocking errors from non-blocking warnings.

Content that fails mandatory publication requirements must not be published until those requirements are satisfied.

Validation success does not establish academic correctness or pedagogical quality.

A Content Import may produce different results for individual Content Items. Failure affecting one item does not inherently prevent successful import of other independent items.

Content dependencies must remain consistent.

Failed import operations must not modify existing Content Revisions, Imported Content Snapshots or Publications.

Reimporting unchanged content does not inherently establish a new Content Revision.

Content Import does not automatically publish teaching content.

Users with appropriate Teaching Responsibility must be able to inspect imported content before publication.

**Strategic references:** STR-37–44, STR-125, STR-133–135, STR-162–164, STR-181–189.

**Domain references:** DM-03.1–5.

#### DM-03.7 — Content processing and representation

**Status:** Accepted (revised proposal).

Teaching content and its presentation are conceptually independent.

A Content Processor represents a capability for transforming or presenting a supported Content Revision in a usable form.

Multiple Content Processors may support the same source content.

A Content Representation is a derived usable form of a Content Revision and does not inherently require an independent persistent identity, version history or permanent storage.

Content may also be presented directly in its original format without transformation.

Users with appropriate Teaching Responsibility may select applicable Content Processors within their teaching context.

Content Processor selection constitutes a delivery configuration rather than a modification of authoritative source content.

Content Processing must preserve academic meaning, source traceability, content portability and applicable access restrictions.

Changes to presentation or processing mechanisms do not inherently establish new Content Revisions or Publications, provided that published academic content and access restrictions remain unchanged.

Content Representations may be generated or regenerated as needed. Permanent preservation of every generated representation is not required.

Content Processing supports incremental extension to accommodate additional formats and educational needs.

Content Processing does not modify authoritative source content or independently establish publication or academic access rights.

**Strategic references:** STR-06–07, STR-37–44, STR-107–108, STR-110, STR-133–135, STR-177–180, STR-181–189.

**Domain references:** DM-03.2–6.

#### DM-03.8 — Content portability and independence

**Status:** Accepted (revised proposal).

Teaching content remains independently usable outside Stak.

Stak-specific integration metadata must be maintained separately from the underlying teaching materials.

Stak-specific metadata is version-controlled in Git alongside the teaching content it describes, in accordance with the Content as Code principle.

Stak defines a standardised, openly documented and versioned metadata specification and import contract.

Stak does not require support for alternative or competing representations of its integration metadata.

The integration contract must accommodate different repository structures and established content production workflows without requiring unnecessary modifications to teaching materials.

Content Processing must preserve the academic meaning and portability of authoritative source content.

The use of teaching content in Stak does not require exclusive ownership of its source repository or modification of the underlying teaching materials.

Stak and other content production, processing and presentation tools may operate independently on compatible teaching content.

Content portability does not imply that Delivery or Learning Data functionality must be independently reproducible outside Stak.

The continued availability of imported and published content does not depend on continued source repository availability, subject to applicable access, licensing, withdrawal, retention and deletion requirements.

**Strategic references:** STR-04, STR-06–07, STR-33–36, STR-43–44, STR-107–108, STR-125, STR-163–164, STR-177–187.

**Domain references:** DM-01.3, DM-02.7, DM-03.1–7.

### 4.4 Derived invariants

| ID | Invariant |
|---|---|
| INV-03.01 | Course identity is independent of repository organisation. |
| INV-03.02 | Content Item identity is independent of file names, paths and revisions. |
| INV-03.03 | Every Content Revision belongs to exactly one Content Item. |
| INV-03.04 | Unrelated repository changes do not inherently establish new Content Revisions. |
| INV-03.05 | Content Revisions and Imported Content Snapshots are immutable. |
| INV-03.06 | Import does not automatically establish publication or academic access. |
| INV-03.07 | Content that fails mandatory publication requirements cannot be published. |
| INV-03.08 | Failed imports do not modify existing revisions, snapshots or publications. |
| INV-03.09 | Content processing must preserve academic meaning and applicable access restrictions. |
| INV-03.10 | Presentation changes do not inherently establish new Content Revisions. |
| INV-03.11 | Stak-specific integration metadata is separate from teaching materials and version-controlled in Git. |
| INV-03.12 | Imported and published content remains independent of continued source availability, subject to applicable restrictions. |
| INV-03.13 | Content authority remains with Git. |

### 4.5 Consolidation notes and deferred boundaries

- Academic definitions (including evaluation criteria and test definitions) form part of content revision identity. Descriptive or technical metadata changes do not necessarily do so. Detailed identity and comparison rules remain open.
- Multiple import source references may describe identical content. DM-04.4 requires traceability to the actual source basis used for publication (OQ-17).
- Processors must not expose restricted resources, such as unpublished solutions or hidden test definitions (DM-04.8). Detailed resource visibility remains for the relevant activity and evaluation blocks.
- DM-04.8 covers processor selection and simultaneous representations. Any exceptional need to retain generated artefacts remains open. Presentation changes are allowed only while academic content and applicable access restrictions remain unchanged. A processor defect that changes academic meaning is not a legitimate revision.
- `stak.yaml` is an illustrative preferred starting point, not an accepted file name, format, schema or file-count requirement. The separate metadata rule applies to Stak integration metadata, not metadata belonging to other tools.
- Import contracts, credentials, storage, hashing, caching, dependency resolution, execution isolation, and extension mechanisms remain technical or later domain questions. No particular processor, format or integration with other Smedje tools is required.
- Provenance is descriptive, not a guarantee of ownership, permission or licence compatibility. Missing licensing metadata does not imply free use.

## 5. DM-04 — Teaching planning and publication

**Status:** Independent review passed without blocking findings. The product owner collectively approved DM-04 on 2026-12-23.

### 5.1 Ubiquitous language

| Concept | Meaning | Information area |
|---|---|---|
| Recommended Teaching Plan | Reusable pedagogical guidance maintained in Git. | Content |
| Session Definition | Recommended pedagogical organisation of a unit of teaching and learning. | Content |
| Operational Teaching Plan | The independent teaching plan for a concrete Course Run. | Delivery |
| Session | A concrete unit of teaching and learning within the Course Run (DM-01.5). | Delivery |
| Operational content selection | The materials and activities chosen for a Course Run, including exclusions and supplements. | Delivery |
| Publication | The explicit publication of one immutable Content Revision within one Course Run. | Delivery |
| Supplemental content | Use of additional Content Items or Content Revisions beyond the Recommended Teaching Plan. | Delivery |
| Content Processor configuration | The selection of processors for presenting teaching content in a Course Run. | Delivery |

### 5.2 Relationships

```mermaid
erDiagram
    COURSE_RUN ||--|| OPERATIONAL_TEACHING_PLAN : maintains
    OPERATIONAL_TEACHING_PLAN ||--o{ SESSION : organises
    SESSION_DEFINITION |o--o{ SESSION : guides
    COURSE_RUN ||--o{ PUBLICATION : contains
    CONTENT_REVISION ||--o{ PUBLICATION : published_as
```

| Relationship | Cardinality |
|---|---|
| Course Run to Operational Teaching Plan | Each Course Run maintains exactly one plan of its own. |
| Operational Teaching Plan to Session | A plan organises zero or more Sessions of its Course Run. Each Session belongs to exactly one Course Run (DM-01.5). |
| Session to Session Definition | A Session has zero or one originating Session Definition. A Session Definition may give rise to zero or more Sessions. |
| Course Run to Publication | A Course Run has zero or more Publications. Each Publication belongs to exactly one Course Run. |
| Content Revision to Publication | A Content Revision may be referenced by zero or more Publications. Each Publication references exactly one Content Revision. |

These are conceptual relationships. The concepts do not necessarily require independent persistent entities.

### 5.3 Accepted domain decisions

#### DM-04.1 — Recommended and Operational Teaching Plans

**Status:** Accepted.

The Recommended Teaching Plan represents reusable pedagogical guidance maintained as version-controlled content in Git. A Session Definition describes recommended pedagogical organisation within Content. A Session represents concrete pedagogical organisation within Delivery.

Each Course Run maintains exactly one independent Operational Teaching Plan as part of Delivery. It may originate from a Recommended Teaching Plan or be established independently. It preserves traceability to its source basis where applicable. Independent plans do not require duplication of the underlying teaching content.

Teachers with appropriate Teaching Responsibility may adapt the Operational Teaching Plan without modifying authoritative source content. Changes to the Recommended Teaching Plan do not automatically modify existing Operational Teaching Plans. Teaching planning does not inherently establish publication or academic access rights.

**Strategic references:** STR-14, STR-46, STR-50, STR-108–110, STR-114, STR-135, STR-181, STR-186.

**Domain references:** DM-01.1, DM-01.3, DM-01.5, DM-02.4, DM-03.4.

#### DM-04.2 — Course Content Selection

**Status:** Accepted.

Version-controlled Integration Metadata in Git defines the recommended content composition of a Course. A Course may reference Content Items from multiple Content Sources. A Content Item may be associated with multiple Courses.

The recommended composition is independent of individual Course Runs and does not inherently bind a Course to specific Content Revisions. A Course and a Recommended Teaching Plan primarily reference Content Items. Operational content selection may identify particular Content Revisions. Publication always identifies an immutable revision.

Teachers with appropriate Teaching Responsibility may select, exclude and supplement teaching content within a concrete Course Run, subject to applicable access rights. They may adapt the selection independently of previously published content. Selection leaves the authoritative Course definition unchanged and does not inherently establish publication or academic access rights.

**Strategic references:** STR-06, STR-14, STR-29, STR-107, STR-110, STR-134–135, STR-181, STR-185.

**Domain references:** DM-01.3, DM-02.4, DM-03.1–3, DM-03.8, DM-04.1, DM-04.4.

#### DM-04.3 — Session Organisation and Adaptation

**Status:** Accepted.

Sessions provide an adaptable pedagogical organisation for a Course Run, independent of external scheduling systems. A Session retains its identity independently of its position, title, teaching materials and learning activities.

Teachers with appropriate Teaching Responsibility may create, rename, reorder, reorganise and remove Sessions within the Operational Teaching Plan. Materials and activities may be reassigned between Sessions independently of their publication state.

Organisational changes do not inherently establish new Content Revisions or Publications. They must preserve existing academic content, access rights, submission relationships and feedback. Reorganising or removing Sessions must preserve relevant historical context and traceability. Removing a Session does not inherently withdraw published content or delete associated Learning Data.

**Strategic references:** STR-46, STR-50–51, STR-54, STR-110, STR-133, STR-135, STR-171.

**Domain references:** DM-01.5, DM-02.4, DM-02.5.3, DM-03.3, DM-04.1.

#### DM-04.4 — Publication Identity and Versioning

**Status:** Accepted.

A Publication represents the explicit publication of a specific Content Revision within a concrete Course Run. It has a stable identity independent of Session organisation and belongs to exactly one Course Run. Each Publication references exactly one Content Revision. Multiple Publications may reference the same Content Revision.

Each Publication preserves traceability to the actual authoritative Git source basis used for publication. Where several commits correspond to an identical Content Revision, the source commit used for that Publication must remain identifiable. Publication does not inherently require duplication of teaching content or Imported Content Snapshots.

Published academic content and its Content Revision reference are immutable. Corrections and other academic content changes require a new Publication, which may be associated with the Publication it supersedes. Supersession must preserve previously published content and the validity of relevant historical Learning Data. Organisational and presentation changes do not inherently establish new Publications.

**Strategic references:** STR-37–38, STR-43–45, STR-49, STR-51, STR-133, STR-135, STR-171, STR-184, STR-187.

**Domain references:** DM-01.5, DM-03.3–5, DM-03.7, DM-04.2–3.

#### DM-04.5 — Publication Lifecycle

**Status:** Accepted.

Publication requires an explicit decision by a User with appropriate Teaching Responsibility. A Publication is established only when all applicable mandatory publication requirements are satisfied. Individual and bulk publication establish independent Publications for individual materials and activities. Unpublished material exists independently of a Publication.

| State | Meaning |
|---|---|
| Published | The Content Revision has been published for the Course Run, subject to applicable restrictions. |
| Withdrawn | The Publication has been withdrawn. Its identity and relevant historical relationships are preserved, subject to retention and deletion requirements. |

A withdrawn Publication may be explicitly restored when applicable publication and access requirements are satisfied. Supersession is a relationship between Publications. Superseded Publications may remain accessible in their historical context, subject to applicable access restrictions.

Published and Withdrawn are the only lifecycle states. Draft, Superseded and Archived are excluded. The Publication lifecycle is independent of the Course Run lifecycle and Session organisation. Security, privacy, licensing and retention requirements may restrict availability or necessitate deletion.

**Strategic references:** STR-12, STR-29, STR-45, STR-51–52, STR-80, STR-133–135, STR-184, STR-188–189.

**Domain references:** DM-01.4–5, DM-02.4, DM-03.6, DM-04.3–4.

#### DM-04.6 — Publication Scope

**Status:** Accepted.

Publication scope is the Course Run. Published teaching content is available to students belonging to all participating Cohorts, subject to applicable academic access, privacy and retention rules. Student access derives from existing academic domain relationships. Adding a Cohort to a Course Run does not require republication.

Publications do not define independent Cohort-specific audiences. Supplemental content may address the pedagogical needs of individual Cohorts without restricting its availability to those Cohorts. Publication scope is independent of activity deadlines and submission policies.

**Strategic references:** STR-12, STR-31, STR-42 (interpretation in §5.5), STR-72, STR-135–136, STR-165.

**Domain references:** DM-01.1–2, DM-02.2–3, DM-02.5.4, DM-04.5, DM-04.7.

#### DM-04.7 — Supplemental Content

**Status:** Accepted.

Supplemental teaching content describes the use of additional Content Items or Content Revisions beyond the Recommended Teaching Plan. Teachers with appropriate Teaching Responsibility may incorporate these into the Operational Teaching Plan without changing the Recommended Teaching Plan.

The same content authority, import, validation, versioning and publication principles apply to supplements as to other teaching content. Supplements may be published independently of existing Publications and formal Git releases. They may address specific pedagogical needs without establishing separate Cohort-specific access restrictions.

Valuable supplements may subsequently be incorporated into recommended teaching content through external content development workflows. Supplements require neither a distinct core content type nor a parallel authoring or storage model.

**Strategic references:** STR-40–42 (interpretation of STR-42 in §5.5), STR-49, STR-110, STR-120, STR-181, STR-186, STR-188.

**Domain references:** DM-02.7, DM-03.2–3, DM-03.6, DM-04.1–2, DM-04.4–6.

#### DM-04.8 — Content Processor Configuration

**Status:** Accepted.

Content Processor configuration belongs to Delivery and is independent of authoritative teaching content. A Course Run may define default Content Processor selections for supported content formats. Teachers with appropriate Teaching Responsibility may override defaults for individual materials and Publications.

Multiple Content Representations may be available simultaneously for the same Publication. Students may choose among the representations made available to them. Teaching content may also be made available in its original format without processing.

Configuration changes do not inherently establish new Content Revisions or Publications, provided academic meaning and applicable access restrictions are preserved. Content Processing does not independently grant access to teaching content or restricted resources. Content Representations do not inherently require permanent storage or independent version histories.

**Strategic references:** STR-12, STR-31, STR-38, STR-107–108, STR-135, STR-138, STR-187.

**Domain references:** DM-02.4, DM-03.7–8, DM-04.4, DM-04.6.

#### DM-04.9 — Content Source and Import Authority

**Status:** Accepted.

Content Source registration, Content Import and Publication are distinct responsibilities. Users with Administrative Authority may register and administer shared Content Sources. Users with Teaching Responsibility for a Course Run may register and use additional Content Sources within their applicable teaching scope.

Registration does not inherently establish access rights to source repositories, imported teaching content or Learning Data. Teachers may initiate Content Imports within their applicable teaching scope, subject to authorised source access and applicable security requirements. Independent registration and import authority for teachers responsible exclusively for individual Learning Activities remains open for DM-05.

Multiple Courses and Course Runs may use the same registered Content Source without duplicating its identity. Registration and import do not inherently modify authoritative Course definitions or establish Publications. External repository permissions remain independent of Administrative Authority and Teaching Responsibility.

**Strategic references:** STR-29, STR-31, STR-125, STR-131, STR-134, STR-168, STR-185, STR-188–189, STR-192.

**Domain references:** DM-02.4, DM-02.6–7, DM-03.1, DM-03.6, DM-04.5.

### 5.4 Derived invariants

| ID | Invariant |
|---|---|
| INV-04.01 | Every Course Run has exactly one Operational Teaching Plan. |
| INV-04.02 | Changes to the Recommended Teaching Plan do not automatically modify the Operational Teaching Plan. |
| INV-04.03 | Operational planning does not modify authoritative teaching content. |
| INV-04.04 | Sessions are academically and pedagogically coherent units independent of scheduling. |
| INV-04.05 | Reorganisation must not alter existing published content or Learning Data. |
| INV-04.06 | Every Publication belongs to exactly one Course Run. |
| INV-04.07 | Every Publication references exactly one immutable Content Revision. |
| INV-04.08 | A Publication preserves traceability to its actual Git source basis. |
| INV-04.09 | Publication requires an explicit and authorised decision. |
| INV-04.10 | Corrections to published academic content require a new Publication. |
| INV-04.11 | Publication is shared by all participating Cohorts, subject to applicable access rules. |
| INV-04.12 | Supplemental content follows the same content rules as other teaching content. |
| INV-04.13 | Presentation changes must preserve published academic meaning. |
| INV-04.14 | Registration, import and publication constitute distinct responsibilities. |

### 5.5 Consolidation notes and deferred boundaries

**Product owner-approved interpretation of STR-42 (DM-04.6 and DM-04.7).** The accepted strategic text remains “Support cohort-specific supplements.”

> Cohort-specific supplements refer to teaching content addressing the pedagogical needs of a particular Cohort. Such supplements do not require Cohort-specific access restrictions within a shared Course Run.

STR-12 describes content visibility (Private or Published). DM-04.5 describes the lifecycle of an established Publication. Under STR-37 and STR-133, a correction is published as a new version through a new Publication referencing the corrected Content Revision.

The following abstractions are deliberately excluded from the current model. These choices do not preclude future product development.

| Excluded abstraction | How the current model covers the need |
|---|---|
| Publication Audience | Course Run participation and academic access rules determine availability. |
| Publication Version | A new Publication captures an academic change; supersession can link Publications. |
| Session Publication | Session organisation is independent of individual publication. |
| Course Publication | Bulk publication still establishes independent Publications within a Course Run. |
| Supplemental Content Type | The use of existing content beyond the recommended plan makes it supplemental. |
| Content Representation Version | Representations derive from a Content Revision and may be regenerated. |
| Scheduled Session | An external event may correspond to a Session without defining its identity. |

Splitting and merging Sessions require no separate core concepts. Detailed historical preservation mechanisms, Course metadata, metadata representation and revision selection mechanisms remain open. DM-05 will address remaining Content and Delivery boundaries and activity-only authority. Deadlines remain for DM-05 and DM-07. Processor contracts, formats, security mechanisms, caching and storage are outside this block.

## 6. Open questions

Open questions are not accepted capabilities. Partially resolved entries preserve the accepted principles and track remaining details. SR-OQ identifiers are source references, not separate entries.

| ID | Question | Target block |
|---|---|---|
| OQ-01 | Should learning activities be classified by initiator and teacher participation? | DM-05 |
| OQ-02 | Should activities have an expected workload? | DM-05 |
| OQ-03 | Should Stak communicate aggregate expected study intensity? | DM-05 |
| OQ-04 | Should student-initiated activities be represented in Stak? | DM-05 |
| OQ-05 | Partially resolved by DM-02. Remaining: access after membership or responsibility changes, unfinished feedback, import reconciliation, corrections and overlapping membership details. (SR-OQ-01) | DM-02 / DM-11 |
| OQ-06 | Partially resolved by DM-03.1–3, DM-03.5 and DM-04.2. Git Integration Metadata defines recommended composition. Remaining: other Course metadata and where it is maintained, concrete metadata schema and representation, and revision selection mechanisms. (SR-OQ-03) | Content specification |
| OQ-07 | Resolved at domain level by DM-04.3: Sessions may be reordered, split or merged and published materials reassigned while preserving historical context. How is that history preserved in detail? | DM-04 / Preservation mechanisms open |
| OQ-08 | Partially resolved by DM-04.6: publication covers the shared Course Run. May deadlines differ by Cohort? | DM-05 / DM-07 |
| OQ-09 | How are interdisciplinary activities related to Course Runs, and how are cross-course Session associations handled if needed? | DM-05 |
| OQ-10 | Can groups span Cohorts within a shared Course Run? How are historical group submissions access and splits/merges handled? (SR-OQ-07) | DM-06 / DM-07 / DM-11 |
| OQ-11 | Can formative results be analysed separately by Cohort and jointly within a shared Course Run? | DM-09 |
| OQ-12 | Partially resolved by DM-02.5.4. What transitions are allowed for Course Runs, including reopening and adding/removing Cohorts while preserving cardinality and historical access? (SR-OQ-01) | DM-11 / DM-02 |
| OQ-13 | How are attempts and deadlines handled after validation rejection, infrastructure failure or group changes? | DM-07 / DM-11 |
| OQ-14 | How are traceability, historical access and longitudinal learning data reconciled with retention and deletion? Includes retention and deletion of snapshots and associated provenance when no longer required. (SR-OQ-10) | DM-11 |
| OQ-15 | Partially resolved by DM-02.1 and DM-02.5.3. How is identity continuity maintained across organisational changes, including identity linking, conflicts and residual historical access questions? (SR-OQ-02) | DM-02 / DM-11 |
| OQ-16 | Resolved at domain level by DM-03.5: descriptive provenance and declared authorship independent of User identity. Concrete metadata representation remains for the content specification. (SR-OQ-04) | Content specification |
| OQ-17 | Resolved at domain level by DM-04.4 and DM-04.8: Publications preserve the actual Git source basis; processing changes must preserve academic meaning and access restrictions. (SR-OQ-05) | DM-04 |
| OQ-18 | Partially resolved by DM-03.7–8, DM-04.1–3 and DM-04.8. What remaining boundaries separate authoritative Content from configurable Delivery for Learning Activities? (SR-OQ-06) | DM-05 |
| OQ-19 | How are discipline-specific submission, validation and evaluation mechanisms represented without restricting the core learning workflow? (SR-OQ-08) | DM-07 / DM-08 |
| OQ-20 | How are teaching observations and Course Run exports validated and reviewed for privacy compliance? (SR-OQ-09) | DM-10 / DM-11 |
| OQ-21 | How are Content Item identities maintained when source content is moved, copied or independently adapted? | DM-11 / Content specification |
| OQ-22 | How are resources and dependencies across Content Sources resolved and versioned? | DM-11 / Content specification |
| OQ-23 | Partially resolved by DM-04.9. May teachers responsible exclusively for individual Learning Activities independently register Content Sources and initiate Content Imports? | DM-05 |
| OQ-24 | Resolved at domain level by DM-04.8: Course Run defaults, overrides for individual materials and Publications, and simultaneous representations with student choice. | DM-04 |
| OQ-25 | How are content processing security requirements and extension execution boundaries enforced? | Architecture / DM-11 |

## 7. Modelling work plan

The following is a working sequence, not a release roadmap or a commitment to particular entities.

| Block | Area | Status |
|---|---|---|
| DM-01 | Teaching organisation | Accepted |
| DM-02 | Identity and responsibility | Accepted |
| DM-03 | Content and versioning | Collectively accepted by the product owner |
| DM-04 | Teaching planning and publication | Collectively approved by the product owner on 2026-12-23 |
| DM-05 | Learning activities | Next modelling block |
| DM-06 | Groups | Pending |
| DM-07 | Submissions | Pending |
| DM-08 | Evaluation and feedback | Pending |
| DM-09 | Formative assessments | Pending |
| DM-10 | Continuous teaching improvement | Pending |
| DM-11 | Cross-cutting domain rules | Pending |
| DM-12 | Consolidation | Pending |

## 8. Revision history and evidence

- `0.1.0-draft.1` (2026-12-09): initial working document consolidating five explicitly accepted DM-01 decisions and deferred questions from the domain modelling conversation. The guiding design principle and incremental documentation approach were accepted during consolidation. No new binding domain decisions introduced by editing.
- Strategic baseline approval is documented in the project reference files. Repository publication was reported by the product owner; repository accessibility was checked in conversation, but file-level synchronisation was not independently verified. This draft does not claim repository changes or implementation progress.

- `0.1.0-draft.2` (2026-12-09): Review 1 approved DM-01.2 correction; Review 2 approved revisions to DM-02.1–3 and DM-02.5.2, DM-02.7 and the open-question consolidation. All other accepted decision texts are preserved. Strategic references updated to active decisions. Review 3 (collective document approval) remains pending.
- The product owner reported collective approval and Git publication of strategic baseline 0.2.0. Both the reference files and Git reads available during resumption still showed 0.2.0-rc.1; final document equivalence and publication could not be independently verified. No changes were made to strategic documents or Git.

- Review 3 of draft.2 was subsequently approved by the product owner.
- `0.1.0-draft.3` (2026-12-10): adds eight individually accepted DM-03 decisions and the approved consolidation approach. DM-01 and DM-02 decision texts remain unchanged. OQ-14 absorbs the snapshot retention question; five new entries are numbered OQ-21–25 (the provisional OQ-25 and OQ-26 become OQ-24 and OQ-25). Collective document review remains pending. No repository changes or new implementation commitments. Strategic baseline publication verification limitation from draft.2 remains.

- The product owner subsequently accepted DM-03 collectively.
- `0.1.0-draft.4` (2026-12-23): consolidates the nine accepted DM-04 decisions, fourteen invariants and approved STR-42 interpretation. Revises DM-01.5 with product owner approval, preserves its previous text below and reconciles the question register. Independent review passed without blocking findings. The product owner granted collective approval on 2026-12-23, closing DM-04. DM-05 — Learning activities is next.
- The working baseline was uncommitted draft.3; Git HEAD `33d9bd3` contained draft.2. The local `STAK_BASELINE_0.2.0-approved.zip` records collective approval on 2026-12-09 and publication pending at preparation. The product owner confirmed publication. The tracked strategic documents still identify 0.2.0-rc.1, so publication of the complete approved set could not be independently verified here.

The following non-blocking findings remain open after DM-04 closure:

- **FIND-01:** Synchronise the repository documents and project reference files with approved strategic baseline 0.2.0.
- **FIND-02:** Incorporate the approved STR-42 interpretation (§5.5) into the strategic register during its next controlled revision.

### 8.1 Superseded domain decision history

The following records preserve the substance of the superseded formulations; the full prior DM-01 text remains in draft.1 and full DM-02 proposals and approvals in the domain modelling conversation. Historical rules below are not active requirements.

| Decision | Historical formulation and reason for revision |
|---|---|
| DM-01.2 | Previously defined a Cohort as an organisational grouping of students and teachers. Replaced with student-only grouping under STR-165–166 (Review 1). Remaining lifecycle text unchanged. |
| DM-02.1 | Previously described Student and Teacher as contextual academic roles; now functions explicitly derived from Membership and Responsibility. |
| DM-02.2 | Previously allowed exactly one academic role (Student or Teacher) per membership and prohibited simultaneous Student/Teacher participation within a Course Run, including through different Cohorts. Teacher membership and the role attribute superseded; conflict restriction preserved through Teaching Responsibility. |
| DM-02.3 | Previously recorded a continuous membership period in a specific academic role; role changes ended the old membership and created a new one. Role-change rule superseded; other lifecycle rules retained. |
| DM-02.5.2 | Previously described published materials, submissions, feedback and formative results within Cohort scope; revised to explicitly include individual history under DM-02.5.3 and SC-02, without transitive or feedback write access. |
| DM-02.7 | Earlier external-only proposal was paused, never accepted; revised to distinguish the core product from optional extensions under SC-03. |
| DM-03.7 | Earlier proposal to preserve the concrete published representation was not accepted. Replaced with separation of content and presentation and regenerable representations; academic content and access restrictions remain invariant. |
| DM-03.8 | Earlier proposal for flexible metadata representations was not accepted. Replaced with separate Git-versioned Stak integration metadata and one standardised contract. |

**DM-01.5 — Session identity and organisation (superseded draft.3 formulation).** The approved revision clarifies academic coherence, progression and the relationship to external scheduling. Previous decision text:

A Session represents an organisational unit within a concrete Course Run, used to organise teaching materials and learning activities.

A Session has a stable identity and belongs to exactly one Course Run. A Course Run may contain zero or more Sessions.

Sessions represent academic and organisational structure rather than scheduled teaching events. Calendar dates and times are not part of the Session model.

Sessions may originate from the recommended teaching plan or be created and adapted during teaching delivery without modifying the underlying source content.

Sessions may organise different forms of study activity and are not restricted to teacher-led instruction or contact hours.

Session membership is not mandatory for teaching materials or learning activities.

A Session does not constitute a publication, versioning or access control boundary.
