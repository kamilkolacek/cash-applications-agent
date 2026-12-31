# Executive Memo: Daily Cash Application, Nov 16, 2026

Dec 30, 2026 · Kamil Kolacek

**To:** Chief Financial Officer and Corporate Controller, Lumina Streaming Co.
**From:** Kamil Kolacek
**Re:** Cash application for the Nov 16, 2026 deposits: what was matched, what is held, and the decisions needed before the journal is approved

*Illustrative memo. Lumina Streaming Co., its customers and every figure below come from the synthetic sample data in this repository and from a fresh run of the agent on it. It is written as of the run, before anyone has approved the journal. Nothing here is accounting or audit advice.*

Lumina received 38 deposits worth $6,188,951.06 on Nov 16, 2026. The agent matched 28 of them ($5,561,625.39, or 89.9% of the value) to open invoices by fixed rules, and recommended a resolution for each of the other 10 ($627,325.67). An independent review agreed with all ten. If the Controller approves the batch as recommended, $6,143,235.39 (99.3% of the day's cash) is applied to customer invoices, three deposits worth $45,715.67 stay in Unapplied Cash, and $3,400.00 moves to customer deductions for Ad Sales to validate. Open receivables fall from $13.91M to $7.76M. Nothing has been posted: the journal waits for a named approver, and two of the ten calls deserve a closer look before that approval is given.

## The day's cash

| Method | Deposits | Amount |
| --- | --- | --- |
| ACH | 27 | $2,259,381.23 |
| Wire | 7 | $1,473,301.16 |
| Lockbox (checks) | 4 | $2,456,268.67 |
| **Total** | **38** | **$6,188,951.06** |

The deposit file tied to the bank statement's control totals (38 credits, $6,188,951.06) before any matching began. Had it not tied, the agent would have stopped.

## How the deposits were matched

| How | Deposits | Amount | Note |
| --- | --- | --- | --- |
| Remittance advice (EDI or lockbox) | 5 | $2,690,539.17 | Includes two invoices paid net of a $6,200.00 credit memo |
| Invoice number on the payment | 15 | $2,303,752.51 | |
| Amount equals one open invoice | 5 | $302,583.46 | One cited an invoice number that does not exist |
| Wire short by a bank fee | 1 | $214,975.00 | $25.00 fee charged to Bank Fees (610500) |
| Two invoices that sum to the payment | 1 | $37,175.25 | The only pair among the customer's four open items |
| Short by a small balance | 1 | $12,600.00 | $8.40 written off (650200), inside the $10.00 limit |
| **Matched by rule** | **28** | **$5,561,625.39** | 73.7% of deposits, 89.9% of value |
| Exceptions | 10 | $627,325.67 | Each with a recommendation |
| **Total** | **38** | **$6,188,951.06** | |

- **Remittance advice carries the most value.** Five deposits with an advice account for 43% of the day's cash. Getting more customers to send one is the cheapest way to raise the match rate.
- **The write-off limits held.** The agent may write off up to $10.00 of a small balance and up to $50.00 of a wire fee. Any larger shortfall became an exception for a person to decide.

## The ten exceptions

| Payer | Amount | Issue | Recommendation | Owner |
| --- | --- | --- | --- | --- |
| Bluewater Telecom | $155,000.00 | Installment 1 of 2 on INV-24191 | Apply; leave $155,000.00 open | Partner Finance |
| Orbit Holdings | $128,640.00 | Parent paid its subsidiary's invoice | Apply to Orbit Media EMEA's INV-24221 | AR |
| Kestrel Foods | $81,600.00 | Paid $85,000.00 invoice less a makegood | Apply; $3,400.00 to Deductions (120300) | Ad Sales |
| Meridian Auto Group | $66,750.00 | Paid $4,750.00 more than the invoice cited | Apply the excess to INV-24202, which it equals | AR |
| Northstar Media Group | $57,420.00 | Bank shows an abbreviated name | Apply to INV-24211, an exact amount match | AR |
| Brightline Media Agency | $48,000.00 | Two sets of invoices equal the payment | Apply to the October invoices the remittance names | AR |
| Pinecrest Studios | $44,200.00 | Cited another customer's invoice | Apply to its own INV-24518 (digits transposed) | AR |
| Solstice Insurance | $23,500.00 | Invoice already paid on Nov 6 | Hold; ask for refund or credit instructions | AR, Treasury |
| J Smith Holdings | $12,345.67 | Payer not a customer | Hold; trace with the bank | AR |
| Northside Media Group | $9,870.00 | Name resembles a customer; amount ties to nothing | Hold; trace with the bank | AR |

- **Seven are applied, three are held.** The agent holds cash whenever the evidence does not point to one customer. Cash applied to the wrong customer is harder to unwind than cash left unapplied for a day.
- **Two calls deserve a closer look.** Pinecrest cited Harbor Light Films' INV-24581 ($61,900.00). Applying to Pinecrest's own $44,200.00 invoice is well supported, but holding until Pinecrest confirms is the cautious alternative. The Solstice duplicate is held, not moved onto another open invoice, so the customer is not shown as having paid something it did not intend to.
- **The agent cannot invent an answer.** Each recommendation is one of a fixed menu of options the matching engine computed. Claude chose among them and explained why; it cannot change an amount or add an option.

## After approval

| Measure | Amount |
| --- | --- |
| Cash applied to open invoices | $6,143,235.39 |
| Left in Unapplied Cash (3 deposits) | $45,715.67 |
| Moved to Customer Deductions (120300) | $3,400.00 |
| Wire bank fees and small-balance write-off | $33.40 |
| Open receivables, before and after | $13,907,918.44 to $7,761,249.65 |
| Receivables past due at Nov 16, before and after | $9,580,574.34 to $4,518,869.72 |

The journal has 35 balanced entries and 91 lines, with $6,152,868.79 of debits: the cash applied, plus the deduction, the fee, the write-off and the $6,200.00 credit memo used in one remittance. Of the 50 open items touched, 49 close in full; Bluewater's INV-24191 keeps $155,000.00 open for the second installment. The three held deposits get no entry and stay in Unapplied Cash, where treasury booked them on receipt.

## Decisions needed

1. **Approve the batch (Controller).** Read the approver summary and the independent review, then run the approval step with a name. Only then is the ERP import file written. If any call is wrong, change it, re-finalize and approve the corrected batch.
2. **Pinecrest (AR).** Confirm the application to INV-24518 with Pinecrest, or hold the $44,200.00 until they do.
3. **Solstice duplicate (AR and Treasury).** Confirm the $23,500.00 duplicate with the customer and agree a refund or a credit. Treasury should note the possible refund.
4. **Two unknown payers (AR).** Trace the $22,215.67 from J Smith Holdings and Northside Media Group with the bank. Neither should sit on any customer's account until traced.
5. **Kestrel makegood (Ad Sales).** Validate the $3,400.00 deduction against the October campaign's delivery, then issue a credit memo or rebill.
6. **Bluewater installment (Partner Finance).** Record the due date of the second $155,000.00 payment.
7. **Customer master (AR).** Add the abbreviated Northstar bank name as an alias, so the same payment matches by rule next time.

## How this was produced

The open-source cash application agent loaded the deposits, remittance advices, bank control totals, customer master and AR open items, tied them out, and ran a fixed matching waterfall in Python. Claude Code recommended one engine option for each exception, a separate reviewer agent checked each one, and Python rebuilt and fingerprinted the journal. Every figure here comes from that run (`summary.json`, `facts.md`, `applications.csv`, `journal_entries.csv`, `ar_after.csv`) or from the repository's own AR data. The receivables balances and aging are computed from `ar_open_items.csv` and `ar_after.csv` at the Nov 16 value date. Nothing was posted, imported or sent to a customer.
