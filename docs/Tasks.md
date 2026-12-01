# Tasks — Form Availability Window

Checklist for [ImplementationPlan.md](ImplementationPlan.md). Phases run in order; **tracks within a phase are independent and can run in parallel**. Check a box when the task is merged.

## Phase 1 — Foundation & Contracts

### Track 1A: Database
- [ ] Write migration adding nullable `opens_at` and `closes_at` (`TIMESTAMPTZ`) to `form`
- [ ] Add check constraint `closes_at > opens_at` when both set
- [ ] Add `opensAt` / `closesAt` (`Instant`) to `Form` entity
- [ ] Verify migration on H2 and PostgreSQL with existing data

### Track 1B: API Contract
- [ ] Add `opensAt`, `closesAt` to form request/response DTOs
- [ ] Add `FormStatus` enum (`SCHEDULED`, `OPEN`, `CLOSED`) and `status` on response DTOs
- [ ] Define `409` error body with codes `FORM_NOT_OPEN`, `FORM_CLOSED`
- [ ] Update MapStruct mapper
- [ ] Update `types/Form.ts` with new fields and status type
- [ ] Update API section of TechnicalSpecification

### Track 1C: UX & i18n
- [ ] Wireframe date-time inputs in form editor
- [ ] Wireframe status badges and "Opens on / Closes on" text in forms list
- [ ] Wireframe closed / not-yet-open message on submission page
- [ ] Add translation keys to every locale file

**Exit:** migration runs, contract merged, UX approved.

## Phase 2 — Core Implementation

### Track 2A: Backend Logic
- [ ] Register `Clock` bean (UTC)
- [ ] Implement status computation (`opensAt <= now < closesAt`)
- [ ] Validate `closesAt > opensAt` on create/update (`400`)
- [ ] Reject new submissions when not `OPEN` (`409`, admins included)
- [ ] Reject submission edits by non-admins after close (`409`)
- [ ] Map `FormNotOpenException` to `409` in `@RestControllerAdvice`
- [ ] Hide `CLOSED` forms from non-admins in `GET /api/forms`
- [ ] Support optional dates in `DatabaseInitializer` seed JSON
- [ ] Unit tests for status boundaries, validation and role rules

### Track 2B: Frontend Admin
- [ ] Add optional `datetime-local` inputs for open/close to `EditForm.tsx`
- [ ] Add local ↔ UTC conversion helper (+ unit test)
- [ ] Validate end after start; warn when end is in the past
- [ ] Show status badge in admin form lists

### Track 2C: Frontend User
- [ ] Show status badge and "Opens on / Closes on" in `Forms.tsx`
- [ ] Replace submit button with info alert when form not `OPEN` in `FormSubmission.tsx`
- [ ] Handle `409` from submit: translated error, keep entered data
- [ ] Disable submission edit for users when form closed
- [ ] Map `409` error codes in `formClient.ts`

### Track 2D: Test Infrastructure
- [ ] Fixed-clock test configuration for backend tests
- [ ] Test fixtures: scheduled, open, closed and undated forms
- [ ] E2E data setup for time-window scenarios

**Exit:** all tracks merged, builds green, frontend works against real backend.

## Phase 3 — Integration & Verification

### Track 3A: Backend Integration Tests
- [ ] Testcontainers test: migration on existing data
- [ ] Time-zone round-trip test (offset in, UTC stored, offset out)
- [ ] `409` responses for submit and edit
- [ ] Forms list filtering per role

### Track 3B: Frontend Tests
- [ ] Editor date input and validation tests
- [ ] Forms list badge tests
- [ ] Submission page disabled state and `409` handling tests

### Track 3C: End-to-End
- [ ] Selenium: admin schedules form → user sees "Opens on" → submits when open → closed form hidden for user, visible to admin
- [ ] Regression: undated forms behave as before

### Track 3D: Documentation
- [ ] Update RequirementsSpecification (§3.2, §3.3)
- [ ] Update TechnicalSpecification (data model, API, error codes)
- [ ] Update UseCases UC-03, UC-04, UC-07, UC-09, UC-10

**Exit:** all tests green, coverage > 70%, docs reviewed.

## Phase 4 — Release

### Track 4A: Deployment
- [ ] Deploy to staging and run migration
- [ ] Smoke test on staging
- [ ] Production deploy with rollback plan

### Track 4B: Acceptance
- [ ] Customer UAT on staging
- [ ] Release notes and admin how-to
- [ ] Customer sign-off

**Exit:** production deployed, customer signed off.
