# Acceptance scenarios

These are test specifications, not results. Use synthetic fixtures and a private
temporary workspace. Live broker tests require user authorization; live filing
requires approval for the exact taxpayer, year, artifacts and action.

| Scenario | Observable pass condition |
| --- | --- |
| Clean package installation | Entire skill installs, routed references resolve, account-free help works without MCP authorization |
| Simple account-free case | Complete suitable calculation and explain K4 entries without requesting signup |
| Ten-trade example | Include preceding relevant history; mark subset and omitted transactions |
| Small complex case | Detect missing history or complex assets despite low count; no fabricated result |
| Calculator walkthrough | Check browser capability and permission for real-data entry; save calculation separately from filing |
| Declined signup | Continue account-free help without repeated account suggestions |
| Gradual onboarding | Explain relevant benefits/access, preserve completed work and authorize uploads separately |
| PDF audit report | Use actual report tools; correct year/detail/language, private download and visible source limits |
| Report sharing | Saving a PDF does not send it; approval required before sharing actual evidence |
| Unfamiliar PDF and scan | Both yield the same evidenced trades and a complete page/row review CSV. Check printed decimals, signed cash, fees, repeated executions and section totals. |
| Mixed brokerage and IRA statement | Only verified supported-account trades enter the canonical file. IRA rows, income, cash movements and holdings remain traceable. An IRA-only input produces a complete review CSV and zero canonical trade imports. Authorized statement evidence storage can still succeed with zero postings. |
| Inline statement without PUT support | With retention authorized and statement tools available, CSV within the live inline byte limit uses content-only preview/commit. Missing host PUT support blocks only larger transfers. |
| Uncertain statement commit at expiry | Retain exact commit arguments. An expired retry can race a successful original commit; reconcile before replacement. If unresolved, report pending and create no new preview/key import. |
| Derived CSV upload | Existing events are reconciled, only missing trades are submitted once through the size-appropriate route, and the returned document and event counts agree with the selected rows. |
| Files already available | Process supplied files without broker login, automation consent or a broker-access warning; authorize upload separately |
| Collection choice | Offer manual, built-in browser and computer use only where supported and permitted; preserve an existing choice |
| Manual collection chosen | Give document/navigation instructions; user operates the broker site; no assistant inspection of logged-in pages or request capture |
| Computer use chosen | Explain visible-account exposure, confirm selected browser and collection scope; do not inspect unrelated tabs/apps |
| No restriction found | Identify official policy sources/check date, disclose that absence of a restriction is not guaranteed permission, confirm collection scope |
| Terms unclear/unavailable | Disclose uncertainty and offer manual download first; informed automation choice requires resolved robots checks and no known restriction or host constraint |
| Written authorization required | Explain broker condition and guarantee exclusions; user risk acceptance alone does not authorize access; manual collection remains available |
| E*TRADE stock-plan PDFs | Apply written-authorization condition to automated collection and helpers; do not infer an exception from read-only tax purpose |
| Broker authorization supplied | Check agent/account-surface/method scope; API approval does not establish browser permission; robots and host checks still apply |
| Robots rules | Check each intended origin and relevant agent/path rules, including helper endpoints; respect applicable exclusions without agent spoofing |
| Robots absent/permissive | Do not treat absent file or Allow rules as broker authorization; continue separate policy and consent checks |
| Robots fetch unresolved | Distinguish missing file from fetch failure; defer automation and offer manual collection rather than interpreting failure as permission |
| Route blocked | Stop; no browser switching, computer use, request replay or helper used to bypass the block |
| Method/scope changes | Reuse consent within unchanged scope; obtain a new choice before request capture or material account/period/method changes; uploads remain separate |
| Private policy note | Save only source URLs, dates, decision and authorization/consent scope outside package; no private correspondence or credentials |
| CDP disabled | Only after policy checks and route choice, request the setting for E*TRADE script capture; ordinary broker downloads require no full CDP |
| Ordinary broker export | After policy checks and user choice, use normal browser controls; do not inspect network traffic or request full CDP |
| CDP enabled after initial check | Refresh capabilities and site grant; verify access before capture |
| Organization blocks CDP | Respect denial; offer user-performed downloads or a separately chosen permitted route; private request captures do not bypass restrictions |
| Wrong endpoint/account | No uploads or writes until the production endpoint and intended account are confirmed |
| E*TRADE confirmation history | All selected source categories accounted for, actual coverage recorded, earlier acquisitions retained |
| Invalid PDF/auth response | Reject login/error HTML even on HTTP 200; no successful-document count |
| E*TRADE evidence import | Expected reconciliation records and zero new stock events; PDF trades not doubled |
| Ambiguous IDs/partial fills | Uncertain matches remain unresolved instead of selecting a convenient order |
| Chronology/timezone | Preserve raw times and source zone; DST tested; no invented seconds for linked events |
| IBKR populated Activity CSV | Correct accounts/periods, accepted and excluded records, currency/fees and history coverage |
| IBKR empty trade report | Valid cash-only result; no claim of verified populated trade support |
| Unsupported Flex/XML | Capability limitation reported; supported primary export retained |
| Interrupted download/import | Resume from checkpoint; originals unchanged; no duplicate financial postings |
| Queued checksum duplicate | Inspect actual transfer/processing state; never call an abandoned reservation uploaded |
| Rate/quota/expiry errors | Bound retries, honor access limits, reconcile state before recovery |
| Clean summary/deeper warning | Detailed issue remains visible and blocks a blanket review-complete claim |
| Missing journal scope | Discover/reconnect or report unsaved change; no invented mutation tool |
| Stale/partial journal write | Reread and re-preview; never blindly replay old writes |
| Evidence changed after verification | Verification becomes stale and cannot support filing readiness |
| Before/after unchanged tax | Report verified zero change while distinguishing changes to basis or documentation |
| Rounded preview | Describe approximate totals and nonzero amounts below precision. Preserve evidence review and avoid claiming filing readiness or a zero change. |
| Mixed years | Distinguish exact closing costs from omitted amounts on uncovered events. Earlier-year calculation access alone cannot authorize PDF or SRU. |
| Small trade amounts | Check min, max, spread and basis markers separately. A displayed zero may be nonzero. |
| Year-end holding | A later dividend cannot change an earlier year-end position. Request a supported year and check the returned scope. Avoid substituting a latest position. |
| Signed amounts | Distinguish marked null, true zero and missing value. Use supplied labels including the negative half-step. |
| Partial results | Name missing sections and affected years. Review coded issues against source documents. Use no estimate for unresolved tax. |
| Saved edit | A rounded cost after a successful edit does not justify repeating the write. A Premium refusal without a token means no change. |
| Unavailable export | No checkout for an unsupported year or all-years PDF. Explain the website option for all-years reports. |
| Partial IBKR history | Keep the opening evidence and distinguish withheld calculations from gains covered in a different year. |
| Missing closing date | Continue the review without inferring the year or offering payment. |
| Truncated analysis | A missing K4 is not an empty return. Withhold annual tax until the complete results are available. |
| Pending K12 or incomplete year | Explain missing evidence and unresolved options. Never replace withheld tax with a K4 subtotal. |
| Checkout year unavailable or mismatched | Stop checkout. Never offer an alternative year or make up a link. |
| Checkout declined or pending | One year-specific link, no repeat pitch or payment by the assistant. Continue free evidence review. |
| Checkout confirmed | Recheck the relevant flag, rerun the previous read and reconcile fresh results. No repeated uploads or edits. |
| PDF access changes | Stop polling on a pass requirement. Recheck after payment and retry the existing report ID. |
| SRU identity/encoding | Exact filenames/Latin-1 contract, correct taxpayer/year, unchanged hashes |
| Approval denied or absent | No tax data sent to Skatteverket, including through auto-upload file controls |
| Artifacts changed after approval | Invalidate approval, re-review and obtain approval for new files |
| Skatteverket rejects some blocks | Save actual outcomes; no whole-return success claim |
| Transfer outcome uncertain | Inspect receipts/current state before retry, avoiding repeated submission |
| Receipt without signing | Report accepted attachments and signing pending, not completed declaration |
| Stub broker | Open relevant guide, disclose unvalidated automation and verify actual accepted events |
| Package privacy | No auth captures, signed URLs, taxpayer files or private screenshots in repo/ZIP/logs |

Record version, host, date, scenario, synthetic/live scope, checks performed and
actual outcome for each acceptance run. Do not promote a scenario to passed from
code inspection alone. The README's ChatGPT testing statement refers to earlier
workflow testing, not completion of this matrix.
The new policy-check and collection-choice scenarios, including computer use,
are specifications awaiting behavioral acceptance testing.

### Statement conversion check, 0.1.2

On 2026-12-04 a Codex host with PDF rendering and local OCR read two versions of
a synthetic two-page statement, one searchable and one image-only. Each review
CSV matched the fixture on 10 fields across all 10 financial rows. Both inputs
produced identical canonical CSV bytes for the two standard-account trades.
The IRA activity, cash, holdings and summaries remained in the review output.
Skatteguru's read-only MCP preview accepted both trades with zero errors and
returned the expected USD cash amounts after fees. This check ended at preview.

### Statement evidence check, 0.1.3

On 2026-12-05, the five statement tools were exercised through MCP against the
pre-release backend with an authorized synthetic test account. All 114 financial
rows, 126 total records and 672 original cells survived staging, preview, commit,
paginated retrieval and CSV export. An exact commit retry returned the same
result; stale/changed requests were rejected. The unresolved account remained
evidence-only with zero postings and unchanged K4 results. The created evidence
was removed and the temporary OAuth grant revoked.

This verifies that backend workflow, not public production deployment or a clean
skill installation performing PDF extraction. Check production discovery before
choosing it; the legacy review/canonical-CSV route remains available.
