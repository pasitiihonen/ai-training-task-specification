# Impact Analysis — Form Availability Window (Start/End Dates)

## Customer Request

> "Hey, we have some forms that should only be open for a limited time but right now there's no way to control that — people keep submitting to old forms. Would it be possible to add some kind of start/end date thing to forms?"

## 1. Impact on the Existing System

| Area | Current state (from specs) | Required change |
|------|----------------------------|-----------------|
| **Database** | `form` table has no time fields (TechSpec §4.1) | Add nullable `opens_at` / `closes_at` columns; existing rows stay "always open" |
| **Entity / DTO / Mapper** | `Form` entity, form DTOs, MapStruct mapper | New fields on entity and DTOs; mapper picks them up; computed `status` on response DTOs |
| **Form validation** | Key, fields, options validated on save (Req §3.2) | Add rule: `closesAt` must be after `opensAt` |
| **Submission service** | `POST /api/form-data/{formKey}` accepts any time; backend does not even validate data against schema (Req §6.8) | Reject submissions outside the window — must be enforced server-side (Req §4.3: frontend checks are supplementary) |
| **Submission editing** | Users edit own submissions any time (UC-07) | Decide whether edits are blocked after close |
| **Form listing API** | `GET /api/forms` returns `formKey`, `title` only | Add `opensAt`, `closesAt`, `status`; decide whether closed forms are filtered out |
| **Seed data** | `DatabaseInitializer` loads JSON forms | JSON format gains optional date fields |
| **Frontend — admin** | `EditForm.tsx` form builder | Date-time inputs for open/close, validation, status badge in admin lists |
| **Frontend — user** | `Forms.tsx`, `FormSubmission.tsx` | Show availability; disable/hide submit for closed or not-yet-open forms; handle server rejection |
| **Types / API client** | `types/Form.ts`, `formClient.ts` | New optional fields and status enum; handle new error response |
| **i18n** | All UI text in translation files (Req §3.5) | New keys for labels, badges, error messages in every language |
| **Time handling** | Timestamps are `TIMESTAMP` without zone, e.g. `2024-01-15T10:30:00` | Need an explicit time-zone policy — biggest hidden risk |
| **Tests** | JUnit/Mockito, Spring Boot Test, Testcontainers, Selenium, frontend unit tests | Time-dependent logic needs an injectable `Clock`; boundary tests at exact open/close instants |
| **Docs** | Requirements, TechSpec, UseCases | Update UC-03/04/07/09/10, API spec, data model |

## 2. Ambiguities and Edge Cases

- **Time zones**: whose time is "the end date" — the admin's, the server's, or each user's?
- **Date vs date-time**: does "end date 31 May" mean 31 May 00:00 or 23:59:59?
- **Optional bounds**: can a form have only a start, only an end, or neither?
- **Visibility**: should closed / not-yet-open forms still appear in the forms list?
- **In-flight submissions**: user opens the form at 23:58, submits at 00:01 after close.
- **Editing after close**: may users still edit submissions they made while it was open?
- **Admin bypass**: can admins submit or edit outside the window?
- **Reopening**: if an admin moves `closesAt` into the future, does the form reopen?
- **Manual close**: is a "close now" toggle needed independent of dates?
- **Existing forms**: what happens to forms that exist today?
- **Past dates on save**: is saving a form whose `closesAt` is already in the past allowed?
- **Notifications / recurrence**: emails on open/close, recurring windows?
- **Direct links / bookmarks** to a closed form URL.
- **Clock skew** between client and server — server must be the source of truth.

## 3. Clarifying Questions Sent to the Customer

1. Should start and end both be optional (e.g. a form that only has a deadline)?
2. Do you need a specific time of day, or are whole dates enough? If dates only, does the form close at the start or end of the end date?
3. Which time zone should the dates be in? Are all your users in one time zone?
4. Should users see forms that are not open yet (e.g. "Opens on 1 June")? And forms that are closed?
5. Should users be able to edit submissions after the form has closed?
6. Should admins be able to submit or edit submissions outside the window?
7. Do you need a manual "close now" switch, or is editing the end date enough?
8. If an admin extends the end date of a closed form, should it simply reopen?
9. What should happen to existing forms — stay always open?
10. Do you need email notifications when a form opens or closes, or recurring windows (e.g. every month)?
11. Do you also want to limit the number of submissions per form or per user?

## 4. Customer Answers (role-played)

1. **Both optional.** Neither set = always open (today's behaviour). Only a deadline is the most common case.
2. **Date and time.** Some forms close at noon. Default time in the editor can be 00:00 for start and 23:59 for end.
3. **Admin's local time when entering**, shown to each user in their own local time. Almost everyone is in one time zone, but some staff travel.
4. **Not-yet-open forms**: show them with an "Opens on …" note but don't allow submitting. **Closed forms**: hide them from users; admins should still see them with a "Closed" badge.
5. **No.** Once closed, users can view but not edit their submissions.
6. **Admins can edit existing submissions after close** (to fix mistakes), but **cannot create new submissions** on closed forms.
7. Editing the end date is enough for now.
8. Yes, extending the end date reopens it.
9. Existing forms stay always open.
10. Not now — maybe later.
11. Not now — separate request if needed.
