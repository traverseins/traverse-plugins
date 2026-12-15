---
description: Create a Traverse insurance placements engagement end-to-end — gather client details, recommend coverages from documents, upload supporting files, and submit.
argument-hint: [client name or short objective]
---

# Create a Traverse engagement

Run the full engagement workflow for the broker. Use the `engagement` skill to
orchestrate, the `coverage-analysis` skill for recommendations, and the
`document-upload` skill for file uploads. Follow `traverse-auth` for
credentials and `traverse-conventions` for formatting.

Starting context (optional): **$ARGUMENTS**

Work through these steps, pausing for input where needed:

1. **Authenticate.** Ask for a short `work_description`, then call
   `authenticate`. Required before any other tool. Keep the `role` it returns:
   it decides the broker and agency (`traverse-auth`).
2. **Gather inputs.** First the broker's `name` + work `email`, typed by the
   broker or already given in this session (never the key's own identity from
   `authenticate`), and on a `TRAVERSE_SERVICE` key the agency's `agencyOrgId`,
   typed by the user; none of them inferred. Then client `name` (+ optional AMS
   account id, sent as `metadata.ams_account_id`), one insured
   identifier — the **website URL** (`insuredWebsite`), or
   `businessRegistrationNumber` + `businessRegistrationNumberSource` when there
   is no website or the site is shared with another insured (take it from a
   document or from the broker; never infer a domain or guess a kind), placement
   objectives (free text), coverage lines of interest, `targetEffective` and
   `respondBy` dates when the broker has them (ISO `YYYY-MM-DD`; optional, never
   guessed), and the document set — client
   documents plus the agency benchmark (defaults to
   `$TRAVERSE_COVERAGE_BENCHMARK`, overridable).
3. **Analyze coverage.** Produce recommended `coverages` (`{ line, limit }`),
   retentions/deductibles, T&C flags, and a `brokerNotes` block.
4. **Review gate.** First list the agency's engagements with `get_engagements`
   (`{ agencyOrgId }` on a service key), keep their ids, and flag any that looks
   like this insured: Traverse may add this submission to an engagement that
   has had activity in the last 30 days.
   Present the recommendations and notes, the broker's name and work email, and
   the `agencyOrgId` on a service key; get explicit broker approval or edits. Do
   not proceed without sign-off.
5. **Upload documents.** For each file: `stage_file` (local path, or a small
   connector file relayed as base64) → `get_upload_target` (always pass
   `sizeBytes`) → `upload_file` (the target's `upload_url` as `uploadUrl`, or
   multipart `parts` as returned) → `upload_complete` (with `parts` for
   multipart). Collect each `document_id`.
6. **Submit.** Call `submit_engagement` with `broker` (with `agencyOrgId` on
   a service key only), `client` (`{ name }` only), approved `coverages`,
   `respondBy` and `targetEffective` when given, `documentIds`, the insured
   identifier gathered in step 2 (`insuredWebsite`, **or**
   `businessRegistrationNumber` + `businessRegistrationNumberSource` — neither,
   or a number with no kind, fails with `insured_unidentified`), and
   `brokerNotes`. Add `metadata` only with what the broker gave:
   `"ams_account_id"` for an AMS account id, `"integration_reference_id"` for
   their own reference — **never invent either**, and never send the
   `integrationReferenceId` argument. Call it **once** per approval and never
   retry it on your own; after a `downstream_failure` it may or may not have
   been queued, so tell the broker and search (step 7).
7. **Confirm and report.** The response's `id` is provisional: Traverse creates
   the engagement asynchronously. Confirm it with a read, searching if it
   never resolves, as *Confirming a submit* in `engagement-status` §2
   describes, and keep the `id` the read returns. Take every result from that
   read: if the id was among those listed in step 4, say Traverse added this to
   that engagement; if the read's `metadata` isn't what you sent, say the AMS
   id or reference wasn't stored; if its `broker` isn't the person named, say
   so and offer `assign_broker`; on a service key, verify the agency from the
   read (`traverse-auth`). If nothing confirms it, say it was submitted but
   isn't confirmed yet. Summarize what was submitted, say Traverse is now
   processing it, and offer `/traverse-engagement:status` or
   `finalize_session`.
