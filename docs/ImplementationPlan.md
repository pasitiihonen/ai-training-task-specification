# Implementation Plan — Form Availability Window

Adds optional start/end date-times to form definitions so forms only accept submissions during a defined window. Based on the impact analysis and customer answers in [ImpactAnalysis.md](ImpactAnalysis.md). Task checklist: [Tasks.md](Tasks.md).

## 1. Design Decisions Summary

| # | Decision |
|---|----------|
| D1 | Two optional fields per form: `opensAt`, `closesAt`. Both null = always open (backward compatible). |
| D2 | Stored in UTC (`TIMESTAMP WITH TIME ZONE`), exchanged as ISO-8601 with offset (`2026-06-01T09:00:00Z`). Frontend converts to/from the browser's local time. |
| D3 | Window is half-open: open when `opensAt <= now < closesAt`. |
| D4 | Status is computed on the server from an injectable `java.time.Clock`: `SCHEDULED`, `OPEN`, `CLOSED`. Never trusted from the client. |
| D5 | Validation on save: if both set, `closesAt > opensAt`. A past `closesAt` is allowed (it is how an admin closes a form now); the editor shows a warning. |
| D6 | New submissions (`POST /api/form-data/{formKey}`) are rejected unless `OPEN` — for admins too. Response `409 Conflict` with error code `FORM_NOT_OPEN` or `FORM_CLOSED`. |
| D7 | Editing a submission after close: users get `409 FORM_CLOSED`; admins are allowed. |
| D8 | Users' forms list shows `OPEN` and `SCHEDULED` forms (scheduled ones with "Opens on …", no submit). `CLOSED` forms are hidden from users, visible to admins with a badge. |
| D9 | Changing dates re-evaluates status immediately (extending `closesAt` reopens). No manual toggle, notifications, recurrence or submission limits (out of scope). |
| D10 | Seed JSON files accept optional `opensAt` / `closesAt`. |

## 2. Changes by Area

### 2.1 Database
- Migration: `ALTER TABLE form ADD COLUMN opens_at TIMESTAMPTZ NULL, ADD COLUMN closes_at TIMESTAMPTZ NULL;`
- Check constraint `closes_at IS NULL OR opens_at IS NULL OR closes_at > opens_at`.
- Works on both PostgreSQL and H2 (dev/test). No data migration — existing rows get nulls.

### 2.2 Backend
- `Form` entity: `Instant opensAt`, `Instant closesAt`.
- DTOs: add both fields to create/update request and response DTOs; add `status` to responses. MapStruct mapper updated.
- `FormAvailabilityService` (or method on `FormService`): `status(Form, Instant now)` using a `Clock` bean.
- `FormService` validation: rule D5, throws `IllegalArgumentException` → `400`.
- `FormDataService`: check status on submit (D6) and update (D7); throw a new `FormNotOpenException` mapped to `409` in `@RestControllerAdvice` with an error code.
- `GET /api/forms`: filter `CLOSED` for non-admins (D8).
- `DatabaseInitializer`: read optional date fields.

### 2.3 API

| Endpoint | Change |
|----------|--------|
| `GET /api/forms` | Items gain `opensAt`, `closesAt`, `status`; closed forms omitted for non-admins |
| `GET /api/forms/all`, `GET /api/forms/{formKey}` | Gain `opensAt`, `closesAt`, `status` (direct link to closed form still loads so UI can explain) |
| `POST` / `PUT /api/forms[/{key}]` | Accept optional `opensAt`, `closesAt`; `400` on invalid window |
| `POST /api/form-data/{formKey}` | `409` + `{ "code": "FORM_NOT_OPEN" \| "FORM_CLOSED" }` outside window |
| `PUT /api/form-data/submission/{id}` | `409 FORM_CLOSED` for non-admins after close |

### 2.4 Frontend
- `types/Form.ts`: `opensAt?: string; closesAt?: string; status: 'SCHEDULED' \| 'OPEN' \| 'CLOSED'`.
- `formClient.ts`: map `409` error codes to typed errors.
- `EditForm.tsx`: two optional `datetime-local` inputs, local↔UTC conversion, validation (end after start), past-end warning.
- `Forms.tsx`: status badge, "Opens on …" / "Closes on …" text in user locale.
- `FormSubmission.tsx`: when not `OPEN`, show info alert instead of submit; on `409`, show translated error and keep entered data.
- Submission edit view: disable edit for users when form closed.
- i18n: new keys in every locale file.

### 2.5 Testing Plan
- **Backend unit** (JUnit + Mockito, fixed `Clock`): status at `opensAt - 1ms`, `opensAt`, `closesAt - 1ms`, `closesAt`; null combinations; window validation; submit/edit rules per role.
- **Backend integration** (Spring Boot Test + Testcontainers PostgreSQL): migration on existing data, round-trip of time zones, `409` responses, list filtering per role.
- **Frontend unit**: date conversion helper, editor validation, badge rendering, submit disabled states, `409` handling.
- **E2E** (Selenium): admin schedules form → user sees "Opens on" → window open → submit → close → form hidden for user, visible to admin.
- **Regression**: existing forms with no dates behave exactly as before; coverage stays > 70%.

## 3. Phased Execution

The work is split into 4 phases. Within each phase, tracks run **in parallel** by different developers; a phase starts only when the previous phase's exit criteria are met.

### Phase 1 — Foundation & Contracts
**Entry criteria:** customer answers accepted, design decisions D1–D10 agreed.

| Track | Work |
|-------|------|
| 1A Database | Migration script + check constraint; entity fields |
| 1B API contract | DTO fields, `status` enum, error codes, OpenAPI/TechSpec update; matching TypeScript types |
| 1C UX & i18n | Wireframe for editor date inputs, badges, closed-form message; translation keys |

**Exit criteria:** migration runs on H2 and PostgreSQL; DTOs and TS types merged; UX approved; i18n keys exist.

### Phase 2 — Core Implementation
**Entry criteria:** Phase 1 complete (frontend and backend can build against the agreed contract).

| Track | Work | Depends on |
|-------|------|------------|
| 2A Backend logic | `Clock` bean, status computation, save validation, submit/edit enforcement, `409` advice, list filtering, seed loader | 1A, 1B |
| 2B Frontend admin | `EditForm` date inputs, conversion helper, validation, admin badges | 1B, 1C |
| 2C Frontend user | `Forms` badges/filtering display, `FormSubmission` disabled state, `409` handling, edit lock | 1B, 1C |
| 2D Test infrastructure | Fixed-clock test config, test fixtures (scheduled/open/closed forms), E2E data setup | 1A, 1B |

**Exit criteria:** all tracks merged behind green builds; each track's unit tests written alongside code; frontend works against real backend locally.

### Phase 3 — Integration & Verification
**Entry criteria:** Phase 2 merged to main.

| Track | Work |
|-------|------|
| 3A Backend integration tests | Testcontainers tests for migration, time zones, `409`, role filtering |
| 3B Frontend tests | Component tests for editor, list, submission page |
| 3C E2E | Selenium end-to-end scenario across the full lifecycle |
| 3D Documentation | Update RequirementsSpecification, TechnicalSpecification, UseCases (UC-03/04/07/09/10) |

**Exit criteria:** all tests green, coverage > 70%, docs reviewed, no open blocker bugs.

### Phase 4 — Release
**Entry criteria:** Phase 3 complete.

| Track | Work |
|-------|------|
| 4A Deployment | Deploy to staging, run migration, smoke test, production deploy plan with rollback (columns are nullable so rollback of app is safe) |
| 4B Acceptance | Customer UAT on staging, release notes / admin how-to |

**Exit criteria:** customer sign-off, production deployed, migration verified.

## 4. Dependencies Between Phases

- Phase 2 needs the DB schema (1A) and the API contract (1B) — the contract lets frontend and backend work concurrently without waiting on each other.
- Phase 3 integration and E2E tests need both backend (2A) and frontend (2B, 2C) merged.
- Phase 4 needs all tests green and docs updated.

## 5. Concurrency Map

```mermaid
flowchart LR
    subgraph P1[Phase 1 - Foundation]
        A1[1A DB migration]
        B1[1B API contract + TS types]
        C1[1C UX + i18n]
    end
    subgraph P2[Phase 2 - Core]
        A2[2A Backend logic]
        B2[2B Frontend admin]
        C2[2C Frontend user]
        D2[2D Test infra]
    end
    subgraph P3[Phase 3 - Verification]
        A3[3A Backend IT]
        B3[3B Frontend tests]
        C3[3C E2E]
        D3[3D Docs]
    end
    subgraph P4[Phase 4 - Release]
        A4[4A Deploy]
        B4[4B UAT]
    end
    A1 --> A2
    B1 --> A2 & B2 & C2 & D2
    A1 --> D2
    C1 --> B2 & C2
    A2 --> A3 & C3
    D2 --> A3 & C3
    B2 --> B3 & C3
    C2 --> B3 & C3
    A3 & B3 & C3 & D3 --> A4
    A4 --> B4
```

**Critical path:** 1B API contract → 2A Backend logic → 3C E2E → 4A Deploy → 4B UAT.
Backend enforcement (2A) is the largest single item and gates E2E, so it gets the most experienced backend developer; frontend tracks 2B/2C and docs 3D have slack.

## 6. Step-by-Step Order (single developer)

If one person does it all, follow the critical path: 1A → 1B → 2D → 2A → 3A → 1C → 2B → 2C → 3B → 3C → 3D → 4A → 4B.
