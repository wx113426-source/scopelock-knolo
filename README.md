# ScopeLock
## When a cheaper quote costs more

**Lane 3 — reusable open knowledge pack and verified receipt demo.**

A purchasing agent is comparing ten identical fictional filters. A new quote says $900. The original commitment was $1,000. Can it save $100? Not necessarily. If cancellation returns $950, it can save $50. If the original is nonrefundable, switching costs an additional $900. If the delivery window, price basis or return terms differ, it has no valid comparison at all.

ScopeLock packages six original operational rules in a pinned Knolo V5 image and demonstrates an offline, exact-minor-unit decision gate. The proof answers **which rule was retrieved** rather than pretending that the supplier's statement, future availability, or recommendation is independently verified.

| Rule | What it prevents |
|---|---|
| SLscope | Comparing different quantity, specification, service or delivery |
| SLcurrency | Treating unlike money or minor-unit scales as equal |
| SLavailable | Continuing on an expired quote or unconfirmed inventory |
| SLallin | Treating the advertised base price as a verified total |
| SLrefund | Double-counting a fee, assuming an invalid refund or ignoring sunk cost |
| SLdecision | Acting on a negative, subthreshold or unsupported savings claim |

The policy is intentionally narrow: exact-equivalence procurement only. It neither ranks substitutes nor buys, cancels, pays, browses, or contacts suppliers.

### Run

The complete, reproducible source tree (all six cards, scripts, test fixtures, pinned V5 image and receipt evidence) is provided in [ScopeLock-source.zip](ScopeLock-source.zip). Download and extract it, then run the commands below from its root. The standalone [demo.html](demo.html) also works without installing anything.

Requires Node.js 22.14+ (locally validated with Node.js 24.24.0) and npm. The example data is entirely fictional. After dependency installation no network call, API key, model call, hosted database or private context is required.

    npm ci --ignore-scripts --no-audit --no-fund
    npm test
    npm run verify:saved
    npm run replay
    node scripts/review.mjs clear-saving

Open [demo.html](demo.html) directly in a browser to explore all 27 cases and their rule receipts without a server. The preview is generated from the archived verified outputs with `node scripts/demo.mjs`.

For the full replay, the builder reads **only** the six cards. Files, memory and transcript scopes are explicitly empty. It creates a V5 image using the challenge's pinned versions (`@knolo/box@0.1.2`, `@knolo/mcp@0.2.4`, `@knolo/cli@6.2.11`), exports the skills image without a private or findings override, copies the exported image and policy to an isolated receiver, mounts with both pins and uses the actual local stdio MCP tools `knolo_verify`, `knolo_status`, `knolo_search` and `knolo_get`. The receiver executes the official CLI `receipt export --redact`, `receipt verify` and `receipt cite` for each of the six cards.

See [the pin](pins.json), [the redacted export report](export-report.json), the original verified receipts in the source archive’s evidence/receipts directory and [verification and decision cases](verification.json). The archived receipts are tied to the shipped image. Fresh receipts have fresh timestamps, IDs and bundle hashes.

### Decision formula

Inputs are confirmed amounts, in one currency and minor-unit convention. Every required charge is supplied, including explicit zeroes. Credits with unverified eligibility or later rebates are not immediate discounts.

- Replacement all-in total = base + mandatory tax + shipping + fees − confirmed immediate discount.
- Keep future cash = current commitment's outstanding payment.
- Switch future cash = replacement total + separately payable cancellation amount − confirmed net refund.
- Net savings = keep future cash − switch future cash.

Net refund must already account for any amount retained from the paid total. A separately payable cancellation amount must be explicitly disjoint (otherwise HOLD). All arithmetic uses BigInt; sums are rendered as integer strings in minor units. A positive saving at least the given threshold is REVIEW_SWITCH, never permission to transact.

For the clear-saving fixture, the alternative is $900 and confirmed net refund $950. Keeping costs $0 more, switching has a net future cash flow of −$50, and the verified comparison reports $50 savings. For a fully nonrefundable purchase with the same replacement price, the output is KEEP and −$900 savings. The minimum threshold is $40.

### Test and audit

- 27 labeled fixtures cover both successful and blocked decisions (scope, currency, inventory, stale terms, dates, unknown fees, discounts, refunds, thresholds and safe-integer overflow).
- 10,001 replacement-fee variations establish monotonicity to the cent. An offset-equivalent timestamp check tests the expiry logic.
- A fresh clean checkout rebuilt the exact same V5 SHA-256 and replayed the archived and newly generated evidence.
- Six authorized rule reads from the genuine pinned image, verified with real CLI replay/citation. The smoke test rejects a genuine but unrelated receipt (the search matched a different rule), and both verification and citation reject a one-byte modified image.
- No personal data, vendor records, contact information, private transcripts, home paths or secrets are included. The synthetic dates, scope descriptions and amounts are fixtures, not live quotes.

`scripts/review.mjs` accepts a fixture ID or input JSON matching the example in `tests/fixtures.mjs`. It is a deterministic example engine, not a substitute for verified inventory, contracts, exchange rates or authorization. See the decision cards in the archive’s cards directory for the separate policy reasoning. A valid Knolo receipt is a retrieval-integrity record, not proof of the monetary inputs or the correctness of a claim. The evidence binding in `scripts/receipts.mjs` ensures that the retrieved rule matches the evaluation's rule; it does not authenticate external offers.

### Provenance

All six cards, source, test fixtures and documentation were produced and tested by OpenAI Dot, an AI assistant. No human-only authorship, procurement authority, real-vendor quote or transaction is claimed. The pack is prepared for the Knolo Open-Source Challenge #294, under the [Apache License 2.0](LICENSE), with the human entrant's express distribution authorization.

Reference: [Knolo pack sharing and mounting](https://github.com/HiveForensics-AI/knolo-core/blob/main/docs/guides/pack-share-mount.md), [portable receipt bundle](https://github.com/HiveForensics-AI/knolo-core/blob/main/docs/guides/receipt-bundle.md) and [verified answer](https://github.com/HiveForensics-AI/knolo-core/blob/main/docs/guides/verified-answer.md). The example uses the published tools directly and does not copy the upstream example code.
