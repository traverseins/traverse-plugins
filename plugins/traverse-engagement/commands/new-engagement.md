---
description: Start a NEW Traverse engagement in a Cowork project — create a working directory, pull the client's materials in from connected sources and local files, analyze coverage, upload, and submit.
argument-hint: [client name or short objective]
---

# New Traverse engagement (Cowork project)

Run the `create-engagement` skill to stand up a project working directory for the
engagement, gather the client's materials into it, then analyze coverage, upload
the documents, and submit. Use `coverage-analysis` for recommendations and
`document-upload` for the uploads. Follow `traverse-auth` for credentials and
`traverse-conventions` for formatting.

Starting context (optional): **$ARGUMENTS**

Work through the `create-engagement` phases, pausing for input where needed:

1. **Authenticate** — short `work_description`, then `authenticate`. Keep the
   `role`. Collect the broker's `name` + work `email` from the user, and on a
   `TRAVERSE_SERVICE` key the agency's `agencyOrgId` too (never inferred, never
   the key's own identity; see `traverse-auth`).
2. **Create the project** — `engagements/<client-slug>-<targetEffective>/`
   (today's date when there is no `targetEffective`), with `documents/`,
   `benchmark/`, `artifacts/`, `notes/` + an `engagement.json` manifest.
3. **Acquire materials** into the project — local drag-drop, Google Drive,
   OneDrive/SharePoint, Gmail/Outlook attachments, Salesforce (`sf`), and the
   agency benchmark. Confirm before downloading from any share/mailbox.
4. **Analyze coverage** — recommended `coverages`, retentions, T&C, `brokerNotes`.
5. **Review gate** — explicit broker sign-off on coverage (showing the broker,
   and the `agencyOrgId` on a service key); never submit without it. Also show the full
   list of documents to upload and get the broker's approval of it, which is
   mandatory, before anything is uploaded.
6. **Upload** the approved documents (`stage_file` → `get_upload_target` →
   `upload_file` → `upload_complete`); record each `document_id`.
7. **Submit** — first list the agency's engagements (`get_engagements`) and
   keep their ids; flag any that looks like this insured at the submit gate.
   Then `submit_engagement` with `broker` (plus `agencyOrgId` on a service key
   only), `client` as `{ name }`, and one insured identifier from
   `engagement.json` or the documents: `insuredWebsite`, **or**
   `businessRegistrationNumber` + `businessRegistrationNumberSource` (both, or it
   is rejected). Ask the broker rather than inferring a domain or guessing a
   kind. The broker's own identifiers go in `metadata`, only if they supplied
   them: `ams_account_id` and `integration_reference_id`; **never invent
   either**, and never send the `integrationReferenceId` argument.
   Call it once per approval, never retrying on your own. Record the returned
   `id` as `engagementId` in `engagement.json` with `engagementConfirmed:
   false`: it is provisional until a read confirms it.
8. **Confirm** — read the engagement back as *Confirming a submit* in
   `engagement-status` §2 describes (searching if the id never resolves),
   overwrite `engagementId` with the `id` the read returns and set
   `engagementConfirmed: true`. From that read: if the `id` was already
   listed, say Traverse added this to that engagement; if its `metadata` isn't
   what you sent, say the AMS id or reference wasn't stored; if its `broker`
   isn't the person named, offer `assign_broker`. On a service key, verify the
   agency (`traverse-auth`). If nothing confirms it, say so and leave it to
   `/traverse-engagement:status`. Summarize what was submitted, including any
   documents the broker left out (which can still be added), say Traverse is now
   processing it, and offer `/traverse-engagement:status` to check on it.
