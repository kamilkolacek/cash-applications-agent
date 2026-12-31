# Client docs

Six pieces for taking the cash application agent to a client, a CFO or a board. Each comes as a PDF to send; the memos and the guide also have a Markdown copy that reads on GitHub, and the two decks come as editable PowerPoint in Arial.

| # | Document | For | Files |
|---|---|---|---|
| 1 | Executive memo | A CFO and Controller: the Nov 16, 2026 deposits, how they were matched, the ten exceptions, the effect on receivables and the decisions needed before approval | [Markdown](01-executive-memo.md) · [PDF](01-executive-memo.pdf) |
| 2 | Controls and risk memo | The Controller, internal audit or an audit committee: where the agent sits, control matrix, segregation of duties, data handling, audit trail, AI risks, open gaps | [Markdown](02-controls-and-risk-memo.md) · [PDF](02-controls-and-risk-memo.pdf) |
| 3 | Board presentation, 9 slides | An audit committee: summary, matching, the exceptions, the calls to check, receivables, controls and the journal, decisions | [PowerPoint](03-board-presentation.pptx) · [PDF](03-board-presentation.pdf) |
| 4 | Cash application dashboard, 2 pages | A one-glance view: headline figures, matching by rule, the exceptions, receivables aging before and after, payment methods, the journal, follow-ups and checks | [PDF](04-cash-application-dashboard.pdf) |
| 5 | Client pitch deck, 11 slides | A first meeting with a prospective client: problem, results, the hard cases, how it works, controls, a 4-week pilot and pass marks | [PowerPoint](05-client-pitch-deck.pptx) · [PDF](05-client-pitch-deck.pdf) |
| 6 | Overview and instructions | The AR and Controller team that runs it each day: inputs, commands, outputs, how to review and how the journal reaches the ERP | [Markdown](06-overview-and-instructions.md) · [PDF](06-overview-and-instructions.pdf) |

Documents 1, 3 and 4 are written as if for the fictional Lumina Streaming Co. on the Nov 16, 2026 value date, before anyone approves the journal. Every figure comes from a fresh run of the agent on the repository's sample data (Dec 30, 2026): `scripts/run_cash_app.py`, then `scripts/finalize_run.py` with the committed recommendations in [`docs/examples/sample_run/resolutions.json`](../docs/examples/sample_run/resolutions.json). That run's output matched the committed [sample run](../docs/examples/sample_run/) file for file, apart from timestamps and the code version in the audit log and state file, and the approver workbook matched cell for cell; all 46 tests passed and the eval scorecard was 38 of 38 and 10 of 10. The receivables balances and aging (open items $13,907,918.44 before and $7,761,249.65 after; past due at Nov 16 $9,580,574.34 and $4,518,869.72) are computed from [`data/synthetic/ar_open_items.csv`](../data/synthetic/ar_open_items.csv) and the run's `ar_after.csv`, because the agent does not report them itself. The dashboard and decks round to the dollar.

What these documents work around:

- **Journal entries per deposit.** The main README's outputs table describes `journal_entries.csv` as one balanced entry per deposit. The run has 35 entries for 38 deposits: the three held deposits get no entry and stay in Unapplied Cash. These documents say "one entry per applied deposit".
- **Customer columns for two deposits.** In `applications.csv` and `match_results.csv`, the Pinecrest Studios deposit (DEP-20261116-003) shows Harbor Light Films, whose invoice Pinecrest cited, and the Northside deposit (DEP-20261116-021) shows Northstar Media Group, the closest name. The cash goes to Pinecrest's own INV-24518 and the Northside deposit is held, which is what the workbook, the journal and `ar_after.csv` show. These documents follow the workbook and journal, and the controls memo lists the labels as a gap.
- **Journal debits and cash applied differ.** Debits of $6,152,868.79 exceed the $6,143,235.39 of cash applied by the $3,400.00 deduction, the $25.00 wire fee, the $8.40 write-off and a $6,200.00 credit memo used in one remittance. This is not an error; the memo and decks explain it.
- **Judgment result.** The 10 of 10 is a best case, because the planted cases and the resolution playbook were written together. A blind test on a client's own past days is the real measure.

The repository's own [approver summary](../docs/examples/sample_run/summary.md), [independent review](../docs/examples/sample_run/review.md), approver workbook and narrated video in [`media/`](../media/) stay as they are. The figures in the video were not re-checked for these documents.

Targets and names in [brackets] in the controls memo, the board deck's decision dates and the pitch deck are placeholders to fill in per client.

Nothing here is accounting, audit or legal advice. The company, its customers, its bank and its receipts are made up, and no firm has reviewed or endorsed these documents.
