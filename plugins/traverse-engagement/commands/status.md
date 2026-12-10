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
   (the `id` `submit_engagement` returned, or one from `get_engagements`); an
   older `engagementRequestId` still resolves. In a Cowork project, read it from
   `engagement.json` (`engagementId`, or `engagementRequestId` in a manifest from
   before plugin 1.17.0). With no id, list candidates with `get_engagements`, or
   search by the broker's own reference or AMS account id with its `metadata`
   filter (`integration_reference_id`, `ams_account_id`), and let the broker
   pick.
3. **Read it.** `get_engagement` for the engagement: `processing_status`, and
   `submission_summary`, one item per market with its status and quote count.
   Add `include: ["submissions"]` when you need each submission's `updated_at`
   to see what moved since a previous check.
4. **Tasks.** `get_engagement_tasks` with the same `engagementId`. Lead with
   what is open and waiting on the broker.
5. **Drill down** only where it matters: `get_submission` for one submission's
   detail and quote rollup, `get_submission_quotes` for the full quotes. Never
   pull quotes for every submission just to summarize.
6. **Report.** Plain language: where the placement stands, who has responded,
   what is outstanding.

If the engagement was just submitted, `processing_status: "in_progress"` (and a
`null` `submission_summary`) means Traverse is still processing it, and for a
few seconds **both `engagement_not_found` and
`engagement_not_ready`** are possible. Treat them the same: back off (~5s, 15s,
30s) and retry before reporting a problem. `engagement_not_ready` is about the
engagement, not the broker's credentials — do not re-authenticate on it.

To name or change the engagement's broker, use `assign_broker` as the
`engagement-status` skill describes, after a one-line confirmation.
