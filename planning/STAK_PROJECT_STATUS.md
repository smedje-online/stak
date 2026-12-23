# Stak — Project Status

**Version:** `0.2.0`  
**Date:** 2026-12-09  
**Status:** Approved — collective approval granted 2026-12-09

## Current phase

SR-04.4 collective approval granted on 2026-12-09. Baseline 0.2.0 supersedes 0.1.0. Git publication and project reference synchronisation of 0.2.0 remain pending. Product owner confirmed unchanged Git publication of 0.1.0; no independent Git comparison performed.

## Completed work

SR-01, SR-02 and SR-03.1–03.5 approved. STR-165–193 individually accepted; eight supersessions and two interpretation notes approved. Approved register: 193 IDs, 181 Accepted, 11 Superseded, 1 Rejected. No implementation or release scope approved. The strategic document version is not a software release version. RC-01–06 approved without objections and addressed in rc.2.

## Development phase overview

| Phase | State |
|---|---|
| Vision and strategy | Baseline 0.2.0 collectively approved; publication pending. |
| Domain modelling | Paused at DM-02.7. |
| Architecture and technical decisions | Pending. |
| Roadmap and backlog | Pending. |
| LMS implementation and releases | No verified baseline. |

The legacy CLI bundler is a separate product direction. Preserve its reviewed 0.1.0 history and documentation; its final Inator name and repository transition remain open. The old TypeScript/Bun stack and Build Planner roadmap do not apply automatically to the LMS. Legacy repository and release state have not been independently verified in this status update.

## Domain handover

DM-02.7 remains paused. After collective approval and publication, correct DM-01.2 (student-only Cohorts), resume DM-02.7 (external content development responsibility) and consolidate DM-02. Transfer the following temporary questions into the existing domain register, avoiding duplicates:

| ID | Question | Destination |
|---|---|---|
| SR-OQ-01 | Access after membership or responsibility changes | DM-02 |
| SR-OQ-02 | Identity continuity across organisational changes | DM-02 / DM-11 |
| SR-OQ-03 | Repository references and Course relationships | DM-03 |
| SR-OQ-04 | Content provenance and authorship metadata | DM-03 |
| SR-OQ-05 | Immutable publication and processing changes | DM-03 / DM-04 |
| SR-OQ-06 | Content versus configurable Delivery | DM-04 / DM-05 |
| SR-OQ-07 | Historical group submissions access | DM-06 / DM-07 / DM-11 |
| SR-OQ-08 | Discipline-specific submission and evaluation mechanisms | DM-07 / DM-08 |
| SR-OQ-09 | Privacy validation of teaching observations | DM-10 / DM-11 |
| SR-OQ-10 | Retention and deletion of longitudinal learning data | DM-11 |

Existing deferred questions remain open: interdisciplinary relationships, group splits/merges, attempt accounting and deadlines after rejection or infrastructure failure; identity protocols, content contracts, import/export formats, execution isolation, storage, backup/deletion, deployment and stack; licence, hosting, legacy repository separation, controller/processor responsibilities, lawful processing, retention and required assessments; first usable release scope and validation. Use synthetic data until privacy, security and governance prerequisites for real student data are resolved.

## Next actions

Publish the approved baseline in Git and synchronise project references. Then resume domain modelling. No implementation authorised.

## Status maintenance

Update this document at meaningful phase or iteration boundaries, and whenever a blocker or next action changes materially. Keep it short: current phase, completed work, evidence, unresolved issues and next action. Record detailed decisions in their authoritative documents rather than duplicating them here. Distinguish reported implementation results from independently verified evidence. Keep version and repository references current when available.

## Revision history

- 0.1.0: collectively approved 2026-12-09; preserved in original archive.
- 0.2.0-rc.1: candidate following strategic revision; no repository changes performed.

- `0.2.0-rc.2` (2026-12-09): approved SR-04.3 findings incorporated; collective baseline approval pending.

- `0.2.0` (2026-12-09): collective approval granted by the product owner in SR-04.4; no substantive changes from rc.2. Git publication and project reference synchronisation pending.
