# Notes App (Create, Edit, Delete) — End-to-End Discovery and Requirements Baseline

## Document Control

| Field | Value |
| --- | --- |
| Title | Notes App (Create, Edit, Delete) — End-to-End Discovery and Requirements Baseline |
| Version | 1.0 |
| Status | Draft — awaiting Analysis gate |
| Date | 2026-12-08 |
| Prepared from | Pasted inline requirement; human answers to Analyser clarification questions (Batch 1) |
| Owner | Analyser (requirement-analysis skill) |
| Approver | the project's Architect, in the IRIS Console |

## Run Configuration Answers

| Answer | Value | Status | Source |
| --- | --- | --- | --- |
| Target | full | confirmed | RUN-STATE.md Source section; consistent with "working demo" Definition of Done |

No other run-configuration answers (UI Design, Deep Review, deployment intake) were stated in the source material. These will be resolved by the Orchestrator during pipeline execution.

## Executive Summary

**Problem:** The user needs a simple, personal notes application to capture, organize, and manage short-form text notes on their own device — similar to Google Keep, but self-contained with no cloud dependency.

**Proposed outcome:** A browser-based single-page application that lets one user create notes (with a title and text body), edit existing notes, and delete notes, with all data stored locally in the browser.

**Scope:** Create, edit, and delete notes. No multi-user support, no synchronization, no integrations, no server component.

**Major constraints:** Single-user personal app; browser-only storage; no regulated data; no external standards; personal project with no formal budget.

**Readiness summary:** Ready for Architecture — all blocking questions answered, remaining gaps are non-blocking and owned by downstream roles.

## Business Context and Success Measures

- **Business problem** — The user wants a simple, self-contained tool for personal note-taking that requires no server, no account, no subscription.
- **Expected outcome** — A working notes application that runs locally in the browser and persists notes between sessions.
- **Business value** — Personal productivity; zero ongoing cost; full data privacy (data stays on user's device).
- **Success measures** — The app runs, notes can be created, edited and deleted, and data persists across browser sessions.
- **Sponsor / Product owner** — The user (single developer/product owner for personal project).
- **Budget** — Personal project; no formal budget constraint stated. Status: Confirmed.
- **Timeline** — No formal deadline stated. Status: Assumed — self-paced development.
- **Organisational constraints** — None. Personal project, not tied to any organisational standards. Status: Confirmed.

## Stakeholders, Users, Roles and Personas

- **User** — Single individual. No login, no roles, no multi-user support. Status: Confirmed.
- **Developer** — The same individual (or whoever builds it). No separation of concerns for operational roles.
- **No external stakeholders** — No clients, no regulatory bodies, no operations team. Status: Confirmed.

## Scope

### In Scope

- Creating a new note with a title and text body.
- Editing an existing note's title and/or text body.
- Deleting a note.
- Persisting notes in browser storage (survives page refresh and browser restart).
- Displaying a list/overview of all notes.
- Basic UI for interaction (click to edit, button to delete, input fields for title and body).

### Out of Scope

- User accounts, authentication, or authorisation.
- Multi-user support or collaboration.
- Cloud storage, server, or database backend.
- Synchronization across devices.
- Note sharing or export.
- Tags, categories, or advanced organisation.
- Rich text formatting, images, or attachments.
- Search within notes.
- Dark mode or theming (unless added later).
- Mobile-specific app (PWA capabilities may be considered but are not required).

### Future Scope

- Note search and filtering.
- Tags or categories.
- Rich text or markdown editing.
- Export notes (e.g., to JSON or Markdown files).
- Multiple lists or notebooks.
- PWA installation for offline desktop-like experience.
- Cross-device sync (would require a server component, changing architecture fundamentally).

## Current State

Not Applicable — this is a greenfield project. No existing system, no existing behaviour to preserve.

## User Journeys and Business Workflows

### Journey 1: Create a note

1. User opens the app in the browser.
2. User sees a list of existing notes (or an empty state if no notes exist).
3. User clicks a "New Note" button or equivalent.
4. User enters a title and text body.
5. User saves the note (explicit save or auto-save).
6. The new note appears in the list.

### Journey 2: Edit a note

1. User opens the app in the browser.
2. User sees a list of existing notes.
3. User selects an existing note to edit.
4. User modifies the title and/or text body.
5. User saves the changes (explicit save or auto-save).
6. The updated note reflects the changes in the list.

### Journey 3: Delete a note

1. User opens the app in the browser.
2. User sees a list of existing notes.
3. User selects a note to delete.
4. User confirms deletion (optional — to be decided).
5. The note is removed from the list and storage.

## Functional Requirements

| ID | Requirement | Source | Stakeholder | Journey | Acceptance Criterion | Status |
| --- | --- | --- | --- | --- | --- | --- |
| FR-001 | User can create a new note with a title and text body | Requirement §Functional Requirements #1 | User | Journey 1 | A new note with the entered title and body appears in the notes list | Confirmed |
| FR-002 | User can edit the title and/or text body of an existing note | Requirement §Functional Requirements #2 | User | Journey 2 | The edited note reflects the changes when viewed in the list | Confirmed |
| FR-003 | User can delete an existing note | Requirement §Functional Requirements #3 | User | Journey 3 | The deleted note no longer appears in the notes list | Confirmed |
| FR-004 | Notes persist across browser sessions | Human answer Q2: "Notes stored in the browser" | User | Journeys 1-3 | After closing and reopening the browser, previously created notes are visible | Confirmed |
| FR-005 | App displays a list/overview of all existing notes | Inferred from Journeys 1-3 (list is the primary navigation surface) | User | Journeys 1-3 | On app load, all existing notes are displayed in a browsable list | Recommended |
| FR-006 | Note structure includes a title field and a text body field | Human answer Q3: "Title + text body" | User | Journeys 1-3 | Each note has two editable fields: title (single line) and body (multi-line text) | Confirmed |

## Reference Scenarios

None found in source. The requirement is purely abstract (no named persona, no worked example with specific input and expected output).

## Business Rules

| ID | Rule | Source | Status |
| --- | --- | --- | --- |
| BR-001 | A note must have both a title and a text body (neither is optional) | Human answer Q3: "Title + text body"; inferred from "simple structured notes (like Google Keep)" | Recommended |
| BR-002 | A title is a single-line text field | Inferred from "Title + text body" structure — title is distinct from body | Recommended |
| BR-003 | A text body is a multi-line plain text field | Inferred from "Title + text body" — body is the primary content area | Recommended |
| BR-004 | No note size limit is mandated | Human answer Q4: "No external standards or regulated data" | Assumed |

## Data Requirements

- **Data domain** — Notes (single entity type). Status: Confirmed.
- **Entity: Note** — Fields: unique identifier, title (string), body (string), created timestamp, last-modified timestamp. Status: Recommended.
- **System of record** — Browser local storage (localStorage or IndexedDB). No external system. Status: Confirmed.
- **Expected volume** — Personal use; likely tens to low hundreds of notes. No formal capacity planning needed. Status: Assumed.
- **Data classification** — Personal/unclassified. No regulated data. Status: Confirmed.
- **Retention** — Notes persist until user deletes them. No archival, no legal hold, no auto-expiry. Status: Assumed.
- **Backup/restore** — Not required (browser-only personal app). User bears full responsibility for data loss. Status: Recommended.
- **Encryption** — Not required (personal app, data on own device). Status: Assumed.
- **Integrity rules** — Each note has a unique identifier; title and body are non-null. Status: Recommended.

## Integration Requirements

Not Applicable — no internal or external system integrations. The app is fully self-contained with no APIs, webhooks, or data exchanges with other systems.

## UI/UX and Accessibility Requirements

- **Interface channel** — Web browser (desktop and/or mobile). Status: Open – Non-blocking — Architect/UX to decide target viewport priority.
- **User proficiency** — General computer-literate user (the owner). No special accessibility needs stated. Status: Assumed.
- **Branding** — No brand guidelines, no design system required. Personal project. Status: Confirmed.
- **Accessibility target** — Not mandated. WCAG compliance is desirable but not required for a personal app. Status: Open – Non-blocking — UX to decide if accessible patterns are desired.
- **Responsive design** — Recommended for flexibility (same app works on desktop and mobile browser). Status: Recommended.
- **Empty state** — App should show a helpful message or prompt when no notes exist. Status: Recommended.
- **Edit interaction** — Click on a note to enter edit mode; save/confirm to persist changes. Status: Recommended.
- **Delete confirmation** — Optional — a confirmation dialog before deletion to prevent accidental loss. Status: Open – Non-blocking — UX to decide.
- **Localization** — Not required. Single user, language preference not stated. Status: Not Applicable — single user personal app.

## Security, Privacy and Compliance Requirements

| ID | Requirement | Driver (regulation / policy / risk) | Evidence Needed | Status |
| --- | --- | --- | --- | --- |
| SEC-001 | No authentication required — single user on own device | Human answer Q1: "One person uses the app on their own device" | N/A | Confirmed |
| SEC-002 | No regulated data is in scope | Human answer Q4: "No external standards or regulated data" | N/A | Confirmed |
| SEC-003 | Data stays on user's device — no network transmission of note content | Human answer Q2: "Notes stored in the browser" | Architectural review confirms no outbound API calls with note data | Confirmed |
| SEC-004 | No audit logging required | Personal app, no compliance driver | N/A | Not Applicable |
| SEC-005 | No vulnerability scanning or penetration testing required | Personal project, no external exposure | N/A | Not Applicable |

## Non-Functional Requirements

| ID | Metric | Target | Measurement Point | Workload / Condition | Validation Method | Environment | Owner | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| NFR-PERF-001 | App load time | < 2 seconds | Browser DevTools Network tab | Fresh load, no cached assets | Manual check | Local browser | Developer | Recommended |
| NFR-PERF-002 | Note list render time | < 500 ms | Console timing around render | 100 notes in list | Manual check | Local browser | Developer | Recommended |
| NFR-PERF-003 | Create/Edit save latency | < 200 ms | Timer from save action to UI update | Single note operation | Manual check | Local browser | Developer | Recommended |
| NFR-USAB-001 | Editability | User can create, edit, and delete a note without instruction | Task completion observation | First-time use of the app | Manual demo | Local browser | User | Recommended |
| NFR-USAB-002 | Error visibility | Storage errors (e.g., quota exceeded) are shown to user visibly | UI error message | localStorage quota exceeded | Manual test | Local browser | Developer | Recommended |
| NFR-AVAIL-001 | Availability | App is available whenever browser is available | N/A — no server component | Any time | N/A | Local browser | User | Confirmed |
| NFR-DR-001 | Data recovery after browser clear | Not guaranteed — browser storage clear deletes data | N/A | User clears browser data | N/A | Local browser | User | Confirmed |

## Architecture-Driving Requirements and Constraints

- **No server component** — The application runs entirely in the browser. No backend, no database server, no cloud infrastructure. Status: Confirmed.
- **Browser storage as persistence layer** — All note data is stored in browser storage (localStorage or IndexedDB). Status: Confirmed.
- **Single-page application (SPA)** — The app loads once and manages all state client-side. Status: Recommended.
- **No external dependencies at runtime** — The app should function without any network call after initial load. Status: Recommended.
- **Client-side rendering** — All UI is rendered in the browser. No server-side rendering. Status: Confirmed.
- **Technology stack open** — No framework, library, or language is mandated. Architect may choose any appropriate client-side stack. Status: Confirmed.

## Technology Constraints, Preferences and Open Selections

| Area | Item | Tech Status | Driver / Rationale | Decision Owner |
| --- | --- | --- | --- | --- |
| Frontend | Client-side framework (React, Vue, Svelte, vanilla JS, etc.) | Open for architecture decision | No mandate; Architect selects based on simplicity and suitability for SPA | Architect |
| Data stores | Browser storage (localStorage or IndexedDB) | Open for architecture decision | Both are browser-native; choice depends on data volume and query needs | Architect |
| Backend | None | Mandated | Human answer Q2: "No server needed" | N/A |
| Infrastructure | None (served from local file or static host) | Open for architecture decision | No server required; may be `file://` or local dev server | Architect |
| Third-party products | None | Not Applicable | No integrations, no external services | N/A |

## Environment and Infrastructure Requirements

- **Development environment** — Local machine with a modern browser and any standard tooling (Node.js, npm/pnpm/yarn if framework requires). Status: Assumed.
- **Test environment** — Same as development (local browser). No separate test server needed. Status: Recommended.
- **Production environment** — Same as development — the user's own browser. No deployment infrastructure. Status: Confirmed.
- **No CI/CD pipeline required** — Personal project, no formal deployment process. Status: Assumed.
- **No network infrastructure** — No DNS, certificates, ingress, or CDN needed. Status: Confirmed.

## Engineering and Quality Requirements

- **Source control** — Git recommended for version history, but not mandated. Status: Recommended.
- **Coding standards** — None mandated. Developer discretion. Status: Assumed.
- **Code review** — Not required (single-developer personal project). Status: Not Applicable.
- **Testing** — Functional verification is sufficient. Automated tests are recommended but not mandated. Status: Recommended.
- **Definition of Done** — "The app runs, you can create/edit/delete notes, and that's sufficient." Status: Confirmed (from human answer Q5).
- **Documentation** — Minimal. Inline comments and a README are sufficient. Status: Assumed.

## Testing and Acceptance Strategy

- **Acceptance stakeholder** — The user (who is also the product owner). Status: Confirmed.
- **Acceptance criteria** — Functional: FR-001 through FR-003 are demonstrable; FR-004 (persistence) is verified by closing and reopening the browser. Status: Confirmed.
- **Required testing levels** — Manual end-to-end verification is sufficient. Automated tests optional. Status: Recommended.
- **Test environment** — Developer's local browser. Status: Confirmed.
- **Test data** — User creates own test notes during acceptance. No seed data needed. Status: Confirmed.
- **Security testing** — Not Applicable — no server, no network exposure, no regulated data.
- **Performance testing** — Not Applicable — single user, no load testing needed.
- **Accessibility testing** — Not required. Status: Not Applicable.
- **Defect severity model** — Not formally defined. Blocking defects (features that don't work) vs. cosmetic issues. Status: Assumed.

## Delivery, Release and Deployment Requirements

- **Deployment method** — Direct local usage (open HTML file or local dev server). No deployment pipeline. Status: Confirmed.
- **Release frequency** — Continuous — user sees changes as soon as code is updated locally. Status: Assumed.
- **Rollback** — Source control revert is sufficient. No production rollback process needed. Status: Assumed.
- **Zero-downtime** — Not Applicable — no production environment in the traditional sense.
- **Database migration** — Not Applicable — browser storage evolves with the app code.
- **Release notes** — Not required. Status: Not Applicable.
- **Go-live criteria** — Definition of Done is met (human answer Q5). Status: Confirmed.

## Migration and Rollout Requirements

Not Applicable — this is a greenfield project. No existing system to migrate from, no data to transfer, no users to onboard.

## Operations and Support Requirements

- **Service owner** — The user/developer. Status: Confirmed.
- **Support model** — Self-support. No helpdesk, no SLA. Status: Confirmed.
- **Monitoring** — Not required. Status: Not Applicable.
- **Runbooks** — Not required. Status: Not Applicable.
- **Backup** — User responsibility (browser data). No automated backup. Status: Confirmed.
- **Incident management** — Not Applicable — personal app, no operational incidents in the traditional sense.

## Traceability Matrix

| Requirement ID | Source | Stakeholder / Owner | Acceptance Criterion | Validation Method | Status |
| --- | --- | --- | --- | --- | --- |
| FR-001 | Requirement §Functional #1 | User | New note appears in list with entered title and body | Manual demo: create note, verify in list | Confirmed |
| FR-002 | Requirement §Functional #2 | User | Edited note reflects changes in list | Manual demo: edit note, verify in list | Confirmed |
| FR-003 | Requirement §Functional #3 | User | Deleted note removed from list | Manual demo: delete note, verify removal | Confirmed |
| FR-004 | Human answer Q2 | User | Notes survive browser close/reopen | Manual test: create note, close browser, reopen, verify | Confirmed |
| FR-005 | Inferred from journeys | User | All notes displayed on load | Visual inspection | Recommended |
| FR-006 | Human answer Q3 | User | Each note has title (single-line) and body (multi-line) fields | Visual inspection of edit UI | Confirmed |
| NFR-PERF-001 | Recommended by analysis | Developer | App loads in < 2s | DevTools Network timing | Recommended |
| NFR-PERF-002 | Recommended by analysis | Developer | List renders in < 500ms for 100 notes | Console timing | Recommended |
| NFR-USAB-001 | Recommended by analysis | User | Tasks completable without instruction | First-time demo | Recommended |

## Decision Register

| ID | Decision Required | Context and Constraints | Options | Recommendation | Owner | Decision Deadline | Status | Downstream Impact |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| DEC-001 | Client-side framework selection | No mandate; SPA needs; personal project simplicity | (a) Vanilla JS — zero dependency, minimal complexity; (b) Lightweight framework (Svelte, Preact) — reactivity with small footprint; (c) Full framework (React, Vue) — ecosystem, but overkill | Vanilla JS or Svelte — proportionate to scope | Architect | Before detailed design | Open – Non-blocking | Affects all frontend development |
| DEC-002 | Browser storage mechanism | Need to persist structured data; localStorage has size limits (~5MB); IndexedDB is more capable | (a) localStorage — simpler API, sufficient for low note counts; (b) IndexedDB — larger capacity, async API, more code | localStorage — sufficient for expected personal use (tens to low hundreds of notes) | Architect | Before data layer implementation | Open – Non-blocking | Affects data access patterns |
| DEC-003 | Delete confirmation behaviour | Accidental deletion is possible; confirmation adds a step | (a) Confirm before delete (dialog); (b) Delete immediately; (c) Soft delete with undo option | Confirm before delete — prevents data loss with minimal friction | UX | Before UI implementation | Open – Non-blocking | Affects delete journey and UI |
| DEC-004 | Save mechanism | Auto-save vs. explicit save | (a) Explicit save button — clear action, user controls; (b) Auto-save on change — seamless, but risk of unintended changes; (c) Auto-save on blur/leave — compromise | Explicit save — clear mental model for a simple app | UX | Before UI implementation | Open – Non-blocking | Affects edit journey and UI |
| DEC-005 | Target viewport priority | Same app may serve desktop and mobile | (a) Desktop-first, responsive for mobile; (b) Mobile-first, scales up to desktop; (c) Desktop only | Desktop-first — personal app, likely primarily used on larger screen | UX | Before UI layout | Open – Non-blocking | Affects CSS strategy and layout |

## Assumption Register

| ID | Assumption | Reason | Validation Owner | Validation Deadline | Impact if Incorrect |
| --- | --- | --- | --- | --- | --- |
| ASM-001 | Expected note volume is tens to low hundreds | Personal use, no stated scale | User | During usage | localStorage may be insufficient; would need IndexedDB or external storage |
| ASM-002 | No formal coding standards or review are needed | Personal project, single developer | User | Before Architecture | If organisational standards apply later, rework needed |
| ASM-003 | No automated tests are required | Definition of Done is "working demo" | User | Before QA planning | Test coverage will be zero; regression risk on future changes |
| ASM-004 | No CI/CD pipeline is needed | No deployment infrastructure | User | Before DevOps | Manual build/deploy is the only option; may slow iteration if project grows |
| ASM-005 | User bears full responsibility for data loss | Browser storage, no backup | User | Before development | If data loss tolerance is lower, backup/restore feature needed |
| ASM-006 | Modern browser with localStorage support | Standard capability, no legacy browser stated | User | Before development | App won't function on browsers without localStorage (IE7-; no known user need) |
| ASM-007 | Self-paced development with no deadline | Personal project, no stated timeline | User | Anytime | If deadline exists, scope or feature cut may be needed |

## Dependency Register

Not Applicable — no external dependencies. The app is fully self-contained. No third-party services, APIs, or internal systems are required.

## Risk Register

| ID | Risk | Likelihood | Impact | Mitigation | Owner | Status |
| --- | --- | --- | --- | --- | --- | --- |
| RSK-001 | Data loss from browser storage clearing | Medium | High — all notes lost | Document this limitation to the user; consider future export feature | User | Open |
| RSK-002 | localStorage size limit exceeded | Low (tens of notes) | Medium — app breaks on save | Monitor storage usage; switch to IndexedDB if limit approaches | Architect | Open |
| RSK-003 | Browser incompatibility | Low | Medium — app doesn't function | Target modern evergreen browsers; basic fallback for older ones | Architect | Open |
| RSK-004 | Scope creep — feature additions beyond create/edit/delete | Medium | Medium — project complexity grows | Stick to Definition of Done; future features go to Future Scope | User | Open |
| RSK-005 | Abandonment — project not completed | Medium | Medium — no delivered value | Keep scope minimal; MVP is achievable in small time | User | Open |

## Open Questions

### Blocking

None — all blocking questions from the mandatory elicitation list have been answered.

### Non-blocking

| Question | Owner | Target Stage | Notes |
| --- | --- | --- | --- |
| Which client-side framework (vanilla JS, Svelte, React, Vue, etc.)? | Architect | Design | DEC-001 |
| localStorage or IndexedDB for persistence? | Architect | Design | DEC-002 |
| Should delete require confirmation? | UX | UI Design | DEC-003 |
| Explicit save button or auto-save? | UX | UI Design | DEC-004 |
| Desktop-first or mobile-first viewport priority? | UX | UI Design | DEC-005 |

## Readiness Assessment

**Overall rating: Ready for Architecture**

All blocking questions from the mandatory elicitation list have been answered by the human. The remaining open items are technology and UX preferences that the Architect and UX role are authorised to decide during their respective stages. No fundamental scope, regulatory, data, or acceptance information is missing.

| Workstream | Ready / Conditional / Blocked | Evidence | Remaining gap | Owner |
| --- | --- | --- | --- | --- |
| Product and business | Ready | Business context, scope, success measures all confirmed | None | — |
| UX | Conditional | User journeys and UI/UX requirements documented | 5 open non-blocking UX decisions (DEC-003 to DEC-005) | UX |
| Architecture | Ready | Architecture drivers, constraints, and tech selections documented | 2 open non-blocking tech decisions (DEC-001, DEC-002) | Architect |
| Data | Ready | Data model, storage, retention all established | None | — |
| Security | Ready | Security requirements confirmed; no regulated data, no auth | None | — |
| Development | Ready | Definition of Done, engineering constraints, scope confirmed | None | — |
| QA | Ready | Acceptance criteria traceable to FRs; test scope clear | None | — |
| Infrastructure and DevOps | Ready | No infrastructure needed; local-only deployment confirmed | None | — |
| Migration | Ready | Not Applicable — greenfield | N/A | — |
| Operations | Ready | Self-support model confirmed; no operational infrastructure | None | — |

## Delivery Workstreams and Todo List

- **Business analysis** — Complete. Functional baseline, scope, rules, and acceptance criteria established.
- **UX** — To do: resolve delete confirmation, save mechanism, and viewport priority decisions; produce wireframes/mockups if desired.
- **Architecture** — To do: select client-side framework and browser storage mechanism; produce architecture overview.
- **Security** — No action needed. No regulated data, no server, no external exposure.
- **Data** — To do: implement storage layer (localStorage or IndexedDB) with note CRUD operations.
- **Development** — To do: build SPA with note list, create, edit, and delete functionality; meet Definition of Done.
- **Testing** — To do: manual end-to-end verification against FR-001 through FR-004; optional automated tests.
- **DevOps** — No action needed. No CI/CD, no deployment infrastructure.
- **Migration** — Not Applicable.
- **Operations** — No action needed. Self-support model, no monitoring or runbooks.

## Handoff Contract

- **Product / BA** — Functional baseline (FR-001 through FR-006), user journeys, business rules (BR-001 through BR-004), scope (in/out/future), and acceptance criteria from the Traceability Matrix.
- **UX** — Single-user persona, web-browser channel, user journeys, UI/UX experience constraints (empty state, edit interaction, delete confirmation, save mechanism, viewport priority), 5 open UX decisions (DEC-003 through DEC-005).
- **Architect** — Architecture drivers (no server, browser storage, SPA, no runtime network dependency), 2 open tech decisions (DEC-001, DEC-002), data entity (Note with 6 fields), zero integration requirements.
- **Security** — Data classification (personal/unclassified), 3 confirmed security requirements (SEC-001 through SEC-003), no regulated data, no compliance obligations.
- **Developer** — Confirmed behaviour (create/edit/delete notes with title + text body, persistence), engineering constraints (client-only, browser storage), Definition of Done ("working demo").
- **QA** — Traceable acceptance criteria for FR-001 through FR-006 from the Traceability Matrix, 3 recommended NFRs with metrics (NFR-PERF-001 through NFR-PERF-003), manual testing scope, local browser test environment.
- **DevOps** — No infrastructure. No CI/CD. No deployment constraints. No observability or recovery requirements.
- **Operations** — Service owner: the user. Support: self-support. No monitoring, no runbooks, no SLA. Backup: user responsibility.


