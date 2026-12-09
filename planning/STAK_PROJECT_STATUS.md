# Stak --- Project Status

**Version:** `0.1.0`\
**Updated:** 2026-12-09\
**Status:** Approved — collective approval 2026-12-09\
**Current phase:** Strategic phase closed; domain modelling preparation

## 1. Current position

Stak has been redefined as an independent, open-source learning platform specialised for technology education. The strategic review is complete. The Product Vision, revised Project Context and Project Status have been approved in conversation. The four-document strategic baseline was collectively approved on 2026-12-09. Git publication remains unverified.

No LMS implementation baseline, technology stack, architecture or first-release scope has been established. The strategic document version is not a software release version.

## 2. Completed work and document status

| Document | Approved version | Current approval state |
|---|---|---|
| `STAK_STRATEGIC_DECISIONS.md` | 0.1.0 | All eight review blocks completed. |
| `STAK_PRODUCT_VISION.md` | 0.1.0 | Individually approved without changes. |
| `STAK_PROJECT_CONTEXT.md` | 0.1.0 | Individually approved after tool-independence revision. |
| `STAK_PROJECT_STATUS.md` | 0.1.0 | Individually approved without changes. |

All four documents were collectively approved on 2026-12-09.

The consolidated register contains 164 unique decision IDs: 160 Accepted, 3 Superseded, 1 Rejected and 0 Proposed. These are strategic directions, not implementation tasks. Access control is required in the first usable release (STR-15); development proceeds through small, independently useful releases (STR-128).

Approved document versions, approval metadata and current cross-references have been aligned. Git is the intended authoritative home; ChatGPT project files are reference copies. Publication and synchronisation have not been verified.

## 3. Development phase overview

  Phase                                  State
  -------------------------------------- ---------------------------------------------
  Vision and strategy                    Complete; baseline approved.
  Domain modelling                       Not started as a dedicated phase.
  Architecture and technical decisions   Pending.
  Roadmap and backlog                    Pending.
  LMS implementation and releases        No verified baseline.

The legacy CLI bundler is a separate product direction. Preserve its reviewed 0.1.0 history and documentation; its final Inator name and repository transition remain open. The old TypeScript/Bun stack and Build Planner roadmap do not apply automatically to the LMS. Legacy repository and release state have not been independently verified in this status update.

## 4. Open questions and safeguards

  -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  Area                                Outstanding work
  ----------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  Domain model                        Course Run and interdisciplinary activity relationships; historical access and group membership; group splits/merges; attempt accounting and deadlines after rejection or infrastructure failure; immutable content versus operational configuration.

  Architecture                        Identity protocols, content contracts, import/export formats, execution isolation, storage, backup/deletion and deployment; technology stack selection.

  Governance                          Open-source licence, hosting, legacy repository separation, data-controller and processor responsibilities, lawful processing, retention periods and required assessments.

  Roadmap                             First usable release scope, sequencing and practical validation.
  -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

Do not process real student data until relevant privacy, security and governance prerequisites have been resolved. Use synthetic data for early development. No legal compliance or production readiness is claimed. These open questions are deferred work, not objections to the completed strategic review.

## 5. Next actions

1.  Place approved documents in Git and update ChatGPT project reference copies; archive the legacy context separately and verify the resulting state.
2.  Open `Stak | Domænemodel` and begin with shared terminology, responsibilities and relationships for Content, Delivery and Learning Data, using the approved register as the authority.
3.  Proceed to architecture and roadmap work on the basis of reviewed domain decisions; define bounded implementation iterations only after scope and acceptance criteria are agreed.

**Immediate next action:** publish the approved baseline in Git, synchronise project reference copies and archive the legacy context. No implementation task is authorised by this document.

## 6. Status maintenance

Update this document at meaningful phase or iteration boundaries, and whenever a blocker or next action changes materially. Keep it short: current phase, completed work, evidence, unresolved issues and next action. Record detailed decisions in their authoritative documents rather than duplicating them here. Distinguish reported implementation results from independently verified evidence. Keep version and repository references current when available.

## 7. Evidence and revision history

Basis: Strategic Decision Register `0.1.0-draft.2`, Product Vision `0.1.0-draft.1`, Project Context `0.1.0-draft.2`, and explicit approvals in the strategy conversation. The register's decision counts were checked against its rows. Approval states reflect the conversation rather than the older draft headers. Early register entries retain the provenance limitations documented in the register.

-   `0.1.0-draft.1` (2026-12-09): initial status document following approval of the revised Project Context. No repository changes or new strategic decisions.

- `0.1.0` (2026-12-09): baseline candidate after individual status approval; current state, document table and next actions aligned. No repository changes or new strategic decisions.

- `0.1.0` (2026-12-09): collective approval granted; strategy closed and next actions updated. Publication remains unverified.
