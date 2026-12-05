# Convert a brokerage statement to CSV

Use this route for an unfamiliar PDF, a scan or an original upload with missing
events. The host reads the PDF. When the connected server exposes the statement tools, Skatteguru MCP can retain
the complete extraction as evidence. Supported trade imports use a separate route. A user who only wants CSV can stop before connecting an account.

## Extract the full statement

1. Read the account heading, period, currency legend and page count. Use each
   account's printed label throughout. Inspect the text layer and rendered tables.
   For image-only pages use the host's document vision or local OCR with table
   layout (for example Docling). Handle mixed PDFs page by page. If the host
   cannot read the pages, ask for a readable export or page images. Sending a
   statement to an external OCR service needs authorization for that destination.
2. Follow section titles, column headings, units and footnotes as they appear.
   Columns can move between sections. For a table continued without headers,
   check the preceding table and the column alignment on the rendered page.
   Join wrapped descriptions within a row. Check for omitted subtotals outside
   table boxes, and count a repeated header or a page overlap only once.
3. Produce a **review CSV** containing every financial row in source order,
   including holdings, trades, income, fees, cash movements and totals. Give
   each row a source document, PDF page, table/section and row locator. Preserve
   printed dates, type, description, instrument, quantity, unit price, signed
   amount, currency and fees wherever supplied. Keep other material fields such
   as market value or unrealized gain under their own headings. Leave absent
   values empty. Record each row's disposition (eligible trade, evidence only
   or unresolved) and the reason. Keep this CSV separate from the import file.
4. Reconcile the count of financial rows on each page with those three
   dispositions. Compare each populated field against the rendered row, checking
   signs, decimal and grouping marks, tickers, and split quantity/price cells.
   Compare gross with quantity × unit price using decimal arithmetic and the
   printed precision. Reconcile section totals where comparable. If a digit,
   symbol, date convention or amount remains ambiguous, retain its printed
   value and flag the row. Preserve repeated genuine trades even when values
   match. Two renderings of the same statement describe the same activity.

## Store the complete statement as evidence

Discover the live tool catalog with the user's granted scopes. If
`prepare_statement_upload`, `preview_statement_import`, `commit_statement_import`,
`get_statement_revision` and `export_statement_csv` are available, use
[Statement CSV v1](statement-csv-v1.md) for the complete review CSV. Keep every
financial row, original cell and account label. Put review dispositions and reasons
in row notes; keep tax decisions outside this evidence format. Follow the workflow in
[MCP review](mcp-review.md#statement-evidence-csv).

An evidence commit stores holdings, trades, income, distributions and totals with
**zero ledger postings**. All accounts remain unresolved and `filing_ready` is
false, including a clearly labelled taxable account. A printed IRA heading is an
account fact, not a Swedish tax decision. Supplied locators remain agent-supplied.
Link `original_file_id` only when the user has authorized access to that original.
Accepting evidence does not apply or repair economic transactions.

If the tools are absent, check whether read/upload permissions are missing. Where
this server lacks the capability, deliver the complete local review CSV and use
the legacy trade route below for separately authorized, eligible rows. Do not
claim the complete statement was retained in Skatteguru from a trade upload alone.
Use inline preview/commit for CSV within the live byte limit; it does not require
a host PUT. Only larger CSV needs a signed PUT. If the host cannot transfer those
larger files, deliver the CSV and explain the capability needed; preparation alone
does not upload it.

## Select rows for a separate financial import

Use this step when the user wants financial events imported and account treatment
is supported. Statement evidence commits themselves create no events.

Start from [Canonical CSV v1](canonical-csv-v1.md) and its examples. Emit one
row per verified, supported purchase or sale. Use the actual trade date, symbol,
asset class, positive quantity, price or gross consideration, and evidenced
currencies. Preserve fractional units and quote CSV fields containing commas,
quotes or newlines with a CSV writer. Retain the link from each output row to
its review row, e.g. in the supported Description column or a local crosswalk.

- A holding is a snapshot. A dividend, distribution, withholding, transfer,
  standalone fee or subtotal has a different meaning from a purchase or sale.
  Keep these rows in the review CSV. A separate, identifiable reinvestment
  purchase can qualify on its own evidence.
- Identify the account before emitting trades. V1 accepts the account labels
  listed in the canonical reference. An omitted Account Type defaults to
  Standard. Keep trades inside an IRA or other unrepresented pension in the
  review CSV with their account label. Do the same for an unknown account
  treatment. Neither a blank type nor an account nickname preserves that
  distinction in the ledger. Other, clearly supported accounts in the same
  PDF can be processed independently.
- Distinguish gross consideration from signed cash after fees. For example, a
  sale of 2.5 shares at USD 40 with a USD 1 commission and USD 99 cash proceeds
  gives Quantity 2.5, Price 40, Total 100 and Fee 1 in USD. Record a fee once.
  A dollar sign by itself does not identify a currency; use the statement's
  currency context. Where the source only establishes net cash and the trade
  economics are ambiguous, flag the row instead of inventing a gross amount.
- If the statement was already uploaded, inspect its parsed events and any
  overlapping imports. Compare source rows, instruments, dates, quantities,
  amounts and repeated executions. Export the requested verified CSV for the
  user, but import only reconciled, missing trades. Resolve uncertain overlap
  before writing those rows. When nothing qualifies, deliver the review CSV
  and counts with the reason; skip the canonical trade import. An authorized
  evidence-only statement import can still retain the complete statement.

## Deliver and verify

Return the review CSV and, when there are eligible trades, the UTF-8 canonical
CSV with the v1 preamble. State how many source rows were reviewed, how many
trades are in the file, and what was excluded or unresolved. Keep the original
document available as evidence.

For a complete evidence upload, use the statement workflow above. For a separate,
authorized canonical trade import, follow [MCP review](mcp-review.md).
For inline-sized CSV, preview the exact content and compare the reported trade
count and available sample fields with the selected source rows. Correct any
discrepancies before importing the identical bytes. Larger CSV uses the prepared
file route and its signed PUT. The 2,000-row v1 limit still applies per file;
when splitting is necessary, keep whole rows, repeat the preamble and header,
and track disjoint source rows for each part. After import, reconcile the actual
document IDs, status, counts and parsed fields to the submitted rows. Report any
pending or mismatched result separately from successfully reconciled trades.
