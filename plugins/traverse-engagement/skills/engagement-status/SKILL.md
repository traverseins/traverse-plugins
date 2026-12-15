---
description: Read a submitted Traverse engagement back — its status, the carrier submissions, quotes, and open tasks. Use when a broker asks what is happening with an engagement or placement, whether the carriers or markets have responded, whether any quotes have come in, what is outstanding or waiting on them, or runs /traverse-engagement:status. Also use to check on an engagement just submitted, to look one up by engagementId, an older engagementRequestId, or the broker's own reference or AMS account id (a metadata search), or to name or change an engagement's broker (assign_broker).
# Entry point is /traverse-engagement:status; this skill is model-invoked only.
user-invocable: false
---

# Traverse engagement status

Reads an existing engagement back from the `traverse-engagements` MCP server:
where the placement stands, which markets have been submitted to, what they have
quoted, and what tasks are open. This is the read half of the workflow the
`engagement` and `create-engagement` skills write.

Requires an authenticated session — call `authenticate` first (see
`traverse-auth`). All tools here are on the remote `traverse-engagements` server.

## 1. Identify the engagement

Read an engagement by its **`engagementId`**: the real engagement id — the `id`
of a `get_engagements` row or of a previous read. The `id` that
`submit_engagement` returned is only provisional until a read confirms it (§2).
An `engagementRequestId` that a submit
made with a plugin version before 1.17.0 returned resolves to the same
engagement. `get_engagement` and `get_engagement_tasks` still accept an
`integrationReferenceId` in its place, but Traverse is retiring that argument:
don't use it. To start from the broker's own reference, search for it instead
(below).

In a Cowork project, read the id out of the project's `engagement.json` rather
than asking the broker for it: `engagementId`, or `engagementRequestId` in a
manifest written before plugin 1.17.0. If the manifest has
`engagementConfirmed: false`, that `engagementId` is the provisional id from the
submit: run *Confirming a submit* (§2) before anything else, and write back what
it finds. A manifest with no `engagementConfirmed` key (plugin 1.17.0) holds a
confirmed id. The same applies to each entry in its `followUps`.

If you have no id, list first: `get_engagements` returns
`{ engagements: [...] }`, newest first, each row the same engagement object
`get_engagement` returns (§3) except that `submission_summary` is `null` and
`documents` is empty. It is automatically scoped to the agencies the broker is
a contact of, and holds at most the newest 200 per agency. Present the
candidates by `insured_org.name` and let the broker pick, then read the chosen
one by its `id`.

**Finding an engagement by the broker's own identifiers.** `get_engagements`
takes a `metadata` filter, `{ key: value }`, and returns every engagement whose
`metadata` matches each entry exactly: `{ "integration_reference_id": "<value>" }`
for the broker's own reference, `{ "ams_account_id": "<id>" }` for the client's
AMS account id. On a `TRAVERSE_SERVICE` key, pass `agencyOrgId` with it. A
metadata value isn't unique, so present the matches and let the broker pick,
then read the chosen one by its `id`. Search only with a value the
broker gives you or a stored record holds — **never construct one to search
with.** A guessed value either misses or, worse, hits somebody else's
engagement. A just-submitted engagement can take a moment to show up in a
metadata search.

> **A reference given with a plugin version before 1.17.0** was sent as
> `integrationReferenceId`, outside `metadata`, so a metadata search won't find
> it. List with `get_engagements` and look for a row whose
> `integration_reference_id` equals it, while Traverse still returns that field,
> or go by the insured's name. Never pass it to `get_engagements` as an
> `integrationReferenceId` filter: once Traverse retires the argument, the
> filter is ignored and the list comes back unfiltered, as if every row matched.

## 2. Right after submit

### The window right after submit

**A just-submitted engagement is not readable yet.** `submit_engagement` queues
the request and answers before any engagement exists; Traverse creates it
asynchronously, which takes tens of seconds. Until then reads fail by design,
with **either** of two codes:

- `engagement_not_found` — nothing has been created for the request yet.
- `engagement_not_ready` — the engagement exists but has no agency resolved yet,
  so access cannot be checked. This one says nothing about your credentials:
  **do not re-authenticate and do not report an auth problem.**

Treat both identically: they are part of *Confirming a submit* below, not a
failure. Say what is happening ("still processing") rather than reporting one.

The submit response is a **prediction** built from the request, not a read of
the engagement: its `processing_status` is always `in_progress`, its
`coverages` are empty, its `insured_org.id` is `null`, and its `agency_org`,
`metadata` and `broker` only repeat what was sent. Nothing in it says whether
Traverse created a new engagement or added the request to one it already had.

**A request may be added to a recent engagement.** When the insured already has
an engagement at this agency (the same website or registration number) that has
had activity in the last 30 days, Traverse adds the request to that engagement
instead of creating another. Each request added this way restarts the 30 days.
Otherwise it creates a new engagement. Only a read tells you which happened.

### Confirming a submit

Every flow that calls `submit_engagement` runs this once the submit has
answered, and `/traverse-engagement:status` runs it again for an id that is
still unconfirmed. Until it succeeds, **never present the provisional id as the
engagement.**

1. **Record the response's `id` as provisional** (in a Cowork project,
   `engagementId` with `engagementConfirmed: false`). Keep the insured
   identifier that was sent and the uploaded `document_id`s and filenames: the
   search in step 4 needs them.
2. **Read it with `get_engagement`.** On `engagement_not_found` or
   `engagement_not_ready`, back off and read again: roughly 5s, 15s and 30s,
   then 60s twice. Tell the broker it is still processing while you wait.
3. **If it resolves, the read's `id` is the engagement id.** Store it in place
   of the provisional one (`engagementConfirmed: true`). It differs from the
   provisional id when the request was added to an existing engagement, and the
   provisional id only resolves for as long as that engagement's session
   lasts, so always keep the one the read returns.
   - If it is one of the ids the flow listed before its submit gate, the
     request was **added to that existing engagement**.
   - Otherwise the engagement is **new**.
4. **If it never resolves, search for it.** The request may have been held or
   failed, or the provisional id was never linked. The same search follows a
   `downstream_failure` from submit, which returns no id at all:
   1. List with `get_engagements`, passing `{ agencyOrgId }` on a
      `TRAVERSE_SERVICE` key.
   2. Keep the rows whose `insured_org` matches the insured: its `domain_name`
      is the website's domain, or its name or registration number matches.
   3. Call `get_engagement` on each of them. List rows carry empty
      `documents`, so the list alone can't tell them apart.
   4. Pick the one whose `documents` hold the uploaded `document_id`s, or
      failing that, their filenames. Store its `id` as in step 3.
   5. If none matches, say the engagement was submitted but **isn't confirmed
      yet**. Keep the provisional id (still `engagementConfirmed: false`), and
      say `/traverse-engagement:status` will check again.

**Take the result from the read, never from the submit response.** Once
confirmed, the read tells you:

- **Whether the request was added to an existing engagement** (step 3). If it
  was, say so, and that the documents were added to it. Don't claim anything
  else about what that engagement kept or changed.
- **Whether `metadata` was stored.** Compare the read's `metadata` with what was
  sent. An engagement keeps the first `metadata` it gets, so on an existing
  engagement a new value can be dropped without an error: if it differs, say the
  AMS id or reference wasn't stored, so a search by it won't find this
  engagement.
- **Who the broker is.** If the read's `broker` isn't the person named at submit,
  say so and offer `assign_broker` (§7).
- **The agency**, on a `TRAVERSE_SERVICE` key: report `agency_org.id` and
  `agency_org.name` (see *`agency_org` and `insured_org` on a read* in §3), and
  verify the filing as `traverse-auth` describes.

### `processing_status`

**Never wait for `processing_status` to finish.** Engagements submitted through
the MCP report no completion signal:

- `null` — no status reported. That is normal for an engagement submitted this
  way. It is not an error and doesn't mean "nothing yet".
- `in_progress` — still working, or, for an engagement submitted through the
  MCP before Traverse's fix for it (TRA-1180), what it reads for good.
- `complete` and `failed` — reported only for engagements created while submit
  used Traverse's REST create (plugin 1.17.0). `failed` means something
  Traverse started could not finish: report it, with the engagement id.

Summarize from `submission_summary` (§3), and when it is `null`, from the
`include` fallback in §3. With no submissions yet, say none have been created
yet. **Don't conclude that no market matched**: nothing reports that
processing has finished.

## 3. Read the engagement

`get_engagement { engagementId }` returns the engagement:
`{ id, processing_status, updated_at, agency_org, insured_org, coverages,
documents, metadata, integration_reference_id, broker, submission_summary }`.
`agency_org` and `insured_org` are organizations, `{ id, name, domain_name,
business_registration_number, business_registration_number_source }`, and
`metadata` holds the broker's own identifiers as sent at submit.

**`agency_org` and `insured_org` on a read.** `get_engagement` can return
`null` for both on an engagement submitted through the MCP, while the
`get_engagements` rows carry them (until Traverse's fix, TRA-1184, ships). On
either key type: when the read's value is set, use it. When it is `null`, take
it from this engagement's row in `get_engagements` (pass `{ agencyOrgId }` on a
`TRAVERSE_SERVICE` key), matched by the confirmed `id`. **Never report a `null`
from `get_engagement` as "no agency" or "no insured".**

`submission_summary` is the right default: `{ count, status, items }`, where
`status` is the furthest-along status among the open submissions and each item
is `{ id, market_org, status, status_changed_at, quote_count,
latest_quote_status }`, oldest first. Summarize it for the broker: which
markets, where each stands, and how many quotes have come in. An item's `id` is
the `submissionId` for §5.

**When `submission_summary` is `null`**, read again with
`include: ["submission_quote_summary"]` and summarize from the `submissions`
list instead: each one's `market_org`, `status`, `quote_count` and
`latest_quote_status`. Traverse withholds the summary on some engagements
submitted through the MCP (until TRA-1180 is deployed) and while an engagement
created through its REST create is `in_progress`. Use `include` on
`get_engagement` only for this fallback and for §6: Traverse plans to move
submissions to separate reads (TRA-1174), so don't add other uses. An empty
`submissions` list means none have been created yet (§2), not that no market
matched.

Submission statuses run `preparing` → `sent` → `under_review` → `quoted` →
`completed`, and any can end `declined` or `closed`. Quote statuses
(`latest_quote_status`) are `received`, `indicated`, `negotiating`, `quoted`,
`bind_requested`, `bound`, `closed` and `expired`. Report them as given.

### Optional joins

`include` adds a `submissions` list to the engagement, each submission in full,
oldest first. Supported tokens — anything else is `validation_failed`:

| Token | Adds |
| --- | --- |
| `submissions` | Each submission in full: `id`, `status`, `status_changed_at`, `market_org`, `underwriter_contact`, `coverages`, the requested dates, `included_documents` / `pending_documents` / `response_documents`, any declination or closure reason, and `created_at` / `updated_at` |
| `submission_quote_summary` | The same, plus `quote_count` and `latest_quote_status` on each |
| `submission_quotes` | The same, plus `quotes`, every quote in full — **unbounded**, see below |

`tasks` and `submission_ddi_content` are no longer joins and are refused: read
tasks with `get_engagement_tasks` (§4), and one submission's extracted values
with `get_submission` (§5).

## 4. Tasks

`get_engagement_tasks { engagementId, status? }`
returns `{ engagementId, tasks }`, each task as
`{ taskId, title, details, status, assignedTo: {name, email}, createdAt,
updatedAt, origin, sourceType, sourceId }`.

- `status` filters on `OPEN`, `IN_PROGRESS`, `AWAITING_RESPONSE`, `RESOLVED`,
  `CANCELLED`.
- `updatedAt` is the change-detection field, and it is **null until the task is
  first modified** — a null means "untouched since creation", not "no data".
  `createdAt` never moves. So a task's last activity is `updatedAt` when set and
  `createdAt` otherwise; use that when ordering or reporting "most recent".
- `origin` is a one-sentence statement of what email or actor initiated the task
  (null on older tasks).
- `sourceType` / `sourceId` name the domain object the task came from — e.g.
  `QUOTE` plus the quote id for subjectivity tasks.

> **The `engagementId` it returns is the *resolved* one.** Pass an older
> `engagementRequestId` and you get the **real** engagement id back — they will
> not match, and that is not an error. In a Cowork project whose
> `engagement.json` holds only an `engagementRequestId`, write the real id into
> its `engagementId` the first time a read returns it.

Identify the engagement by its `engagementId`, exactly as for `get_engagement`
(§1). To start from the broker's own reference, find the engagement with a
metadata search first.

Open tasks are usually what the broker actually wants: what is waiting on them.

## 5. Drill into a submission

- `get_submission { submissionId }` — the full submission record (orgs,
  coverage/LOBs, status, materials, timestamps) plus a `quote_summary` rollup
  `{ quote_count, latest_quote_id, latest_status, premium,
  latest_quote_updated_at }`.
  - `premium` is the carrier's premium **as stated — a plain string**, not a
    `{ amount, currency }` object. Report it verbatim; do not parse it into
    parts or reformat it.
  - `latest_status` is one of `RECEIVED`, `INDICATED`, `NEGOTIATING`, `QUOTED`,
    `BIND_REQUESTED`, `BOUND`, `WITHDRAWN`, `EXPIRED`.
  - `latest_quote_updated_at` is the rollup's change-detection field.
- `get_submission_quotes { submissionId }` — the full quotes, with identifying
  context. A submission with nothing extracted yet returns an empty `quotes`
  array.

`submissionId` is the composite `<engagementId>:<sqid>`, exactly as it appears
as `id` in `submission_summary.items` or `submissions` — do not construct it by
hand. `get_submission` keeps its own record and vocabulary: its
`quote_summary.latest_status` is uppercase (`QUOTED`) where the engagement's
summary says `quoted`.

## 6. Checking back over time

To detect what moved since a previous read:

1. `get_engagement` with `include: ["submissions"]` and compare each
   submission's `updated_at` against the last read. For a quick check,
   `submission_summary` alone shows each submission's `status`,
   `status_changed_at` and `quote_count`.
2. `get_engagement_tasks` and compare each task's `updatedAt` against the last
   read — a task is new if its `taskId` was absent before, and changed if
   `updatedAt` differs, **including a null that has become a timestamp**. That
   transition is a task's first modification, so treating null as "nothing to
   compare" silently misses it.
3. Only for a submission whose timestamp changed, call `get_submission_quotes`.

Compare against the *previous read*, not against wall-clock time. Both fields
are server-set, and nothing guarantees a read happens on any schedule.

**Never poll with `include: ["submission_quotes"]`.** It is unbounded and there
is no pagination, so the payload grows with every quote on the engagement.

The engagement payload's own `updated_at` is when the engagement last saw
broker-visible activity (a submission or task created or updated, or a
lifecycle change). It says *that* something moved, not what, so the diff still
goes through submissions and tasks. A null there means unknown, not "never
updated".

## 7. Naming or changing the broker

`assign_broker { engagementId, broker: { name, email } }` names the person who
owns the engagement. Use it when the broker asks to hand the engagement to
someone else, or when a read after a submit shows a broker other than the person
named (§2).

**Call it only on a confirmed id**, after a read (§2). Until the engagement can
be read, `assign_broker` answers `engagement_not_found` or `not_authorized`.
Decide from that read: if the request was added to an existing engagement, that
engagement's `id` is the target.

It is a write with consequences, so confirm it in one line first, with the name
and email: *"Make Jane Doe (jane.doe@agency.com) the broker on Acme's
engagement? Traverse adds that person to your agency if they aren't on it. Say
yes."* The person follows the rules in `traverse-auth`: a real person at the
agency, with their own work address, typed by the broker. `assign_broker` adds
them to the agency as an active user if they aren't one (no invitation is
sent).

If a read shows `broker.status: "integration"`, another integration filed the
engagement without a broker. Report it as having no broker assigned, and offer
`assign_broker` to name one.

- `engagementId` is the real engagement id. For an older `engagementRequestId`,
  read the engagement first and use the `id` it returns.
- It returns the engagement with `broker.status: "assigned"`. A
  `broker_not_assignable` means that person can't act for the agency (see the
  `engagement` skill's Errors table).

## Field casing differs by tool

This will bite otherwise:

- `get_engagement` and `get_engagements` return Traverse's partner shapes, in
  **snake_case** — `id`, `insured_org`, `processing_status`, `updated_at`, and
  on submissions `market_org`, `status_changed_at`, `created_at` / `updated_at`.
- `get_engagement_tasks` is **camelCase** — `engagementId`, `taskId`,
  `createdAt`, `updatedAt`.
- `get_submission` and `get_submission_quotes` return their own records, with
  uppercase quote statuses and `market_name` as a plain string.

Read the shape the tool actually returned; do not normalize one into the other
and then read the wrong key back.

## Errors

Failures use the standard envelope — see the **Errors** table in the
`engagement` skill. The ones that matter most here:

- `engagement_not_found` — expected for a while after submit (§2), and on a
  provisional id that was never confirmed: run *Confirming a submit*, including
  its search, rather than reporting a wrong id.
- `engagement_not_ready` — **also expected after submit** (§2). The
  engagement has no agency resolved yet, so access cannot be checked. It is
  about the engagement, not the broker's credentials — back off and retry, do
  not re-authenticate, and do not tell the broker their access is wrong.
- `submission_not_found` — the `submissionId` is wrong. Copy it verbatim from
  the submissions list (§5); a hand-built one will not resolve.
- `not_authorized` — the engagement belongs to an agency this key can't read,
  or the key lacks Traverse's engagements grant (see `traverse-auth`). Do not
  retry; say so.
- `rate_limited` — reads are rate limited. Back off; this is the usual
  consequence of polling too eagerly.

## Guidance

- Summarize in plain language: where the placement stands, who has responded,
  what is outstanding. Do not dump the raw payload unless asked.
- Quote figures, limits, and premiums are financial data — report them as the
  tool returned them, and do not compute or infer values it did not provide.
- In a Cowork project, write the snapshot into `notes/` so successive checks can
  be compared.
