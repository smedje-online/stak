# Stak — Project Status

**Version:** `0.2.1`\
**Date:** 2026-12-23\
**Status:** Maintenance revision collectively approved on 2026-12-23.

## Current phase

Domain modelling: DM-01 through DM-04 are complete and collectively approved. DM-05 — Learning Activities is next. FIND-02 closed on 2026-12-23 following independent review and collective approval of documentation revision `0.2.1`. Strategic baseline `0.2.0` remains authoritative.

## Completed work

SR-01, SR-02 and SR-03.1–03.5 approved. STR-165–193 individually accepted; eight supersessions and two interpretation notes approved. Approved register: 193 IDs, 181 Accepted, 11 Superseded, 1 Rejected. No implementation or release scope approved. The strategic document version is not a software release version. RC-01–06 approved without objections and addressed in rc.2.

- SR-04.4: the product owner collectively approved strategic baseline `0.2.0` on 2026-12-09, superseding `0.1.0`.
- Domain model `0.1.0-draft.4`: published in `1b283ecbbda5a5f9d5a81834d11e56cde1c2b36d` following collective approval through DM-04.
- FIND-01: completed in `2f3ae729ac332cdfb40b26ed6bcbbfaf9be9e658`. All five strategic documents published in Git matched the approved `0.2.0` archive byte for byte.

## Development phase overview

| Phase | State |
|---|---|
| Vision and strategy | Baseline 0.2.0 approved and published; documentation revision 0.2.1 collectively approved. |
| Domain modelling | DM-01 through DM-04 collectively approved; DM-05 next. |
| Architecture and technical decisions | Pending. |
| Governance | Licence, hosting, data protection responsibilities, lawful processing, retention and required assessments remain open. |
| Roadmap and backlog | Pending. |
| LMS implementation and releases | Pending; no implementation authorised. |

The legacy CLI bundler is a separate product direction. Preserve its reviewed 0.1.0 history and documentation; its final Inator name and repository transition remain open. The old TypeScript/Bun stack and Build Planner roadmap do not apply automatically to the LMS. Legacy repository and release state have not been independently verified in this status update.

## Domain handover

Use the domain model’s [Open questions register](STAK_DOMAIN_MODEL.md#6-open-questions) for the current disposition of SR-OQ-01 through SR-OQ-10 and the [modelling work plan](STAK_DOMAIN_MODEL.md#7-modelling-work-plan) for sequencing.

Identity protocols, content contracts, import/export formats, execution isolation, storage, backup and deletion, deployment and stack remain for architecture work. First usable release scope and validation remain open. Use synthetic data until privacy, security and governance prerequisites for real student data are resolved.

## Next actions

External ChatGPT project reference synchronisation remains pending for documentation revision `0.2.1`. Continue domain modelling with DM-05 — Learning Activities.

## Status maintenance

Update this document at meaningful phase or iteration boundaries, and whenever a blocker or next action changes materially. Keep it short: current phase, completed work, evidence, unresolved issues and next action. Record detailed decisions in their authoritative documents rather than duplicating them here. Distinguish reported implementation results from independently verified evidence. Keep version and repository references current when available.

## Revision history

- 0.1.0: collectively approved 2026-12-09; preserved in original archive.
  The product owner confirmed unchanged Git publication of 0.1.0; no independent Git comparison was performed.
- 0.2.0-rc.1: candidate following strategic revision; no repository changes performed.

- `0.2.0-rc.2` (2026-12-09): approved SR-04.3 findings incorporated; collective baseline approval pending.

- `0.2.0` (2026-12-09): collective approval granted by the product owner in SR-04.4; no substantive changes from rc.2. Git publication and project reference synchronisation pending.

- `0.2.1` (2026-12-23): independent review passed without blocking findings. The product owner granted collective approval, closing FIND-02. Records domain approval through DM-04 and FIND-01 publication evidence. The domain register now holds the SR-OQ handover references.
