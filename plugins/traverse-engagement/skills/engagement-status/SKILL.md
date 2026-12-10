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
that `submit_engagement` returned, or the `id` of a `get_engagements` row or of
a previous read. An `engagementRequestId` that a submit
made with a plugin version before 1.17.0 returned resolves to the same
engagement. `get_engagement` and `get_engagement_tasks` still accept an
`integrationReferenceId` in its place, but Traverse is retiring that argument:
don't use it. To start from the broker's own reference, search for it instead
(below).

In a Cowork project, read the id out of the project's `engagement.json` rather
than asking the broker for it: `engagementId`, or `engagementRequestId` in a
manifest written before plugin 1.17.0.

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

`submit_engagement` creates the engagement before it answers, so the `id` it
returns can be read straight away. Traverse then reads the documents, matches
the coverages to lines of business and creates the submissions, and
`get_engagement` reports how far it has got in `processing_status`:

- `in_progress` — still working. `submission_summary` stays `null` until the
  submissions exist, so say Traverse is still processing, not that no market
  was found.
- `complete` — finished. An engagement no market matched also ends here, just
  with no submissions.
- `failed` — something Traverse started could not finish. Report it, with the
  engagement id.

A read in the first seconds can also fail with **either** of two codes:

- `engagement_not_found` — the engagement isn't readable yet.
- `engagement_not_ready` — the engagement exists but has no agency resolved yet,
  so access cannot be checked. This one says nothing about your credentials:
  **do not re-authenticate and do not report an auth problem.**

Treat both identically. Retry with backoff — roughly 5s, then 15s, then 30s —
before telling the broker anything is wrong. Say what is happening ("still
processing") rather than reporting a failure. If it still fails well past that,
stop and report it as a Traverse-side problem, giving the engagement id.

## 3. Read the engagement

`get_engagement { engagementId }` returns the engagement:
`{ id, processing_status, updated_at, agency_org, insured_org, coverages,
documents, metadata, integration_reference_id, broker, submission_summary }`.
`agency_org` and `insured_org` are organizations, `{ id, name, domain_name,
business_registration_number, business_registration_number_source }`, and
`metadata` holds the broker's own identifiers as sent at submit.

`submission_summary` is the right default: `{ count, status, items }`, where
`status` is the furthest-along status among the open submissions and each item
is `{ id, market_org, status, status_changed_at, quote_count,
latest_quote_status }`, oldest first. Summarize it for the broker: which
markets, where each stands, and how many quotes have come in. An item's `id` is
the `submissionId` for §5.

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

`assign_broker { engagementId, broker: { name, email }, onlyIfIntegrationOwned? }`
names the person who owns the engagement. Use it when a submit came back with
`broker.status: "integration"` (no broker was named, so nothing goes to a broker
or a market yet), or when the broker asks to hand the engagement to someone
else.

It is a write with consequences, so confirm it in one line first, with the name
and email: *"Make Jane Doe (jane.doe@agency.com) the broker on Acme's
engagement? Traverse adds that person to your agency if they aren't on it. Say
yes."* The person follows the rules in `traverse-auth`: a real person at the
agency, with their own work address, typed by the broker. Traverse adds them to
the agency as an active user if they aren't one (no invitation is sent), and
naming a person on an engagement no person owned releases it: its plan goes to
them and market work proceeds.

- Pass `onlyIfIntegrationOwned: true` when the point is to fill an empty broker
  slot. If someone has already been assigned, the call fails with
  `broker_changed` and changes nothing; read the engagement and ask the broker
  before replacing that person.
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

- `engagement_not_found` — possible for a few seconds right after submit (§2);
  otherwise the id is wrong.
- `engagement_not_ready` — **also possible right after submit** (§2). The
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
