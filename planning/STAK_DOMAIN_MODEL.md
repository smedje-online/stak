# Stak — Domain Model

**Version:** `0.1.0-draft.1`  
**Date:** 2026-12-09  
**Status:** Working draft — DM-01 accepted; remaining blocks pending  
**Strategic basis:** `STAK_STRATEGIC_DECISIONS.md` 0.1.0 (collectively approved 2026-12-09)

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
| Cohort | An organisational grouping of students and teachers with an independent identity and lifecycle. | Delivery |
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

**Status:** Accepted.

A Cohort represents an organisational grouping of students and teachers with an independent identity and lifecycle.

The lifecycle of a Cohort is independent of Courses, Course Runs, semesters and formal educational programmes.

A Cohort may persist across multiple teaching periods, and its membership may change over time.

Completion of a Course Run does not automatically terminate its associated Cohorts.

**Strategic references:** STR-17, STR-22, STR-24, STR-26, STR-126, STR-132.

#### DM-01.3 — Course identity and content independence

**Status:** Accepted.

A Course represents a reusable academic teaching unit with a stable identity independent of individual Course Runs and content revisions.

The identity of a Course is independent of the technical organisation and location of its teaching content, including repositories, repository paths and source revisions.

Changes to teaching content do not inherently create a new Course.

Operational teaching plans, publication state, deadlines and teaching responsibilities are not part of the reusable Course itself.

**Strategic references:** STR-06, STR-10, STR-14, STR-43, STR-45, STR-107, STR-114, STR-135, STR-164.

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

**Strategic references:** STR-10, STR-46, STR-50, STR-51, STR-54, STR-109, STR-110, STR-114, STR-126.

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

## 3. Open questions

All entries below are open, not accepted capabilities. OQ-01–04 retain their identifiers from the DM-01.5 discussion; subsequent identifiers are editorial tracking labels.

| ID | Question | Target block |
|---|---|---|
| OQ-01 | Should learning activities be classified by initiator and teacher participation? | DM-05 |
| OQ-02 | Should activities have an expected workload? | DM-05 |
| OQ-03 | Should Stak communicate aggregate expected study intensity? | DM-04 / DM-05 |
| OQ-04 | Should student-initiated activities be represented in Stak? | DM-05 |
| OQ-05 | How do membership history, access and teaching responsibility work across participating Cohorts, including overlapping memberships? | DM-02 |
| OQ-06 | Where are Course metadata maintained, and how are Courses related to external content sources and revisions? | DM-03 |
| OQ-07 | How may Sessions be reordered, split or merged, including movement of published content and preservation of traceability? | DM-04 |
| OQ-08 | Can publication and deadlines differ by Cohort within a shared Course Run? | DM-04 |
| OQ-09 | How are interdisciplinary activities related to Course Runs, and how are cross-course Session associations handled if needed? | DM-05 |
| OQ-10 | Can groups span Cohorts within a shared Course Run? How are historical group access and splits/merges handled? | DM-06 / DM-11 |
| OQ-11 | Can formative results be analysed separately by Cohort and jointly within a shared Course Run? | DM-09 |
| OQ-12 | What transitions are allowed for Course Runs, including reopening and adding/removing Cohorts while preserving cardinality and historical access? | DM-11 / DM-02 |
| OQ-13 | How are attempts and deadlines handled after validation rejection, infrastructure failure or group changes? | DM-07 / DM-11 |
| OQ-14 | How are traceability and historical access reconciled with retention and deletion? | DM-11 |

## 4. Modelling work plan

The following is a working sequence, not a release roadmap or a commitment to particular entities.

| Block | Area | Status |
|---|---|---|
| DM-01 | Teaching organisation | Accepted |
| DM-02 | Identity and responsibility | Next |
| DM-03 | Content and versioning | Pending |
| DM-04 | Teaching planning and publication | Pending |
| DM-05 | Learning activities | Pending |
| DM-06 | Groups | Pending |
| DM-07 | Submissions | Pending |
| DM-08 | Evaluation and feedback | Pending |
| DM-09 | Formative assessments | Pending |
| DM-10 | Continuous teaching improvement | Pending |
| DM-11 | Cross-cutting domain rules | Pending |
| DM-12 | Consolidation | Pending |

## 5. Revision history and evidence

- `0.1.0-draft.1` (2026-12-09): initial working document consolidating five explicitly accepted DM-01 decisions and deferred questions from the domain modelling conversation. The guiding design principle and incremental documentation approach were accepted during consolidation. No new binding domain decisions introduced by editing.
- Strategic baseline approval is documented in the project reference files. Repository publication was reported by the product owner; repository accessibility was checked in conversation, but file-level synchronisation was not independently verified. This draft does not claim repository changes or implementation progress.
