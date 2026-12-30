# Import and review through MCP

Discover actual tools, schemas, scopes and environment first. Names below are
unprefixed examples of the known surface, not promises about a connection.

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

Follow the tool's guidance for upload limits. A file safety limit cannot be
raised by purchasing a pass. No bundled transfer helper exists in this release.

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

## Calculation previews and access

Check the live result for each income year. The free review can show K4 sections,
dates, quantities, missing acquisitions and issue counts. Report the useful findings
first. Keep checking originals, duplicates and chronology even if amounts are limited.

- Read `access` when available. Use `access.figures` for precision and
  `access.message` for the explanation. Check `completeness` and
  `omitted_sections` separately. Report reasons and affected years. Exact
  figures can accompany partial history. Check notices and their source
  documents. A count alone cannot identify the issue.
- For a rounded result (including older responses with `precision: rounded`,
  `approximate: true` or `suitable_for_filing: false`),
  explain the limitation next to the amounts. Use the returned rounding increment
  (normally SEK 1,000). Totals round separately and may differ from sums of rounded
  figures. A field in `below_display_precision` is nonzero even when returned
  as null or displayed as zero on older servers. Use the supplied signed
  description in `display_labels`. An unmarked null is unknown. Check each
  range, spread and before/after basis. Equal rounded amounts do not prove
  zero change. Never derive an omitted average cost from rounded totals.
  The website can show different precision even for its recommended year.
  Offer the returned dashboard link for that year when helpful.
- If `response_truncated` is true, the result may omit the entire K4 and its
  review flags. Treat the year as unresolved even with exact access. Obtain
  complete results before reporting annual tax or preparing a filing.
- Check `k12_review_pending`, `incomplete_years` and outstanding option settlements.
  If review blocks the estimate, explain what evidence is missing. Never substitute
  a K4 subtotal for withheld annual tax. Payment cannot resolve missing evidence.
- Never file, reconcile exact amounts or infer hidden figures from a preview.
  Omitted amounts, including events marked `calculated_amounts_withheld`, are
  unknown. Check dates, quantities and K4 sections against original records.
  Compare individual proceeds, costs and gains only with complete exact rows.
  For a year-specific position, pass `tax_year` to `get_symbol_summary` if
  supported and verify the returned `as_of_year`. If unavailable or mismatched,
  explain the gap. A call without a year returns the latest position, with
  costs covered according to the last event year. Other events, IBKR opening costs and individual
  years of gains can have different coverage. For `closing_year_unknown`, the
  last event date is missing. Do not infer it from a partial list or suggest
  payment. Continue the review and retry the read when the date is available.
- When exact numbers or an export matter, use `get_tax_year_access` if available.
  Use `access.has_exact_calculations` or the legacy `has_exact_calculations` for analysis. Premium covers its year. Platinum and
  Elite also cover earlier years. `access.can_export` (legacy `has_access`) covers export for the purchased
  year only. A later pass may allow exact analysis without export. If a field
  or tool is missing, check the live result before describing access.
- If the requested operation needs a pass, offer `access.purchase_url` (legacy `purchase_url`) once
  for the correct income year. Ask the user to verify that year in the browser
  before paying. For `checkout_year_unavailable`, a mismatched year or a missing
  link, stop the purchase flow. Never substitute a different year or construct a
  checkout link. Leave checkout and payment to the user. Do not
  invent prices or treat a missing permission as a purchase requirement. If they
  decline, continue the free review without repeating the offer.
- After checkout, reuse the connection and recheck the relevant access flag.
  A redirect alone proves nothing. Rerun the requested read with the same inputs
  and replace the preview with the fresh result. Confirm exact precision before
  reconciling. Never repeat an upload or apply a trade edit to refresh a result.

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
An `applied` result means the edit was saved even if the cost fields are
rounded. Never replay the edit to get exact figures. If `requires_premium` is
true and no preview token was issued, explain that nothing changed.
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
