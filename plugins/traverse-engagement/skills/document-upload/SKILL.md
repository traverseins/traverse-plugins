---
description: Upload a supporting document to Traverse. Stage the source (a local file, or a small connector file relayed as base64) with the local file mover, then get_upload_target → upload the bytes (single PUT or multipart parts) → upload_complete. Use when uploading client documents or a coverage benchmark for a Traverse engagement, or when handling stage_file / get_upload_target / upload_file / upload_complete. Also defines the broker's approval of the upload list that `create-engagement` and `prep-for-portals` run before a batch, and how a file is added later: one the broker left out, or any file for an engagement that is already submitted.
---

# Traverse document upload

Uploads each supporting document with the **local `traverse-engagement-files`**
MCP server (a bytes-mover that never sees your Traverse credentials) plus the
remote `traverse-engagements` tools. The remote server decides single vs.
multipart from the file size; the local `upload_file` tool handles either. Two
tools live locally (`stage_file`, `upload_file`); the rest are remote.

Requires an authenticated session (see `traverse-auth`).

## Approving the upload list (batch flows)

`create-engagement` and `prep-for-portals` upload a whole set of files rather than
one the broker just named. Each runs this **once per batch, at its own review or
confirmation step, before the first `stage_file`**, and not again when the
per-document flow below begins. `engagement` does not run it.

1. **Start from everything available.** The candidate list is every file the flow
   has gathered. Don't pre-trim it by what you think the markets need.
2. **Show the whole list and get explicit approval.** Number the files, each with
   its name and where it came from, and say that approving uploads them to
   Traverse. Ask one question that a plain "yes" answers, such as *"Upload these
   N files? Say yes, or name any to leave out."* The approval is **mandatory**:
   until the broker has answered it, nothing is staged or uploaded. An answer to a
   different question, such as a coverage sign-off, doesn't count.
3. **Show the list again after any change.** If the broker leaves files out, puts
   a left-out file back, or adds one, apply it, show the whole updated list, and
   ask again. Only a yes to the list as last shown ends this step. If a name could
   mean two files ("the financials"), ask which.
4. **Upload the approved list and nothing else.** It is the only list the
   per-document flow below works from. Don't rebuild it from the folder or the
   conversation, and don't put a left-out file back yourself: it returns only when
   the broker asks (see *Adding a left-out file later*).
5. **Say what was left out, and that it can still be added.** Name each left-out
   file in the final report instead of dropping it silently, for example *"3 of 4
   documents uploaded; financials.xlsx left out at your request. Say the word and
   I'll add it."*
6. **Nothing to upload.** If the list is empty, or the broker leaves everything
   out, say so and ask whether to carry on without documents before anything is
   submitted.

## Adding a left-out file later

The broker can ask for a left-out file by name at any point. That request names the
file, so it needs no second pass over the whole list. It still needs the
confirmation for the step it triggers. What to do depends on how far the run has
got:

- **Before any upload has started.** The file goes back on the list (step 3 above).
- **Uploaded, not yet submitted** (the submit gate in `create-engagement`). Run the
  per-document flow below for the file, add its `document_id` to the ones being
  submitted, and show the submit summary again, with the new count, for a fresh
  "yes".
- **Already submitted.** Traverse keeps one engagement per agency and insured:
  calling `submit_engagement` again for the same insured returns the engagement it
  already made, adds any new `documentIds` to it, and processes it again. That is
  how a late file goes in, and the same route serves any file a broker wants to
  add to a submitted engagement, in any flow.
  1. **Confirm it in one line**, such as *"Add financials.xlsx to Acme's
     engagement? This uploads it to Traverse and adds it to the engagement, which
     Traverse then processes again. Say yes."* Wait for the yes.
  2. **Upload the file** with the per-document flow below.
  3. **Call `submit_engagement` again.** Send the first request's `broker` (with
     `agencyOrgId` on a service key), `client`, `coverages`, insured identifier,
     `brokerNotes` and `metadata` unchanged, with `documentIds` holding **only the
     files being added**. Leave out `respondBy` and `targetEffective`. Traverse
     finds the engagement by agency and insured, so the insured identifier
     (`insuredWebsite`, or the registration number pair) must be exactly the one
     first sent: a different one opens a second engagement. Everything else
     resent here changes nothing, because Traverse fills only what the engagement
     lacks; the dates are left out because a date now in the past is refused. The first request's values are in `engagement.json` or in the
     session. If they are no longer in front of you, ask the broker and don't
     rebuild them. An `engagement.json` written before plugin 1.17.0 on an agency
     key may hold the key's own `@keys.traverse.com` identity as the broker,
     which Traverse now refuses: ask the broker for their name and work email
     instead.
  4. **Check where it landed.** Compare the returned `id` with the engagement's id
     (`engagementId` in `engagement.json`, or the first submit's `id`). An
     `engagement.json` written before plugin 1.17.0 holds an `engagementRequestId`
     instead: read it with `get_engagement` and compare the `id` that comes
     back. Same id: say the file is on the engagement and Traverse is
     processing it again. A different id: say Traverse filed the file under a new
     engagement, give both ids, and don't submit again.

## Per-document flow

Do these in order for each file, and collect every `document_id` so the
engagement skill can pass them to `submit_engagement` as `documentIds`.

### 1. Stage the source → know its size first

`get_upload_target` needs the byte size to pick the upload mode, so resolve the
source to a local file before calling it. Call the local **`stage_file`** tool
with exactly one source:

- **Local file** — `stage_file { path: "/abs/path/loss-run.pdf" }`. Referenced
  in place (no copy). You may skip staging if you already know the exact
  `sizeBytes` and `contentType` of a local path. **This is the preferred path.**
- **A file from a connected share (Google Drive, OneDrive, …)** — see the two
  cases below.

`stage_file` returns `{ stagedPath, sizeBytes, sha256, contentType, filename }`.
`filename` is always a bare file name: `stage_file` drops any folder path from
it.

There is no URL source. `stage_file` doesn't download anything, so a share or
download link has to be saved to disk first and staged by `path`.

> **Connector files: pull to disk first (Cowork), base64 only as a last resort.**
> If you have a local working directory (e.g. a Cowork session, or the project dir
> created by the `create-engagement` skill), **download the connector file onto
> disk** and then `stage_file { path }`. Disk-staged files stream straight to S3
> by reference, so there is **no size limit** — this is how large connector
> documents (SOVs, loss runs) should be handled. Only when there is no local
> project to write to, fall back to relaying small files inline:
> `stage_file { base64: "<...>", filename: "policy.pdf" }` (chunk large content
> with `appendTo` — but base64 travels through the model context, so it is for a
> few MiB at most). A large connector file with no disk to stage into has no good
> path: ask the broker to save a local copy.

> **Confirmation gate (download from a connected share):** before pulling a file
> out of a broker's Drive/OneDrive, confirm with them which file(s) to take. Do
> not enumerate or download share contents unprompted.

### 2. Get an upload target

Call `get_upload_target` with the `filename`, the MIME `contentType`, and
**always** `sizeBytes` (from step 1). It returns an opaque `document_id` plus one
of:

- **Single** — `type: "single"`, a short-lived `upload_url`, and `expires_at`.
- **Multipart** — `type: "multipart"`, `parts: [{ part_number, url }]`,
  `part_count`, `min_part_size_bytes`, `suggested_part_size_bytes`, and
  `expires_at`.

### 3. Upload the bytes with `upload_file`

Call the local **`upload_file`** tool with the staged `path`, the same
`contentType` you passed to `get_upload_target`, and the target from step 2:

- **Single** — pass the `upload_url` as `uploadUrl`. Returns `{ ok: true, mode: "single", etag, sizeBytes }`.
- **Multipart** — pass `parts` (the `[{ part_number, url }]` array verbatim).
  Returns `{ ok: true, mode: "multipart", sizeBytes, partSizeBytes, parts: [{ partNumber, etag }] }`.

`upload_file` streams from disk (it never buffers the whole file), splits
multipart byte ranges correctly, and captures each ETag. It never prints the
presigned URLs.

### 4. Signal completion

- **Single** — `upload_complete { documentId: "<document_id>" }`.
- **Multipart** — `upload_complete { documentId: "<document_id>", parts }`,
  passing the `[{ partNumber, etag }]` array from `upload_file` **verbatim** (ETags
  keep their quotes).

It returns `{ document_id, status: "ready" }`. Completion is idempotent: calling
it again for the same document returns `ready` again. Collect the `document_id`
for `submit_engagement`.

## Failure handling

**Two failure shapes appear in this flow — check the right one.** The local
tools (`stage_file`, `upload_file`) return `{ ok: false, … }`. The remote tools
(`get_upload_target`, `upload_complete`, `submit_engagement`) return the standard
envelope `{ status: "error", error_code, message }`. Branch on `ok` for the
first two and on `error_code` for the rest; never read `error_code` off a local
result.

Remote `error_code`s on this path:

| `error_code` | What to do |
| --- | --- |
| `upload_target_expired` | Presigned URLs expire ~30 minutes after minting. Re-run `get_upload_target` for that file — it issues a **new `document_id`** and fresh URLs — then re-upload and use the new `document_id` everywhere afterward. |
| `document_not_ready` | The bytes never landed, or `upload_complete` has not succeeded. Re-upload before referencing the document. |
| `document_not_found`, `document_not_owned` | The `document_id` is stale, expired before `upload_complete`, or was minted in another session or by another agency. Re-mint with `get_upload_target` and re-upload. |
| `size_rejected`, `content_type_rejected` | The file itself is refused. Do not retry — tell the broker which file and why. |
| `validation_failed` | The message names the offending argument (e.g. a malformed `parts` entry, or an ETag that doesn't match the part's PUT). Fix and retry. |
| `rate_limited` | Back off, then retry. |
| `downstream_failure` | Transient — retry once, then report it. |
| `unauthenticated` | Re-run `authenticate`; if it persists, follow `traverse-auth`. |

- **Per-file retry policy.** If a file fails to upload, re-request its target and
  retry once. If it still fails, ask the broker whether to proceed **without**
  that file rather than silently dropping or blocking it.
- **No remote tool retries for you.** A 4xx fails the same way every time — a
  rejected content type or payload is not worth repeating — and a
  `downstream_failure` reaches you on the first 5xx, so "retry once" applies to
  `get_upload_target`, `upload_complete` and `submit_engagement` alike.
- Verify `upload_file` returned `ok: true` before calling `upload_complete`.

## Guidance

- Never print presigned `upload_url`s, part URLs, or the API token to chat or a
  file — they are short-lived secrets. `upload_file` already keeps them local.
- **Fallback (single-PUT only):** if the local server can't start, a small file
  can still be uploaded with a plain streamed `curl -X PUT --upload-file <file>
  -H "Content-Type: <contentType>" "<upload_url>"`. There is no shell fallback for
  multipart — use `upload_file`.
