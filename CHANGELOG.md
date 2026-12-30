# Changelog

## 0.1.4

- Request year-end positions where supported. Explain partial histories,
  unavailable reports and saved edits with rounded costs.

- Explain rounded MCP previews and omitted event amounts. Keep evidence review
  available and exclude previews from filing.
- Distinguish calculation coverage from year-specific SRU and PDF access. Recheck
  access after browser checkout and resume the original request.
- Explain pending reviews and small trade amounts. Skip checkout when the
  requested year is unavailable or the closing year is unknown.

## 0.1.3

- Keep small statement imports available without host PUT support, and reconcile uncertain commits before replacing an expired preview or idempotency key.
- Use discoverable statement CSV tools to retain every source row as immutable evidence, with staging, preview/commit, retrieval/export and interrupted-transfer recovery. Keep canonical trade import separate and preserve the legacy fallback when statement tools are unavailable.

## 0.1.2

- Convert searchable and scanned brokerage statements to a complete review CSV. Reconcile source rows, account types and fees before importing supported trades through Skatteguru MCP.

## 0.1.1

- Offer manual downloads, built-in browsing or computer use where supported,
  with separate consent for broker collection and uploads.
- Check broker policies and applicable robots.txt rules before automated access;
  distinguish user consent from broker authorization and respect access restrictions.
- Document E*TRADE's written-authorization requirement and guarantee exclusion.
- Update broker routing, progress guidance and acceptance scenarios. New policy-check
  and collection-choice behaviors await behavioral acceptance testing; no live
  broker, computer-use collection or filing test was performed for this release.

## 0.1.0

- One discoverable Swedish investment tax (K4) skill, published by Skatteguru.
- Account-free calculations and Skatteverket walkthrough guidance, with optional
  Skatteguru onboarding, imports, review, SRU export and PDF audit reports.
- E*TRADE and IBKR workflows, bundled E*TRADE confirmation/order downloaders, and
  guide-based references for other brokers.
- Reproducible installable ZIP, SHA-256 checksum, package validation and offline CI.

Broker research/download workflows and MCP import/review have been tested in the
ChatGPT app. The bundled downloaders have offline tests. Live authenticated
verification of these downloader versions and a complete installation-to-signed-
declaration run remain pending. Filing always requires the user's approval.
