# Import and review through MCP

Discover actual tools, schemas, scopes and environment first. Names below are
unprefixed examples of the known surface, not promises about a connection.

## Review an earlier K4

Check the income year and the latest final tax decision. A receipt shows
delivery. Check the decision to see what Skatteverket assessed. Before the
decision, the taxpayer can usually correct and resubmit the return. After
the decision, follow [Skatteverket’s reconsideration instructions](https://www.skatteverket.se/privat/deklaration/sahardeklarerardu/andraomprovaelleroverklagadindeklaration.4.5dc1d8b31903014b1bfdf4.html).

For an earlier year, the taxpayer can use
[Skatteverket’s form](https://www.skatteverket.se/omoss/kontaktaoss/mejlaoss/stallenfragaellerlamnaettsvar.4.71004e4c133e23bf6db8000110925.html) and choose
**pågående ärende**. If records are missing, explain the decision, income
year, transactions, requested changes and reasons in a timely written request.
Add identity and contact details directly at Skatteverket. Attach available
evidence, ask when to supply the rest and keep the receipt. Extra time is
not automatic. A general enquiry may leave issues outside the request.

If the user chooses a connection, check the live schemas first.

1. If available, use `get_amendment_overview` for ordinary receipt deadlines
   and official guidance. Check late decisions with Skatteverket. For a saved
   review, use `get_filing_history` to verify the selected K4 section, revision
   and user-reported progress. Missing tools or paid access need not delay
   contacting Skatteverket.
2. If available, use `compare_tax_return` and `preview_amendment` for the
   selected year and revision. Respect blockers. For `prepare_amendment_packet`,
   check export permission and obtain explicit confirmation of the current
   preview. Keep the completion checklist separate from the Swedish draft.
3. Only after the user confirms an action they took, check the permissions in
   [setup](setup.md) and the events offered by `record_amendment_event`.
   Confirm the section, then use `tax_year`, current `revision`, `confirmed: true`,
   a new UUID `idempotency_key` and the matching `event`. For a retry, repeat
   identical inputs. Reload history after changes.

When supported, `supplement_requested` records the date the user asked for
and `supplement_confirmed` the date Skatteverket gave them. Include
`supplement_date` as YYYY-MM-DD for those events. Omit the date for
`evidence_sent`. Neither date extends the ordinary deadline. These tools
cannot send a request or evidence to Skatteverket.

## Inspect the account

Use `search_documents`/`list_documents` to establish relevant existing imports.
Follow pagination with the tool that returned the token. Use `get_document` for
metadata/status, and `get_document_context` with extracted text/parsed data only
for relevant evidence. Respect truncation and request a full read when necessary.
Do not dump whole ledgers or personal documents into output.

## Transfer original files

Prepare only files authorized for upload and only when exact bytes and HTTP PUT
are available. Otherwise explain the limitation and offer Skatteguru's document
page on the connected environment. Respect a user request for MCP-only operation;
do not silently replace it with browser upload.

1. Read original bytes, compute SHA-256/size, identify MIME type and allocate a
   stable UUID for the file. Use `application/pdf`, `text/csv`, `application/json`
   or the appropriate spreadsheet MIME type according to the live schema.
2. Call `prepare_document_upload` with the required identity, name, type, size
   and checksum. Inspect tool errors and per-file errors. Batch preparation is
   planned; use it only if actually exposed. Prepare small chunks ready to transfer.
3. For `async_upload`, send the same bytes immediately using the returned method
   and every required header. The host performs this transfer; MCP prepares it.
   Do not attach broker cookies or Skatteguru OAuth credentials to storage URLs.
   Keep signed URLs private and require a successful HTTP result.
4. For `duplicate`, inspect `original_file_id` and status. A queued duplicate can
   be an abandoned preparation, not a completed upload. For `inline_ingest`, inspect
   the actual result rather than claiming an unperformed transfer.
5. Retry a failed transfer with its same valid instructions when safe. Do not
   allocate new IDs or change bytes to evade deduplication. If instructions expire
   or the outcome is unknown, reconcile status before a documented recovery action.
6. Poll status conservatively, respecting rate limits and Retry-After. Finish on
   `done`, `manual_review` or `error`; persist pending work and resume without
   re-uploading. Initial observation can stop after about two minutes with explicit
   pending IDs; when asked to watch completion, continue bounded checks and report
   meaningful changes rather than abandoning the requested monitoring.

Quota/access errors should present the returned upgrade link for user action.
Recheck confirmed access after payment; do not make purchases or infer success
from a checkout redirect. No bundled transfer helper exists in this release.

For an unfamiliar statement or missing PDF trades, use [statement extraction](statement-pdf.md) to prepare and reconcile the derived rows.

## Statement evidence CSV

Use this path only when live discovery exposes the statement tools and the user
has authorized retaining the statement in their account. Read
[Statement CSV v1](statement-csv-v1.md). It is a different contract from the
canonical trade CSV. It preserves the entire statement and creates no ledger
postings. Missing tools can reflect server availability or missing permissions;
ask for the required `documents:upload` and `documents:read` rights where relevant.

For an existing statement, read access and the retrieval/export tools are enough.
Use its saved file ID and revision, or inspect the owned document context's
`statementEvidence.revision` metadata. Fetch and export that revision directly;
no new preview, upload or commit is needed for a read-only request.

1. Prepare UTF-8 statement CSV with the exact version preamble, all source rows,
   original cells and source order. Inline `content` is limited to 8,000 UTF-8
   bytes. Larger files, up to 2 MiB, use `prepare_statement_upload` with a stable
   staging UUID, lowercase SHA-256 and exact byte size. Send those same bytes by
   the returned PUT and every returned header, then use its `staging_id`.
   Statement staging uses this tool; ordinary broker uploads use
   `prepare_document_upload`. Keep storage URLs private and send no OAuth token
   or broker cookies to them.
2. Call `preview_statement_import` with exactly one of `content` or `staging_id`.
   An optional `original_file_id` requires read access and ownership of the source.
   Compare role/row counts, supplied-page processing, printed-page gaps, unresolved
   accounts and zero proposed postings with the source inventory. Resolve
   extraction discrepancies before accepting a new preview. The preview lasts
   15 minutes; the staging descriptor lasts one hour.
3. For the authorized evidence import, call `commit_statement_import` with the
   exact `preview_id`, `revision`, a stable `idempotency_key`, and `confirmed: true`.
   Save those arguments before sending so an interrupted request can be retried
   exactly. Save the returned file ID and revision. Verify `postings: 0`, unresolved
   accounts and `filing_ready: false`. These are successful evidence-only results.
4. After an uncertain commit, retry the same key and arguments, even after
   preview expiry. `statement_preview_expired` does not prove that the original
   request failed: an earlier invocation may still publish. Use bounded exact
   retries and inspect current owned documents to reconcile the outcome before
   replacing the preview or key. If it remains unknown, keep the original arguments
   and report the import as pending; do not create a replacement. An idempotency
   conflict also needs reconciliation. When no commit was attempted,
   `statement_preview_expired` needs a new preview; `statement_staging_expired`
   needs a new staging ID and transfer.
   Use a new key for an intentional new import only after prior uncertainty is
   resolved.
5. Retrieve `get_statement_revision(file_id, revision, offset: 0)` and continue
   with each returned `next_offset` until null. Check every source record, not
   just the summary. `export_statement_csv` provides the full CSV through a
   private five-minute download URL and optional inline content. Fetch it with a
   capable host, compare all records and material fields, and give the user the
   requested artifact. Record pagination/download failures as incomplete.

Reimporting with a new key creates a separate evidence document. This path does
not deduplicate or supersede financial postings. Existing evidence is immutable;
a correction needs a new reviewed import. Do not invent a row-edit tool. Continue
with the canonical route only for a separately authorized financial import of
supported account treatment, after checking overlap with existing events.

## Small inline canonical CSV

For CSV text up to the live inline limit (currently 8,000 UTF-8 bytes), read
[Canonical CSV v1](canonical-csv-v1.md), preview with `preview_csv_import` if
exposed, then pass exact unchanged content to `import_csv_document`. Larger CSV
and original broker files use prepared uploads. Do not gzip text to fit the limit.

Reuse an idempotency key only for an exact retry with unchanged content and
interpretation. Changed content conflicts with an existing key; validation failures
can also bind the key, so corrected content needs a new key. The same CSV with a
different key creates another document and does not repair the earlier one. Inspect
accepted/event counts, status and duplicate outcomes before claiming success.

## Financial and evidence review

Use `get_processing_issues`, `get_symbol_summary`, `get_tax_year_summary` and
`analyze_tax_year` as available. Also run `list_trade_order_issues`; a clean compact
summary does not imply there are no chronology issues. Explain tools unavailable
because of permissions or deployment rather than claiming a clean review.

Reconcile source inventory, imported documents, parsed financial events and evidence
records separately. Inspect dates, quantities, gross/net amounts, fees, currencies,
account identity, acquisition history, transfers, corporate actions, duplicates
and negative holdings. A processed trade file with zero events is not a successful
financial import. E*TRADE orders or supported IBKR supplemental lot evidence can
correctly produce zero stock events: verify reconciliation counts and contents.

If the broker evidence disagrees with parsed events, retain the original and
identify the exact discrepancy. Do not silently repair originals or delete a
duplicate document merely because it overlaps. Use a documented correction path.

## Chronology and corrections

Capture a canonical baseline before changes: year, analysis revision when exposed,
realized gains/losses, calculated tax, closing basis/positions, warnings and issues.
Use `preview_trade_reorder` and actual source evidence for the full ordered event
sequence. Preserve linked exercise/sale groups and distinguish source order from
comparable execution times. A cost-basis range is not a tax range.

Show the proposed sequence, evidence and any timestamp edits. `apply_trade_reorder`
requires tax reads, opt-in document-write permission and a matching preview token
under the current contract. Honor its confirmation requirements and existing user
authorization. If linked groups are rejected or the write is not exposed, report
the correction as unsaved. Do not invent artificial times to force acceptance.
If a write partially succeeds, reread current state and obtain a fresh preview
before retrying. Do not replay the old proposal blindly.

After a confirmed change, rerun canonical analysis and compare before/after gains,
tax and carry-forward basis, including later affected years where supported.
State zero monetary change explicitly if verified. An expected zero change is not
a verified post-change result. Verification of supplied source locators and frozen
comparison APIs require supported backend capabilities; do not pretend they
exist or label agent review as verification by Skatteverket.

[K4 review](https://www.skatteguru.se/help-center/filing/k4-guide)
and [duplicate review](https://www.skatteguru.se/help-center/filing/deduplication).
