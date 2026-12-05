# Statement CSV version 1

This evidence format retains complete broker statements independently of the trade-only `skatteguru_csv` format. Imports create **zero ledger postings**, including for accounts described as Standard, ISK, KF or IRA. Every account remains unresolved and every result reports `filing_ready: false`. Account labels are printed facts, not Swedish tax decisions. Statement evidence does not enter tax-year calculations; review the statement summary for unresolved accounts.

## Encoding and records

Use UTF-8 without a BOM. The first line is exactly `#skatteguru_statement_csv,1` followed by LF. The header has these columns, in this order:

```csv
record_kind,id,account_id,page_index,source_order,section,role,date,description,symbol,quantity,unit_price,gross,net_cash,fee,withholding,currency,as_of_date,market_value,data_json
```

The remaining records use standard CSV quoting: double quotes enclose commas, quotes and newlines; a literal quote is doubled. LF is the canonical export separator. Quoted newlines and Unicode are preserved. Normalized dates use `YYYY-MM-DD` between 2000 and 2100. Decimals are exact, ungrouped base-10 strings with an optional leading minus; exponents and values requiring rounding are rejected. Preserve meaningful trailing zeros. Empty numeric fields mean absent, never zero. Currencies use three uppercase letters. Separate fee, withholding and settlement currencies can be retained in their original cells.

Each record has a unique ID of 1–128 ASCII letters, digits or `_.:-`. Financial records have an account ID, supplied page index and strictly increasing `source_order`. They remain distinct even when two executions have identical amounts and dates. Records export in input order. Metadata records have no financial columns or `source_order`.

`data_json` is a quoted JSON object with a `kind` equal to `record_kind`. Unknown properties are rejected, including claimed verification flags or tax decisions. These are the record schemas:

| Kind | JSON fields |
| --- | --- |
| `source` | `period_start`, `period_end`, `parser`, `parser_version` (strings). Exactly one source. |
| `account` | `country` (two uppercase letters), `issuer`, `designation`, `subtype` (string or null). Its record ID identifies the account within this statement. |
| `page` | `printed_number`, `printed_count` (positive integer or null), `processed` (boolean). `page_index` numbers supplied pages contiguously from 1. |
| `note` | `text` (string); optional account/page columns attach context. |
| `row` | `cells` (ordered array), `notes` (string array). |

A financial row's `role` is `trade`, `holding`, `cash_balance`, `dividend`, `interest`, `withholding`, `fee`, `transfer`, `contribution`, `distribution`, `subtotal`, `total` or `unknown`. A buy/sell distinction and broker-specific columns belong in original cells. Common normalized columns are authoritative. Holdings can use `as_of_date` and `market_value`; unrealized gain/loss, estimated income, settlement dates, instrument identifiers and additional fields remain in the ordered cells. Do not remove flagged or unknown rows.

Each cell has `id`, `header`, `printed`, `state`, `field`, `normalized`, `currency`, `source` and `derived_from`. `state` is `value`, `absent` or `unreadable`. `field`, `normalized` and `currency` may be null. A cell linked by `field` to a common normalized column must agree exactly with that column. Absent and unreadable cells cannot claim a normalized value. Preserve duplicate headers and original column order. `derived_from` lists the input cell IDs in the same row. The importer records supplied locators as **agent supplied**; it does not verify them against a PDF.

`source` contains a `page_index` matching the row and `bounding_box`, which may be null. A box has `left`, `top`, `width`, `height` as exact decimal strings in [0,1] and `rotation` in 0, 90, 180 or 270 degrees. Coordinates refer to the unrotated page. The box must fit within the page.

The maximum CSV is 2 MiB, with 10,000 records, 128 accounts, 1,000 supplied/printed pages, 128 cells per row and 8,192 UTF-8 bytes per field (including `data_json`). JSON nesting is bounded by the fixed schema. Every financial row must have at least one original cell. The example below uses fictional names and amounts.

Formula-like strings remain unchanged in evidence and CSV exports. Treat downloads as data: import text columns explicitly when opening them in a spreadsheet, and do not execute formulas from broker text. Spreadsheet-safe transformations must be separate views, since changing the original bytes would discard evidence.

## MCP and HTTP workflow

Use these operations when they are advertised by live discovery with the user's
granted scopes. Their presence in this reference is not a claim that every
production server or installed client exposes them. For the connected route use
`https://rust.skatteguru.se/mcp`. See [MCP review](mcp-review.md#statement-evidence-csv).

Use live MCP discovery for tool names, schemas and granted permissions. Direct HTTP clients POST the action object to `/v2/files/statements/{action}`. Server-side tenant identity comes from the authenticated grant, never from CSV fields or arguments.

1. `preview_statement_import`: supply **either** `content` (at most 8,000 UTF-8 bytes) **or** `staging_id`, plus optional `original_file_id`. A source link requires read access and ownership of the original. Returns a preview ID, content revision, 15-minute expiry, role/page counts and unresolved accounts. Preview creates no document or ledger events.
2. For a larger CSV, first call `prepare_statement_upload(staging_id, checksum, file_size)` with a client-generated UUID and lowercase SHA-256. PUT the original CSV bytes to the returned URL with every returned header, then preview by staging ID. The staging descriptor binds size and checksum for one hour. Retrying prepare with the same ID recovers its remaining lifetime; changed payloads conflict. Expired descriptors require a new ID. The prepared CSV is staged privately and creates no ledger events. Temporary staging and preview objects are scheduled for deletion after one day.
3. `commit_statement_import(preview_id, revision, idempotency_key, confirmed: true)` accepts the complete evidence-only preview. Retain the same key and arguments after a timeout. Publication accepts the reviewed evidence as an immutable document. A successful retry returns the same file ID, revision and summary even after preview expiry. A key reused with a different preview or revision conflicts. An expired preview with no commit attempt must be recreated. After an uncertain commit, expiry alone does not establish failure: reconcile the original request through bounded exact retries and current owned documents before replacing its preview or key. If the outcome stays unknown, retain the original arguments and report it as pending without creating a replacement. An original source must still exist when the evidence is committed.
4. `get_statement_revision(file_id, revision, offset: 0)` returns source records, page coverage and unresolved accounts. Continue with `next_offset` until null. Pages contain at most 50 records and normally at most 128 KiB of record JSON. Every page checks tenant ownership and the exact immutable revision. Deleted documents and missing artifacts return 404; a different revision returns 409.
5. `export_statement_csv(file_id, revision)` returns a private download URL valid for five minutes and the summary. Small results also contain inline CSV. Downloaded evidence can be previewed and committed again without generating economic events. An intentional new idempotency key stores a separate evidence document; evidence imports do not perform economic duplicate detection.

Stage, preview and commit require `documents:upload`; retrieval and export require `documents:read`. Linking an original PDF additionally requires `documents:read`. A source UUID or account label from another tenant grants no access. Existing canonical v1 tools and their inline limit are unchanged.

Correct evidence by submitting a new reviewed import; existing revisions are immutable. Reparse is rejected for evidence documents.

Missing pages and processing coverage are separate facts: nine processed supplied pages numbered 2–10 of 14 report `all_supplied_pages_processed: true` and missing printed pages 1, 11, 12, 13 and 14. Unknown or contradictory printed coverage reports `printed_coverage_known: false` rather than claiming completeness.

## Small complete example

This one-row statement stores a dividend as evidence with zero postings and one
unresolved account. Preserve the quoted JSON column as a single CSV field.

```csv
#skatteguru_statement_csv,1
record_kind,id,account_id,page_index,source_order,section,role,date,description,symbol,quantity,unit_price,gross,net_cash,fee,withholding,currency,as_of_date,market_value,data_json
source,source,,,,,,,,,,,,,,,,,,"{""kind"":""source"",""period_start"":""2025-01-01"",""period_end"":""2025-12-31"",""parser"":""local-agent"",""parser_version"":""1""}"
account,retirement,,,,,,,,,,,,,,,,,,"{""kind"":""account"",""country"":""US"",""issuer"":""Example Broker"",""designation"":""IRA"",""subtype"":null}"
page,page-1,,1,,,,,,,,,,,,,,,,"{""kind"":""page"",""printed_number"":1,""printed_count"":1,""processed"":true}"
row,row-1,retirement,1,1,Income,dividend,2025-03-01,Example dividend,,,,,12.50,,,USD,,,"{""kind"":""row"",""cells"":[{""id"":""date"",""header"":""Date"",""printed"":""03/01/2025"",""state"":""value"",""field"":""date"",""normalized"":""2025-03-01"",""currency"":null,""source"":{""page_index"":1,""bounding_box"":null},""derived_from"":[]},{""id"":""description"",""header"":""Description"",""printed"":""Example dividend"",""state"":""value"",""field"":""description"",""normalized"":""Example dividend"",""currency"":null,""source"":{""page_index"":1,""bounding_box"":null},""derived_from"":[]},{""id"":""amount"",""header"":""Amount"",""printed"":""$12.50"",""state"":""value"",""field"":""net_cash"",""normalized"":""12.50"",""currency"":""USD"",""source"":{""page_index"":1,""bounding_box"":null},""derived_from"":[]},{""id"":""currency"",""header"":""Currency"",""printed"":""USD"",""state"":""value"",""field"":""currency"",""normalized"":""USD"",""currency"":""USD"",""source"":{""page_index"":1,""bounding_box"":null},""derived_from"":[]}],""notes"":[]}"
```
