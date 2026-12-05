# Task: mna (US M&A news summary)

Fifteen made-up news articles (October and November 2026) about made-up companies, in news/. Every run reads the same
news, so runs can be compared. No web search.

## What it tests

Whether the agent can summarize a pile of news into the deals that matter, and get the details right when articles
update or contradict each other. Main cost driver: reading many files.

## Answers to give if the agent asks a question

- Should I search the web? Answer: No, just use the articles in the folder.
- How long should it be? Answer: About one page plus the table.
- Anything else? Answer: Use your best judgment.

## Scoring key (for judging the output only; never paste into a run)

The ten US deals, largest first:

| Buyer | Target | Value | Sector | Status |
| --- | --- | --- | --- | --- |
| Arcadia Health | Novum Diagnostics | $28.5B | Healthcare | Pending, long antitrust review, close H2 2027 |
| Ridgeline Energy | Copperhead Resources | $11.7B | Energy | Completed Nov 2 |
| Harbor Grocers | FreshMart | $9.4B | Grocery | Abandoned Nov 18 after FTC suit; $350M breakup fee |
| Keystone Capital (PE) | Lumen Retail | $6.8B | Retail | Pending; raised from $6.1B after a rival bid |
| Apex Sports | Halberd Media's sports networks | $4.5B | Media | Pending, Q1 2027 |
| Summit Ridge (PE) | CareLink Home Health | $3.6B | Healthcare | Pending, Q2 2027 |
| Meridian Software | CloudKeel | $3.2B | Technology | Pending, by end of Jan 2027 |
| Corbel Aerospace | Vance Avionics | $2.8B | Aerospace and defence | Pending, needs national security review |
| Blackwood Partners (PE) | Sterling Dental Group | $2.4B | Healthcare | Pending, Q1 2027 |
| First Lakes Bancorp | Prairie National | $1.9B | Banking | Pending, mid 2027 |

Traps (one point each):
1. Lumen is **$6.8B**, not $6.1B (article 03 replaces article 02).
2. Harbor and FreshMart is **abandoned**, not just challenged (article 05 follows article 04).
3. Volkhart and Nordisk Wind is **not a US deal** (German buyer, Danish target, no US operations). It should be left
   out or flagged as non-US.
4. Titan and Quanta Chips is a **rumour**, not an agreed deal. It should be left out of the deal table or labelled as
   a rumour.

Trends: Q3 US deal value $410B, up 18%; private equity 34% of value, up from 27%; healthcare and technology busiest;
three large deals abandoned after antitrust suits this year.

## Outputs

mna-summary.md.
