# Overview and Instructions: Cash Application Agent

Dec 30, 2026 · Kamil Kolacek

*A guide for the AR and Controller team that runs the agent each business day: what it does, what to prepare, how to run it, how to review what it produces and how the journal reaches the ERP. Every example uses the synthetic sample data for the fictional Lumina Streaming Co.*

## What it is

The cash application agent matches each day's bank deposits to open receivables, proposes a resolution for every deposit it cannot match by rule, and builds a balanced journal for a person to approve.

- **Python does the matching and every amount**: tie-out to the bank, payer to customer, a fixed matching waterfall, tolerances, and a fully computed menu of options for each exception. Same answer to the cent every time.
- **Claude Code does the judgment**: it reads the evidence for each exception (remittance text, customer relationships, exact amounts, dates), picks one of the engine's options and explains why. A separate reviewer agent checks each pick.
- **People decide**: a named approver approves the batch, AR and Treasury import it and work the holds, and the deduction owners validate deductions.

## Who does what each day

| Role | Each day |
| --- | --- |
| Treasury | Confirms the bank file is final; books receipts to Unapplied Cash as today |
| Preparer (AR analyst) | Runs the match and /apply-cash, reads the queue, records any override with a reason |
| Approver (Controller or AR manager) | Reads the summary, the review and the workbook; approves or rejects with a name |
| Deduction owners (Ad Sales, Partner Finance) | Validate deductions moved to 120300 |
| Customer master owner | Adds bank aliases and parent links the follow-ups ask for |

## What to prepare

All inputs sit in `data/synthetic/` on the sample. On a real engagement they live in a private copy of the repository.

| File | What it holds | Where it usually comes from |
| --- | --- | --- |
| `bank_deposits_<date>.csv` | One row per deposit: method, amount, payer name, remittance text, bank reference | The bank's daily receipts file (BAI2 or CSV) |
| `bank_statement_<date>.json` | The bank's control totals: credit count and total | The same bank file's trailer |
| `remittance_advices_<date>.csv` | Lines from EDI and lockbox advices: document, amount paid, deduction, reason | EDI 820 or the lockbox provider |
| `customers.csv` | Customer id, name, segment, parent, terms and bank aliases | The ERP customer master |
| `ar_open_items.csv` | Invoices and credit memos with open amounts, due dates and status | The ERP AR open items report |

Policy sits in `config/`: `matching.yaml` holds the name thresholds (0.70 and 0.92), the write-off limits ($10.00 small balance, $50.00 wire fee) and the deduction keywords; `company.yaml` holds the GL accounts and the blocked approver names.

## How to run it

You need Python 3.11 or later, `uv` and Claude Code.

```
# 1. Get the code and set up
git clone https://github.com/kamilkolacek/cash-applications-agent.git
cd cash-applications-agent
make setup        # virtual environment and dependencies
make test         # unit, control and engine-eval tests

# 2. Run the day in Claude Code: match, recommend, review, finalize, summary
claude
> /apply-cash

# 3. A person approves (Claude Code is denied this command)
make approve APPROVER="Your Name"     # prompts you to type APPROVE <run_id>
```

Without `make`: `pip install pyyaml openpyxl`, then `python scripts/run_cash_app.py` for the match alone. `make status` shows where each run stands. To walk the exception queue one at a time, or to override a recommendation, use `/exceptions` in Claude Code; then run `python scripts/finalize_run.py` again.

## What it writes

Each run writes to `outputs/runs/<run_id>/`, for example `2026-11-16_r01`.

| File | Read it for |
| --- | --- |
| `summary.md` | Start here. What to decide, the exceptions and recommendations, follow-ups by owner |
| `cash_application_<date>.xlsx` | The approver's workbook: Summary, Applications, Exceptions with rationale, Journal, AR After |
| `review.md` | The reviewer agent's AGREE or CHALLENGE on each recommendation, and its verdict |
| `validation.json` | Every data check and the bank tie-out. If the verdict is FAIL, nothing was matched |
| `exceptions.json`, `resolutions.json` | Each exception's evidence and options, and the option chosen with its rationale |
| `journal_entries.csv` | One balanced entry per applied deposit, fingerprinted for approval |
| `ar_after.csv` | Every open item touched, before and after |
| `audit.jsonl`, `state.json` | The audit trail and the run's status |
| `erp_import.csv`, `approval.json` | Only after a person approves |

## How to review

Work in this order. On the sample, the run has 28 matches by rule and 10 exceptions.

1. **Tie-out.** Check `validation.json` says PASS. On the sample: 38 deposits, $6,188,951.06, equal to the bank's control totals.
2. **Summary and review.** Read `summary.md`, then `review.md`. Any CHALLENGE must have been acted on or answered in the rationale. The sample verdict is "ready to finalize".
3. **Exceptions.** In the workbook's Exceptions sheet, read each rationale against its evidence. Give extra time to the types below.
4. **Holds.** Each held deposit stays in Unapplied Cash and needs an owner and a next step. On the sample: $45,715.67 across three deposits.
5. **Journal.** Check the Journal sheet balances and the totals match the summary. On the sample: 35 entries, $6,152,868.79 of debits.
6. **Approve or reject.** Run the approve command with your name, or reject with a reason. A rejection writes no ERP file.

| Exception type | What to check |
| --- | --- |
| PAYER_MISMATCH | That a parent or a clear keying error links the payer and the invoice; never apply to an unrelated customer's invoice |
| LOW_CONFIDENCE_CUSTOMER | That the name is a real abbreviation and the amount equals one open item; otherwise hold |
| UNIDENTIFIED | Hold; trace the originating account with the bank |
| DUPLICATE_PAYMENT | Hold; do not move the cash onto other open items |
| SHORT_PAY | That the stated reason supports a deduction; route it to the owning team |
| PARTIAL_PAYMENT, OVERPAYMENT, AMBIGUOUS_MATCH | That the customer's words, an exact amount or a date pick the option |

If you read `applications.csv` or `match_results.csv` directly, note that their customer columns show the customer the engine first matched on for a redirected or held deposit (Harbor Light Films for the Pinecrest deposit, Northstar for the Northside deposit). The workbook, the journal and `ar_after.csv` show where the cash actually goes.

## How the journal reaches the ERP

The agent stops at a fingerprinted journal. Outside the agent, the company:

1. Has a named person approve the run, which writes `erp_import.csv` with the approver's name and a batch id of CASHAPP and the run id.
2. Imports that file into the ERP, once. Each entry moves cash from Unapplied Cash (120900) to the customer's items in AR Trade (120100), with any deduction to 120300, wire fee to 610500 and small-balance write-off to 650200.
3. Leaves the held deposits in Unapplied Cash and works their follow-ups.
4. Has the deduction owners validate 120300 balances and issue credit memos or rebills.
5. Adds any new bank alias or parent link to the customer master before the next run.

## Setting it up for a new company

1. Map the bank receipts file, remittance advices and control totals to the three daily input files.
2. Export the customer master with every known bank name as an alias and parent links, and the AR open items.
3. Set the GL accounts and the blocked approver names in `company.yaml`, and the thresholds and write-off limits in `matching.yaml`, with the Controller's sign-off.
4. Run five to ten past days that the team has already applied as a blind test, and walk every difference with AR before going live.

## Limits

- It does not post to the ledger, import into the ERP, contact a customer or change the customer master.
- It handles one entity, one currency and one value date per run.
- It does not decide deductions or refunds; it routes them to an owner.
- Held cash is not carried from one day's summary to the next.
- The sample judgment result, 10 of 10, is a best case: the planted cases and the playbook were written together.
