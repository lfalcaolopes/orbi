# Orbi API contract

Approved for the first release. The [requirements](requirements.md) and [domain model](domain.md) define product behavior. The examples use illustrative IDs.

## Boundaries

Use HTTPS JSON under `/v1`. HTTP carries all reads and commands. The server owns recurrence, eligibility, ordering, timestamps, and history. Clients own focus and navigation.

Use opaque string IDs, camelCase fields, UTC RFC 3339 instants, local dates as YYYY-MM-DD, local times as HH:mm and IANA time zones. Omitted PATCH fields stay unchanged. Null clears a nullable field. Reject unknown input fields. Never accept an owner or action source from a request body. Use shared Zod schemas to produce OpenAPI and validate examples during implementation.

## Access

- **PWA.** Sign in with Google OpenID Connect using authorization code, PKCE, state and nonce. Only the configured owner may sign in. Check issuer, audience, signature, expiry and verified email against the configured address on first login, then bind the Google subject. No public registration or Google data access. Request only openid and email.
- Serve browser API and callback requests through a same-origin `/v1` proxy on the PWA host. Use a random opaque session ID in a Secure, HttpOnly, SameSite=Lax, host-only cookie with Path=/ and a 30-day lifetime. Validate Origin and a session-bound CSRF header on browser writes. Disable caching of authenticated responses at the proxy and in the service worker. Clear local user data at logout.
- **ESP32.** Issue one revocable opaque bearer token per device from the authenticated PWA. Show it once, provision it locally, and store only its hash on the server. Grant only `queue:read` and `occurrences:complete`. No interactive renewal. Replace a lost token by issuing another and revoking the old one. Use the direct HTTPS API with certificate validation.
- **Future agents.** Use separate scoped credentials, defaulting to read-only. Defer agent enrollment and MCP. Never share a device token.
- Scope every lookup to the authenticated owner. Redact secrets, cookies and task content from logs. Rate-limit sign-in and commands per principal or IP. Revoke sessions and device access server-side.

All paths below are relative to `/v1`. Only queue reads and completion are available to devices. Other authenticated routes require the owner's browser session.

| Method and path | Contract |
| --- | --- |
| GET /auth/google | Redirect to Google. Allow only local return paths. |
| GET /auth/google/callback | Verify login, rotate the session and redirect to the PWA. |
| GET /session | Return user ID, display name if available, CSRF token and expiry. |
| DELETE /session | Revoke current session and clear cookie. |
| GET /devices | List ID, name, creation and revocation times, never tokens. |
| POST /devices | Accept name and return ID, name and token once. |
| DELETE /devices/{id} | Revoke access immediately for subsequent requests. |
| GET or PATCH /settings | Read or change timeZone and dayStartsAt (default 05:00). Preserve historical instants. |

## Tasks and routines

| Method and path | Contract |
| --- | --- |
| GET /today | Return available occurrences and later items in the current local cycle, plus serverTime, revision and nextChangeAt. |
| GET /tasks | List definitions independently of availability. Optional kind (oneOff or routine) and status (active, paused or ended). |
| POST /tasks | Create from title alone or include description, priority, availableAt, dueAt or recurrence. Return the task and first occurrence if known. |
| GET or PATCH /tasks/{id} | Read or edit title, description and priority. Allow availableAt and dueAt for a single open one-off. |
| DELETE /tasks/{id} | Soft-delete the task, cancel outstanding occurrences and preserve history. |
| PUT /tasks/{id}/recurrence | Set or replace the complete rule. Adding a rule converts a one-off. |
| DELETE /tasks/{id}/recurrence | Convert to a one-off, keeping outstanding obligations. |
| POST /tasks/{id}/pause, /resume or /end | Change routine state. End stops generation permanently. |
| PUT /tasks/{id}/position | If manual ordering is adopted, accept beforeTaskId in the same priority group. Null moves to the end. |
| GET /history | Filter by taskId, occurrenceId, type, from (inclusive) and to (exclusive). Return newest events first with ID, type, source, effectiveAt and recordedAt. |

Lists of definitions and events use opaque cursor pagination with limit 50 by default and 100 maximum. Return items and nextCursor, null at the end. Task responses include id, version, title, description, priority, status and nullable recurrence. A title must contain non-whitespace text. Default priority is none. A missing date means available now without a deadline. Use recurrence.startsAt for routines instead of one-off dates.

Example routine creation with illustrative limits

```json
{
  "title": "Refill water bottle",
  "priority": "high",
  "recurrence": {
    "type": "intraday",
    "startsAt": "2026-12-16T08:00:00Z",
    "endsAt": null,
    "overduePolicy": "expire",
    "config": { "intervalMinutes": 240, "maxOccurrences": 3, "cutoffTime": "20:00" }
  }
}
```

Use a discriminated rule schema. The policy is expire, keepOne or accumulate. Only schedules with independent slots can accumulate. An interval after completion cannot create a backlog while open.

| Type | Configuration |
| --- | --- |
| calendar | unit (day, week, month), positive interval, optional weekdays (ISO 1–7), dayOfMonth (1–31) and time. Clamp missing month days to the last day. |
| afterCompletion | Positive intervalDays, measured in local calendar days from completion. |
| fixedTimes | Unique local times and optional weekdays. Treat each time as a separate slot. |
| intraday | Positive intervalMinutes, optional positive maxOccurrences and optional cutoffTime. Start at the cycle boundary and allow no repeat past the cutoff. |

Pause suspends new slots without creating a backlog on resume. Pause and end preserve existing obligations. Editing or converting reconciles old slots first. A pending one-off converted to a routine counts as its first obligation. Do not duplicate it.

## Queue and time

`GET /queue?limit=16` returns only available occurrences. The default page size matches the current firmware buffer. It is not a cap on obligations. Return a complete ordered snapshot for small queues and a cursor for additional pages. A device can fetch the page containing its selection with `focusId` instead of a cursor. Fall back to the first page if that ID disappeared. Supply the previously visible successor as focusId after completion when known.

```json
{
  "revision": "84",
  "serverTime": "2026-12-16T12:00:00Z",
  "nextChangeAt": "2026-12-16T16:00:00Z",
  "total": 1,
  "offset": 0,
  "nextCursor": null,
  "items": [
    { "occurrenceId": "occ_feb", "version": 2, "title": "Issue invoice", "period": "2026-02", "overdue": true }
  ]
}
```

Use a nullable period label to distinguish accumulated entries. Keep the period legible on the two-row display. Count occurrences, wrap at the end and preserve focus by occurrenceId across refreshes. Bind cursors to the queue revision. Return 409 stale_cursor on change and restart with focusId. Proposed order is priority, manual task position, scheduled time and occurrence ID. Manual ordering relative to overdue tasks remains subject to validation.

For /today, return available and later arrays. Include taskId, title, priority, availableAt, dueAt, postponedUntil and overdue. Persisted entries carry occurrenceId and version. A projected later slot has null occurrenceId and version and cannot be acted on. Include postponed items when they return this cycle.

Reconcile elapsed slots before reads and commands that depend on them. Use server time and the owner's local cycle. Return the earliest relevant change across all pages, including availability, postponement expiry, overdue transitions, expiration and cycle rollover. Return null if none is known. Clients schedule one refresh relative to serverTime, refresh on wake or resume and retry failed reads with backoff. No periodic database scan is needed.

## Commands and retries

POST to `/occurrences/{occurrenceId}/{action}`. Each command includes the displayed occurrence version and an `Idempotency-Key` header generated once per user intent. A retry reuses the same key and payload. Never address the current queue position or a task ID.

| Action | Additional fields | Effect |
| --- | --- | --- |
| complete | None | Complete only an available occurrence. |
| postpone | until (future instant) | Hide until that instant. Reject postponement beyond expiration. |
| skip | None | Close this occurrence without a completion. Preserve the rule. |
| undo-completion | None | Reopen the selected completion and apply the domain undo rules. |

Calendar and fixed-time routines advance to their next slot. For afterCompletion use the skip time as the next interval anchor without recording a completion. For intraday stop repeats until the next cycle. Undo is offered from history using the current completed version.

Example completion

```http
POST /v1/occurrences/occ_feb/complete
Idempotency-Key: 55bcb2e4-92bb-4c62-b485-a26d25a65484
Content-Type: application/json

{"version":2}
```

```json
{
  "occurrenceId": "occ_feb",
  "version": 3,
  "status": "completed",
  "completedAt": "2026-12-16T12:01:00Z",
  "revision": "85"
}
```

Apply idempotency to task creation and domain writes too. Scope keys to the authenticated client, method and path. Replay the original result for the same request before checking versions. Reject changed payloads under the same key. Keep receipts for at least 24 hours. After that window, refresh before retrying an uncertain creation. Increment versions on every change including undo, so a delayed completion cannot reapply after receipt expiry. Use If-Match with the task version for edits, rule changes, ordering and deletion.

In one transaction, reconcile, check eligibility and version, apply the action, record history, generate any successor, advance the revision and save the receipt. Enforce unique schedule slots. If two clients complete the same version, only one succeeds. Refresh the queue after success or conflict.

## Refresh policy

While active, request a fresh snapshot at the earlier of the polling deadline (initially 30 minutes) and the next known change. Combine coincident refreshes. Pause periodic reads while the display is off or the PWA is hidden. Refresh on wake, foreground, reconnect and after local changes. The PWA remains usable at any hour.

Keep the last successful snapshot on transient failure and retry with backoff. Clear protected data on revocation. Ignore out-of-order responses. Server-side version and availability checks protect against actions on stale items. Refresh on conflict without applying the action to another occurrence.

## Errors and acceptance checks

Use 200 for reads and commands, 201 for creation and 204 for deletion. Return JSON errors such as `{"error":{"code":"not_available","availableAt":"2026-12-16T16:00:00Z"}}`. Clients branch on code. Use 400 for malformed input, 401 for invalid credentials, 403 for missing permission, 404 for unknown or unowned resources, 409 for state conflicts, 412 for stale If-Match, 422 for invalid fields and 429 with Retry-After for throttling.

Before release, verify these cases against both clients where applicable.

- A title-only task appears immediately. An early or postponed completion returns 409 without changing history.
- A lost completion response followed by a retry produces one event and at most one successor. A late retry after undo cannot complete it again.
- After three missed cycles, all three overdue policies match the domain examples. Completing February leaves January and March intact.
- With the PWA closed, the display refreshes at the scheduled instant. A newly available item before the selection leaves focus unchanged.
- Navigate past item 16 and wrap. Change the queue between pages and recover the selection.
- Revoke one device, resume after a missed poll and verify that no other client's access changes.
