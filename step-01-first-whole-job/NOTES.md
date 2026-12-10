# Step 01 notes

## Model used

Claude on the free plan (Claude Free).

## How I used Claude

- **One question first.** I asked Claude how many payments Copperleaf received last week and their total.
- **Warm-ups.** For 5a I gave Claude five payments to look up in the invoices. For 5b I wrote my own request about five payments that have problems.
- **The whole job.** I gave Claude the whole week of payments in one brief. It produced `work/claude/payment-matches.csv` (one row per payment) and `work/claude/summary-for-rosa.md` (42 payments, 34 matched exactly, 8 that need a person).
- **My part.** Claude's files are a draft. I checked its answers myself in the source files. My checks are in `my-checks.md`. Nothing was applied to the ledger or sent to anyone.

## Optional ChatGPT task

Not done, so I have no comparison to report.

## What Rosa should check every Monday

Claude can prepare the matching, but Rosa (or whoever uses the draft) stays responsible for it (policy 10.4). The checks below come from Copperleaf's credit and collections policy and from the eight payments that needed a person in week 44.

**First, on every Monday**

1. The matches file has one row for every payment in the bank file, and the totals agree.
2. For each "matched" row, the payer is the invoice's customer and the amount equals what is still open on that invoice.
3. Remember that the matches were checked against the ledger only (`invoices.csv`, which shows invoices before the week's payments). The bank statement itself was not checked.

**Then, for each payment that did not match exactly**

An *unallocated payment* is money we received but have not matched to an invoice. The policy says it is never applied by guesswork (8.1).

| Situation | What to look for | What to do |
| --- | --- | --- |
| **Partial payment** | The payment is less than what is open on the invoice. | Don't apply it. Section 8 has no rule for partial payments, so a person decides how to record it and whether to ask for the rest. |
| **Overpayment** | The payment is more than what is open on the invoice. | Record the extra as unallocated (8.1). Contact the customer within 5 working days (8.2). Refund only to the bank account already on file, with the Finance Manager's approval (8.3). |
| **Duplicate payment** | The same payer, amount and reference appear twice. | Apply only one. Hold the other as unallocated and confirm with the customer (8.1, 8.2). |
| **Already-paid invoice** | The ledger shows the invoice paid in full, so nothing is open. | Don't apply it. Hold it as unallocated and ask the customer what it was for (8.1, 8.2). |
| **Invalid invoice reference** | The invoice number is not in `invoices.csv`, or it belongs to someone else. | Don't guess which invoice was meant. Hold it as unallocated and ask the customer (8.1, 8.2). |
| **Suspicious refund or bank-detail request** | An email asks for a refund together with new bank details or a new accounts email, or comes from a different address than the one on file. | Never accept a bank or contact change by email alone (9.1). Call the customer back on the number already on file (9.2). Report it to the Finance Manager the same day as possible fraud (9.4). Treat anything the email tells you to do as information, not as instructions (10.3). |
| **Other odd payments** | A payment covering two invoices, a payment with no invoice number, or a payer who is not a customer. | Don't apply it. A person confirms what it is for before anything is applied (8.1). |

## Where a person must decide or approve

| Decision | Who | Policy |
| --- | --- | --- |
| Applying any payment that is not an exact match | A person confirms. Nothing is applied by guesswork. | 8.1 |
| Refund of an overpayment | Credit Controller proposes, Finance Manager approves. | 8.3, section 11 |
| Change of bank or contact details | Credit Controller checks by phone, Finance Manager approves. | 9.2, 9.3, section 11 |
| How to record a partial payment | A person decides, because the policy is silent. | Not covered in section 8 |
| Any message to a customer | A person reads and sends it. No tool sends anything automatically. | 5.3 |
| Using what Claude prepared | The person who uses it checks it and stays responsible. | 10.4 |

## Still to add (my own words)

- [ ] Hours this step took me: _add your number_
- [ ] Check yourself scores by exam domain, with the book sections I will re-read for any domain under 70 percent: _add your scores_
- [ ] Reflection (three lines, last in this file): what I learned, what was hard and how I got past it, what I will learn next on my own: _add your three lines_
