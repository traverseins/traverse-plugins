---
description: Check on a submitted Traverse engagement — where the placement stands, which markets have responded, what quotes have come in, and what tasks are open.
argument-hint: [client name, engagementId, or your own reference]
---

# Traverse engagement status

Read a submitted engagement back. Use the `engagement-status` skill to do the
work, `traverse-auth` for credentials, and `traverse-conventions` for output
formatting.

What to check (optional): **$ARGUMENTS**

1. **Authenticate.** Short `work_description`, then `authenticate`.
2. **Identify the engagement** by its `engagementId`: the real engagement id
   (one a read returned, or one from `get_engagements`); an older
   `engagementRequestId` still resolves. In a Cowork project, read it from
   `engagement.json` (`engagementId`, or `engagementRequestId` in a manifest from
   before plugin 1.17.0). If the manifest says `engagementConfirmed: false`, the
   id is the provisional one from the submit: run *Confirming a submit* in
   `engagement-status` §2 first, including its search, and write back the id it
   finds (no `engagementConfirmed` key means a confirmed 1.17.0 id). With no id, list candidates with `get_engagements`, or
   search by the broker's own reference or AMS account id with its `metadata`
   filter (`integration_reference_id`, `ams_account_id`), and let the broker
   pick.
3. **Read it.** `get_engagement` for the engagement, and summarize from
   `submission_summary`, one item per market with its status and quote count.
   When it is `null`, read again with `include: ["submission_quote_summary"]`
   and summarize from `submissions`. Never wait for `processing_status`: on an
   engagement submitted through the MCP it is `null` (no status reported) or
   `in_progress` for good. Add `include: ["submissions"]` when you need each
   submission's `updated_at` to see what moved since a previous check.
4. **Tasks.** `get_engagement_tasks` with the same `engagementId`. Lead with
   what is open and waiting on the broker.
5. **Drill down** only where it matters: `get_submission` for one submission's
   detail and quote rollup, `get_submission_quotes` for the full quotes. Never
   pull quotes for every submission just to summarize.
6. **Report.** Plain language: where the placement stands, who has responded,
   what is outstanding. If `get_engagement` returns `agency_org` or
   `insured_org` as `null`, take it from the engagement's `get_engagements`
   row; never report it as "no agency" or "no insured".

If the engagement was just submitted, it is not readable yet: Traverse creates
it asynchronously, in tens of seconds, and until then **both
`engagement_not_found` and `engagement_not_ready`** are expected. Treat them
the same: back off (~5s, 15s, 30s, then 60s twice) and retry before reporting a
problem, saying it is still processing. If it never resolves, search for it as
`engagement-status` §2 describes. `engagement_not_ready` is about the
engagement, not the broker's credentials — do not re-authenticate on it. With
no submissions yet, say none have been created yet, not that no market matched.

To name or change the engagement's broker, use `assign_broker` as the
`engagement-status` skill describes, after a one-line confirmation.
