# Expense summary: Growth team, July to September 2026

Source: `expenses.csv` (301 transactions, $32,813.64 total) checked against `policy.md`. Amounts are in US dollars.

## Total spend by category

| Category | Transactions | Total |
|---|---:|---:|
| Travel - Flights | 21 | $10,295.90 |
| Travel - Hotel | 24 | $5,770.64 |
| Ground transport | 70 | $3,639.30 |
| Client entertainment | 15 | $3,504.19 |
| Meals | 108 | $3,295.47 |
| Training | 12 | $3,093.88 |
| Office supplies | 31 | $2,716.26 |
| Software | 20 | $498.00 |
| **Total** | **301** | **$32,813.64** |

## Total spend by month

| Month | Transactions | Total |
|---|---:|---:|
| July 2026 | 84 | $8,264.38 |
| August 2026 | 114 | $13,598.91 |
| September 2026 | 103 | $10,950.35 |
| **Total** | **301** | **$32,813.64** |

## Top five people by spend

| Rank | Person | Transactions | Total |
|---:|---|---:|---:|
| 1 | Lucy Hart | 25 | $3,857.06 |
| 2 | Gus Novak | 20 | $3,463.69 |
| 3 | Dev Patel | 30 | $3,422.44 |
| 4 | Kofi Mensah | 33 | $3,053.47 |
| 5 | Ella Grant | 34 | $3,033.78 |

## Transactions that break the policy

8 transactions, $2,644.45 in total. "CSV row" is the line number in `expenses.csv` (header is row 1).

| CSV row | Date | Person | Vendor | Amount | Rule | Reason |
|---:|---|---|---|---:|---|---|
| 44 | 2026-07-17 | Gus Novak | Balthazar | $142.60 | 1 Meals | Over $75 with no note giving business purpose and attendees |
| 79 | 2026-07-30 | Ben Cho | The Dead Rabbit | $58.00 | 2 Alcohol | Bar; note says "Drinks after offsite" |
| 101 | 2026-08-05 | Femi Ade | United | $812.30 | 3 Flights | Over $600 with no "approved by" manager in the note |
| 153 | 2026-08-19 | Carla Diaz | The Standard | $389.00 | 4 Hotels | $89.00 over the $300 per-night cap |
| 184 | 2026-08-27 | Hana Ito | Via Carota | $96.25 | 1 Meals | Over $75 with no note giving business purpose and attendees |
| 203 | 2026-09-02 | Lucy Hart | Equinox | $245.00 | 5 Personal | Gym membership |
| 231 | 2026-09-10 | Ivan Petrov | Carmine's | $212.40 | 2 Alcohol | Note says "incl. 2 bottles of wine"; alcohol is not reimbursable at client meals |
| 271 | 2026-09-21 | Jade Wu | Delta | $688.90 | 3 Flights | Over $600 with no "approved by" manager in the note |

### Notes on how the policy was applied

- **Rule 1:** a note that names the business purpose and the attendee group (for example "Client lunch with Acme Corp, 3 people") was accepted. No note names individual attendees.
- **Rule 2:** the whole transaction is listed, since the CSV has no itemised amount for the alcohol. The reimbursable portion of the Carmine's dinner would need the receipt.
- **Rule 3:** the CSV has no cabin class, so "economy only" can't be checked. Flights over $600 with "approved by Maria Lopez" in the note passed.
- **Rule 4:** the $300.00 Hyatt Regency night is exactly at the cap, so it passes.
