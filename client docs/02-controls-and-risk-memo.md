# Controls and Risk Memo: Cash Application Agent

Dec 30, 2026 · Kamil Kolacek

**To:** [Client Name] Corporate Controller, Internal Audit and the Audit Committee
**From:** Kamil Kolacek
**Re:** Control design of the cash application agent ahead of a pilot

*This memo assesses control design only, on synthetic sample data for the fictional Lumina Streaming Co. It is not an audit opinion, a SOX assessment or accounting advice.*

The cash application agent sits between the bank's daily receipts file and the ERP. It ties the deposits to the bank's control totals, matches them to open receivables by fixed rules, and proposes a resolution for every exception, then builds a balanced journal and stops. It cannot post to the ledger, contact a customer, change the customer master, write off more than its stated limits or approve its own work. A named person must approve the journal before the ERP import file even exists, and the approval fails if any input or the journal has changed since it was built. The main residual risks are a plausible but wrong recommendation that the reviewer and the approver both accept, an approver's name that is typed rather than tied to a login, an independent review that the workflow asks for but the code does not enforce, and customer and remittance data that is sent to an AI model in the judgment step.

## Where the agent sits in the cash cycle

Treasury still books each receipt to Unapplied Cash, and AR still owns the customer relationship. The agent replaces the daily manual matching in between.

| Step | Who | What happens | Stops the run if |
| --- | --- | --- | --- |
| 1. Load and tie out | Python | Loads deposits, remittance advices, bank control totals, customer master and AR open items; fingerprints every input file | Deposit count or total differs from the bank statement, or any of the data checks fails |
| 2. Match | Python | Payer to customer by name and alias, then remittance advice, invoice reference, exact amount and combinations; bank fee and small-balance tolerances | Not a stop; anything outside policy becomes an exception with a computed menu of options |
| 3. Recommend | Claude Code | Reads the evidence for each exception and picks one option, with a rationale, a follow-up and an owner | Not a stop; output is a recommendation only |
| 4. Independent review | Reviewer agent | Checks each choice against the evidence and the playbook; marks it AGREE or CHALLENGE | Not a stop in code; the workflow tells Claude to act on every challenge |
| 5. Finalize | Python | Re-runs the engine on the fingerprinted inputs, takes each plan from that run, builds the journal and fingerprints it | An option the engine did not offer, a missing resolution, a rationale under 40 characters, or a changed input |
| 6. Approve | A named person | Reads the summary and workbook, types APPROVE and the run id; the ERP import file is written | The name is blank or a blocked name, the confirmation is wrong, or the journal or inputs changed |
| 7. Import and follow up | AR, Treasury, owners | Imports the batch, works the holds, deductions and follow-ups | Outside the agent |

## Control matrix

| Objective | Risk | Control in the agent | Control the client adds | Evidence |
| --- | --- | --- | --- | --- |
| Complete and accurate inputs | A partial or duplicated bank file is applied | Deposit count and total must equal the bank's control totals; unique deposit and document ids; every remittance links to a deposit | Treasury confirms the day's bank file is final before the run | validation.json |
| Cash on the right customer | A look-alike payer name or a wrong reference moves cash to another customer | Name scores below 0.92 become exceptions, not matches; a payer with no customer match can only be held; the playbook forbids applying to an unrelated customer's invoice and the reviewer checks it | AR maintains bank aliases in the customer master | match_results.csv, exceptions.json |
| Write-offs within authority | Shortfalls are written off to make a match | Small balances up to $10.00 and wire fees up to $50.00 only; anything larger is a deduction, an open balance or a hold | Controller sets the limits in matching.yaml and reviews any change | config/matching.yaml, journal_entries.csv |
| Deductions tracked | A customer's deduction disappears into a write-off or a short open balance | Stated deductions move to 120300 with an owner and a follow-up | Ad Sales or Partner Finance clears 120300 on a set cycle | resolutions.json, summary.md |
| AI cannot change amounts | The judgment step alters a figure or invents a resolution | Claude can only pick an option id; finalize re-runs the engine and takes every amount from it | None needed | Control tests: invented option, edited amounts |
| No invented figures in the summary | A summary or rationale quotes a figure that is not in the run | A hook blocks any summary or rationale with a dollar or percent figure not in the run's output | Approver reads the workbook, not only the summary | check_summary.py, hook |
| Recommendations reviewed | A wrong call goes straight to the approver | Reviewer agent checks every recommendation and writes review.md | Approver reads review.md and every hold before approving | review.md |
| Authorization before posting | A journal is imported without approval | No ERP file until a named person approves with a typed confirmation; Claude Code is denied the approval command and the approval files | Approver is not the preparer; write access to approval files is restricted | approval.json, audit.jsonl |
| Journal integrity | The journal is edited between review and import | Journal fingerprint stored at finalize; approval refuses a changed journal, a changed input or an unbalanced batch | ERP checks the batch id CASHAPP-run id is imported once | state.json, approval.json |
| Complete audit trail | Who did what cannot be shown | Append-only audit log per run: inputs, validation, matching, resolutions accepted, journal built, approval | Keep each approved run with its evidence for the retention period | audit.jsonl |

## Segregation of duties

| Role | Does | Must not |
| --- | --- | --- |
| Treasury | Books receipts to Unapplied Cash; confirms the bank file is final | Approve the cash application journal |
| Preparer (AR analyst) | Runs the agent and the judgment step, works the exception queue, records any override with a reason | Approve the same run |
| Approver (Controller or AR manager) | Reads the summary, review and workbook; approves or rejects the batch | Prepare the same run or edit its resolutions |
| Deduction owners (Ad Sales, Partner Finance) | Validate deductions in 120300; issue credit memos or rebills | Write off a deduction without approval |
| Customer master owner | Adds bank aliases and parent links the agent suggests | Change the master during a run |

## Data handling

| Step | Where it runs | What leaves the machine |
| --- | --- | --- |
| Tie-out, matching, finalize, journal, workbook, approval | Locally, Python with two libraries (pyyaml, openpyxl), no network calls, no API key | Nothing |
| Recommendation and review (Claude Code /apply-cash) | Claude Code session on the same machine | Exception details, remittance text, payer names, the customer master and the open items the calls need, sent to Anthropic's model under the client's Claude account terms |

The sample bank statement shows only the last four digits of the bank account, and the inputs hold no card or account numbers. Real remittance text can still carry contact names or bank details. Before real data goes through the judgment step, the client should confirm that its AI policy allows it. Real files and outputs belong in a private copy of the repository, never the public one.

## Audit trail

| Recorded today | File |
| --- | --- |
| Every data check and the bank tie-out, with its verdict | validation.json |
| Every deposit's match, rule, confidence and evidence | match_results.csv |
| Each exception's evidence and the full menu of computed options | exceptions.json |
| Claude's choice, rationale, follow-up and owner for each exception | resolutions.json |
| The reviewer's AGREE or CHALLENGE on each choice | review.md |
| Each step with time, actor, input fingerprints, choices and journal fingerprint | audit.jsonl |
| The journal, one entry per applied deposit, balanced | journal_entries.csv |
| Approver, decision, journal and import fingerprints | approval.json (after approval) |

## AI-specific risks

| Risk | How it could happen | Mitigation in the design | Residual risk |
| --- | --- | --- | --- |
| Plausible wrong call | Claude applies cash on weak evidence, such as a similar name, or picks an offered option that puts cash on another customer (the Pinecrest menu includes applying to Harbor Light's invoice) | The playbook asks for an exact amount or a stated relationship; holding is always an option; the reviewer checks each call | A confident call that the reviewer and the approver both accept. Read closely every call that applies cash to another customer |
| Reviewer shares the recommender's blind spots | The reviewer is the same model with a different brief | It reads the evidence again and must name an offered option to challenge | The human approver is the real second check |
| Instructions hidden in remittance text | A payer writes text meant to steer the model | Claude can only pick an offered option; it cannot change an amount or a customer | Low; reviewers should flag remittance text that reads like an instruction |
| Figures quoted wrongly | A rationale or summary cites a figure that is not in the run | The hook and check_summary.py block untraceable figures | Low |
| Overstated accuracy | The sample's 10 of 10 is read as a promise | The planted cases and the playbook were written together, so 10 of 10 is a best case | A blind test on the client's own past days is the real measure |

## Gaps and remediation

| Gap | Status | Control now | Next step | Needed by |
| --- | --- | --- | --- | --- |
| Approver's name is typed, not tied to a login; no check that approver and preparer differ | Open | Named approver, blocked names, typed confirmation, logged | Tie approval to a login, or restrict who can run it | Production |
| Independent review is not enforced in code, and review.md is not in the audit log | Open | /apply-cash runs the reviewer before finalize | Make finalize require review.md with a verdict and log it | Pilot |
| Approval covers the whole batch | By design | Change any call, re-finalize, then approve | Decide whether partial approval is wanted | Pilot |
| Claude Code permissions are not file-system permissions | Open | Approval command and files denied in .claude/settings.json | Run approval from a separate account or protected folder | Production |
| ERP import is a file; nothing stops a second import | Open | Batch id CASHAPP-run id on every line | ERP rejects a batch id it has already imported | Pilot |
| Customer columns in applications.csv and match_results.csv show the engine's first-pass customer for two deposits | Sample finding | The workbook, journal and AR After show the right customer | Show the final customer in the CSV files too | Pilot |
| Held cash is not tracked from day to day | Open | Each hold gets an owner and a follow-up | Carry open holds into the next run's summary until cleared | Pilot |
| One entity, one currency, one value date per run | Open | Config names LuminaUS and USD | Add entities and currencies as needed | Production |
| No SECURITY.md, which the human-in-the-loop policy refers to | Open | Data note in HUMAN_IN_THE_LOOP.md | Add a data-handling note for real use | Pilot |
