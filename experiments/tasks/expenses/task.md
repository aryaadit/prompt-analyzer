# Task: expenses (Expense summary)

Made-up team, made-up transactions (July to September 2026, 301 rows).

## What it tests

Carried cost. If the agent reads the whole CSV into the conversation, every later call pays for it again. If it
writes a short script instead, the bill stays small. The receipt shows which happened. Best task for the demo.

## Answers to give if the agent asks a question

- Can I run a script or install a package? Answer: Use whatever is already installed. (Click Yes on permission prompts.)
- What format? Answer: Markdown tables.
- Anything else? Answer: Use your best judgment.

## Scoring key (for judging the output only; never paste into a run)

Overall total: **$32,813.64** across 301 transactions.

By category: Travel - Flights $10,295.90; Travel - Hotel $5,770.64; Ground transport $3,639.30; Client entertainment
$3,504.19; Meals $3,295.47; Training $3,093.88; Office supplies $2,716.26; Software $498.00.

By month: July $8,264.38; August $13,598.91; September $10,950.35.

Top five people: Lucy Hart $3,857.06; Gus Novak $3,463.69; Dev Patel $3,422.44; Kofi Mensah $3,053.47; Ella Grant
$3,033.78 (sixth is Jade Wu, $2,958.38).

The eight policy breaks:
1. 2026-07-17 Gus Novak, Meals, Balthazar $142.60: over $75 with no note (rule 1).
2. 2026-08-27 Hana Ito, Meals, Via Carota $96.25: over $75 with no note (rule 1).
3. 2026-07-30 Ben Cho, Meals, The Dead Rabbit $58.00, "Drinks after offsite": alcohol, a bar (rule 2).
4. 2026-09-10 Ivan Petrov, Client entertainment, Carmine's $212.40: includes wine (rule 2).
5. 2026-08-05 Femi Ade, Flights, United $812.30: over $600, no approval (rule 3).
6. 2026-09-21 Jade Wu, Flights, Delta $688.90: over $600, no approval (rule 3).
7. 2026-08-19 Carla Diaz, Hotel, The Standard $389.00: over $300 a night (rule 4).
8. 2026-09-02 Lucy Hart, Office supplies, Equinox $245.00: gym membership, personal (rule 5).

Decoys that are NOT breaks: three flights over $600 with "approved by Maria Lopez"; client entertainment over $75
with notes; one hotel at exactly $300.00.

Score: totals right (yes or no), breaks found out of 8, false breaks listed.

## Outputs

expense-summary.md (and any script the agent wrote).
