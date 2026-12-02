# Product requirements

Status: proposed behavior; no features are implemented. The initial MVP is an Android-first Flutter application backed by ASP.NET Core and MariaDB. iOS follows later. [API contracts](api-contracts.md) and [database design](database-design.md) preserve the full conceptual model and label future features.

## Problem and users

Career-fair and conference attendees collect company URLs and conversation notes across disconnected tools. BoothBridge organizes these by private event so students and professionals can return to useful destinations deliberately. Contacts, applications, and follow-up workflows can expand this workspace after the initial MVP.

The primary user is a job-seeking attendee; networking-focused attendees are secondary users. Recruiters and contacts are future saved records, not recipients of automated messages. Every event and child record belongs to one authenticated owner; no sharing or administrative workflow is planned for the MVP.

## Initial MVP acceptance criteria

| ID | As an attendee, I want to… | Acceptance criteria |
| --- | --- | --- |
| MVP-01 | Sign in and keep my information private. | An established OIDC provider uses Authorization Code + PKCE in the system browser. The API validates its access token. Signed-out access fails; another user's records cannot be listed, read, changed, or deleted. Sign-out clears local credentials/private state; provider revocation limitations are explained. |
| MVP-02 | Organize companies within an event. | Create, view, edit, and list events with name, date range, and IANA time zone. Add and edit event-specific company entries with optional booth location. Duplicate names are allowed; companies at different events are separate records. Reject invalid dates. |
| MVP-03 | Scan or enter a URL and save it. | Request camera permission after choosing Scan; decode on-device. Show the host and complete destination for review. Select an owned event/company, label, and category. Manual entry works when the camera is denied/unavailable. Reject unsafe URLs before saving. |
| MVP-04 | Open saved destinations deliberately. | A separate tap after successful save opens the reviewed HTTPS link in an external browser. Existing links require review and confirmation too. Save failure retains the in-memory draft with actionable feedback and never reports success or opens a destination. |
| MVP-05 | Keep multiple useful links per company. | Save application, check-in, careers, and other labeled links. Revalidate edits; allow duplicate URLs with different labels. Categories are descriptive only. Opportunity associations are deferred. |
| MVP-09 | Record company notes. | Create, view, edit, list, and delete plain-text notes under the selected company. Preserve line breaks and show persisted notes after refetch/restart. Event-only notes and follow-up tasks are deferred. |
| MVP-10 | Correct mistakes safely. | Edit/delete links and notes with explicit confirmation for deletion. Delete an event/company only after dependencies are removed. Explain stale-edit and dependency conflicts instead of silently overwriting or cascading. |

The retained story numbers provide continuity with the earlier design; former MVP-06/07/08 and the task portion of MVP-09 are future scope below.

## QR scan → review → save URL → open destination

1. Start from an owned event and select/create a company. Request camera access only after Scan; manual paste remains available.
2. Decode locally, pause after one result, and release camera resources on exit/backgrounding. Do not upload or persist frames/QR images.
3. Treat the payload as untrusted. Accept only an absolute HTTPS URL under the [URL policy](security.md#qr-and-saved-url-policy). Explain unsupported text/schemes/hosts; never navigate on decode.
4. Show the ASCII hostname and allow inspection of the full URL, including query and fragment. Explain that a short link may redirect to an unverified final destination. Allow edits and revalidate.
5. Require label and category (`APPLICATION`, `CHECK_IN`, `CAREERS`, `OTHER`); source is `QR` or `MANUAL`. An opportunity association is future scope.
6. Save through the authenticated API and disable repeat submission while pending. Retain the active draft on failure. If the result is uncertain, refresh the list before retrying; no automatic duplicate POST or offline queue is implied.
7. After success, offer **Open destination** as a separate action. Revalidate/confirm the URL, then launch the external browser without API credentials. No server redirect or destination fetch occurs.
8. Returning to BoothBridge does not imply an external check-in or application completed. Future status updates must also be explicit.

## Future features and preserved status boundaries

These are outside the initial MVP; retained API/schema proposals are not an implementation commitment for the first release.

- **Contacts (former MVP-07):** Multiple company contacts and event-level networking contacts, with required name/kind and optional role/email/phone. No contact needs a BoothBridge account.
- **Opportunities/applications (former MVP-08):** Multiple opportunities per company with independently editable state and optional application date. `NOT_APPLIED` clears the date. Optional link associations must reference the same company/event. A separate application table/history is deferred further.
- **Booth check-in (former MVP-06):** Explicit `NOT_CHECKED_IN`/`CHECKED_IN` state on the event's company, independent of every opportunity's state. Its timestamp records the attendee's action in BoothBridge, not external completion.
- **Notes/tasks expansion (former MVP-09):** Event-only notes and event/company tasks with optional due time, complete/reopen behavior, and event-zone display. In-app tasks and notification/reminder delivery are separate future decisions.
- **Later exploration:** Reminders, analytics, offline capture/synchronization, AI, sharing, or a shared company catalog require evidence of need and additional privacy/design work. Resume uploads, automated applications, email sending, enrichment, and public QR sharing are excluded from the initial MVP.

Scanning, saving, opening, or categorizing a link never changes booth check-in or application state. Future changes to either state must leave the other and sibling opportunities unchanged. Links themselves never prove an application or visit occurred.

## Quality and scope boundaries

- Android is the initial supported platform, with Google Play publication planned. Use free development tools and local emulator/device testing initially; justify paid services before adoption. iOS development/testing requires appropriate macOS/Xcode and device/simulator access later.
- Support small phone layouts (approximately 360 logical pixels wide), text scaling, labeled controls, screen-reader feedback, visible focus where relevant, readable errors, and accessible save outcomes. Confirm camera and external-navigation behavior on real Android hardware.
- Network access is required for persistence. Never label unsaved changes as saved. Keep drafts only in the active app's memory; sign-in/refresh can return to that draft, but process termination or leaving the screen may discard it. Offline data storage and queues are deferred.
- All records and ID filters are owner-scoped; structured pagination is required. No public profiles or cross-user catalog.
- No benchmarks, availability guarantees, configured infrastructure, or completed release checks are claimed. Establish performance/data-volume targets from measurements.

## Roadmap and milestone acceptance

1. **Finalize architecture and development environment.** Verify and pin compatible Flutter/Dart, Android tools, .NET/ASP.NET Core, EF Core, MariaDB provider/server, and plugin versions during implementation. Confirm free-tool licensing, local container support, and emulator/device HTTPS connectivity. Keep provider selection open in this migration; select/configure it before milestone 3.
2. **Build a minimal Flutter → ASP.NET Core → MariaDB vertical slice.** Prove a local diagnostic round trip with synthetic data and EF Core migrations. Keep it local-only, with no anonymous event CRUD, real attendee data, or database details/credentials in responses. This does not satisfy authentication or production readiness.
3. **Implement secure authentication and data ownership.** Configure the established provider, native callbacks, PKCE, protected token storage, API access-token validation, `/me`, and account mapping. Prove two-user isolation and same-user cross-event reference rejection before extending protected workflows. Never carry a development authentication bypass into the business API.
4. **Implement event, company, company-note, and saved-link workflows.** Deliver sign-in → create event → add company/note → review/save manual HTTPS link → restart/refetch → review and explicitly open. Prove persistence, ownership, URL rejection, restrictive deletion, and stale-write handling against MariaDB.
5. **Implement QR scanning and link review.** Add on-device decoding, permissions, one-result capture, camera cleanup, manual fallback, and explicit review/save/open behavior. Verify on real Android devices and deterministic integration fixtures.
6. **Complete automated testing, CI, deployment, and Google Play release preparation.** Add tests with each earlier slice; consolidate verified jobs in GitHub Actions without placeholder commands. Choose hosting and release migration/backup procedures; prepare signing, privacy/data disclosures, and then-current Play requirements. Store publication is not yet performed or authorized by this documentation work.

A milestone needs demonstrable behavior and recorded applicable checks, not just a folder or plan. Document runnable commands only after they work. iOS support and the future features above are outside these initial MVP milestones.

## Open product questions

- Which established provider, onboarding, sign-in lifetime, and logout/revocation experience should launch first?
- What retention, account export, and account deletion experience is required before public launch?
- Which Android device/OS support range and accessibility/performance targets should be validated?
- Should a later release allow HTTP-only event links with a warning? The MVP accepts HTTPS only.
- Does real use justify event-only notes, contacts, applications, reminders, offline capture, or a shared catalog next?
