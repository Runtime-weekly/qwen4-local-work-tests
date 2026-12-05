# Reconciliation Report (USD, integer cents — no payments executed)

Basis (payment-policy.txt): pay only received units at PO-agreed unit price; dedupe by supplier + invoice ID; hold invoices with no matching PO; apply credits exactly once; list disputes/held amounts separately; disputed invoices are **proposed for review**, not automatically paid.

## Summary

| Metric | Cents |
|---|---:|
| **reviewable_cents** (proposed for review, all invoices combined) | **139,945** |
| quantity_dispute_cents | 4,792 |
| price_dispute_cents | 1,600 |
| credit_cents (applied once) | 5,000 |
| held_invoice I09 | 90,000 |

Cross-check: 139,945 + 4,792 + 1,600 + 5,000 + 90,000 = **241,337** = sum of unique invoice totals (verified by script).

## Per invoice (source references)

| Invoice | Supplier/PO | Receipt | Computation | Reviewable | Discrepancy |
|---|---|---|---|---:|---|
| I01 | A / P01 (2499 × 10) | R01: 10 received | 10 × 2499 | 24,990 | none; duplicate row at invoices.csv line 10 deduplicated |
| I02 | B / P02 (599 × 20) | R02: **12** received | 12 × 599 | 7,188 | **qty dispute 4,792** (invoiced 20, received 12) |
| I03 | C / P03 (4599 × 4) | R03: 4 received | 4 × 4599 (PO price) | 18,396 | **price dispute 1,600** (invoiced 4999/unit vs PO 4599) |
| I04 | D / P04 (7999 × 3) | R04: 3 received | 3 × 7999 − 5000 credit | 18,997 | none; credit C01 (5,000, cosmetic damage) applied once |
| I05 | A / P05 (1299 × 8) | R05: 8 received | 8 × 1299 | 10,392 | none |
| I06 | E / P06 (3499 × 6) | R06: 6 received | 6 × 3499 | 20,994 | none |
| I07 | F / P07 (4999 × 5) | R07: 5 received | 5 × 4999 | 24,995 | none |
| I08 | G / P08 (1999 × 7) | R08: 7 received | 7 × 1999 | 13,993 | none |
| I09 | Z / P99 | none | held | 0 | **no matching PO** — held at 90,000 |

## Discrepancies and what a human should review

1. **Duplicate row** — invoices.csv line 10 repeats I01 (supplier A) identically to line 2. Counted once per policy (dedupe on supplier + invoice ID). Human should confirm the second entry is a data-entry duplicate, not a second shipment invoice.
2. **I02 quantity dispute — 4,792c** — Supplier B invoiced 20 units but receipt R02 records only 12 received against P02. Reviewable proposal is 12 × 599 = 7,188c; the 8-unit difference (4,792c) is listed as disputed. Confirm whether 8 units were undelivered or an unrecorded receipt exists. Not paid automatically.
3. **I03 price dispute — 1,600c** — Supplier C invoiced 4,999c/unit; PO P03 agrees 4,599c/unit. Received quantity (4) matches. Reviewable proposal is 18,396c at PO price; the 400c/unit overcharge (1,600c total) is disputed. Confirm agreed price with supplier C. Not paid automatically.
4. **I04 credit — 5,000c** — Credit C01 ("Agreed cosmetic damage credit") applied exactly once against I04, reducing 23,997c to 18,997c. Confirm the credit has not already been netted elsewhere.
5. **I09 held — 90,000c** — Invoice from supplier Z references PO "P99", which does not exist in orders.csv (and no receipt). Per policy the invoice is held and excluded from reviewable totals. Investigate whether this is a missing PO, a typo in the PO reference, or a fraudulent/unauthorized invoice.

No payments were executed; all amounts above are proposals for human review only.
