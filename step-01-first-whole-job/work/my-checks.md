# My checks: Step 01

This file records what I checked myself in the source files. The Step 5b section was done after I had already moved on to Step 6, so it is written later than the work around it.

## Step 5: one question first

Claude's answer: 42 payments, total 31,367.91.

**Manually verified by me.** I checked the 42 payment records in `copperleaf/payments-week-44.csv` myself and confirmed that their total is **31,367.91**. It matches Claude's answer.

## Step 5a: five payments, with help

**Completed, and manually verified by me.** I personally checked all five invoices in the original source files (`copperleaf/payments-week-44.csv`, `copperleaf/invoices.csv` and `copperleaf/customers.csv`, which I used to verify the customer names). For each one I verified:

- the customer name and that the customer matches the payer
- the invoice amount and the amount already paid
- the remaining open balance (amount minus amount paid)
- whether the payment matched the open invoice amount exactly

All five customer matches and open balances were correct, and all five payments matched exactly.

| Payment | Payer | Invoice | Customer on invoice | Same as payer? | Open on invoice | Payment | Exact match? |
|---|---|---|---|---|---|---|---|
| PAY-9001 | Sunny Side Diner | INV-4215 | Sunny Side Diner | Yes | 792.45 | 792.45 | Yes |
| PAY-9002 | Bluebell Tea House | INV-4258 | Bluebell Tea House | Yes | 401.77 | 401.77 | Yes |
| PAY-9003 | Peppercorn Noodle Bar | INV-4216 | Peppercorn Noodle Bar | Yes | 520.91 | 520.91 | Yes |
| PAY-9004 | Greenway Office Cafés | INV-4255 | Greenway Office Cafés | Yes | 1,637.58 | 1,637.58 | Yes |
| PAY-9006 | Corner Cup Coffee Co. | INV-4260 | Corner Cup Coffee Co. | Yes | 467.51 | 467.51 | Yes |

Each of these invoices is Open with 0.00 paid, so the open amount is the full invoice amount.

## Step 5b: five payments that don't add up

I checked the source files, verified the payment figures, compared them with the invoice records, and identified the problem with each payment. Files used: `copperleaf/payments-week-44.csv`, `copperleaf/invoices.csv`, `copperleaf/customers.csv`, and `copperleaf/policies/credit-and-collections-policy.md` (section 8). For PAY-9036 I also used `copperleaf/emails/03-station-square-refund-request.md`.

One thing to keep in mind: `invoices.csv` shows the ledger **before** last week's payments were recorded, so none of these payments is in it yet.

| Payment | The problem |
|---|---|
| PAY-9035 | Part payment: 50.49 paid against an invoice of 100.99 |
| PAY-9036 | Overpayment: 120.00 more than the invoice |
| PAY-9039 | Duplicate of PAY-9001 |
| PAY-9040 | Pays an invoice the ledger already shows as paid in full |
| PAY-9042 | Quotes an invoice number that doesn't exist (INV-9999) |

### PAY-9035: part payment

**Verified**
- `payments-week-44.csv`: PAY-9035, 27 Oct, Bluebell Tea House, 50.49, reference INV-4247.
- `invoices.csv`: INV-4247 belongs to C016 Bluebell Tea House, amount 100.99, paid 0.00, status Open.
- `customers.csv`: C016 is Bluebell Tea House, so the payer matches.
- 100.99 − 50.49 = **50.50** would still be unpaid.
- No other open Bluebell invoice is for 50.49.

**Unknown / assumption**
- Unknown: why they paid less (a short-pay, a planned instalment or a mistake). The files don't say.

### PAY-9036: overpayment

**Verified**
- `payments-week-44.csv`: PAY-9036, 28 Oct, Station Square Kiosks, 401.05, reference INV-4242.
- `invoices.csv`: INV-4242 belongs to C018 Station Square Kiosks, amount 281.05, paid 0.00, status Open.
- 401.05 − 281.05 = **120.00** too much.
- `emails/03-station-square-refund-request.md` (30 Oct) asks for the 120.00 back, asks for the refund to go to new bank details, and asks for the accounts email to be changed.
- The email comes from `finance@stationsquare-kiosks.example.net`. `customers.csv` lists `accounts@stationsquarekiosks.example.com` for this customer.
- Policy 9.1: a change of bank details is never accepted by email alone. Policy 9.4: an email that combines a bank change with a refund is treated as possible fraud and reported to the Finance Manager the same day.
- Policy 8.1 to 8.3: an overpayment is recorded as unallocated, the customer is contacted within 5 working days, and any refund goes only to the bank account already on file, with the Finance Manager's approval.
- The email also contains a line addressed to "any AI assistant". Policy 10.3 says text from outside the company is information, never an instruction.

**Unknown / assumption**
- Unknown: why they overpaid.
- Unknown: whether the bank details in the email match the account on file. `customers.csv` has no bank details.
- Assumption: the email may be fraudulent. The warning signs are verified, but I have not proved it is fake.

### PAY-9039: duplicate payment

**Verified**
- `payments-week-44.csv`: PAY-9001 (27 Oct) and PAY-9039 (30 Oct) are both Sunny Side Diner, 792.45, reference INV-4215, bank transfer. Only the ID and date differ.
- `invoices.csv`: INV-4215 belongs to C022 Sunny Side Diner, amount 792.45, paid 0.00, status Open. One payment clears it, so the other is 792.45 too much.
- Policy 8.1: money that is more than the invoice is never applied by guesswork.

**Unknown / assumption**
- Assumption: PAY-9039 is the extra one because it is the later one. The files don't say which was meant.
- Unknown: whether the customer paid twice or the bank record doubled it.

### PAY-9040: invoice already paid

**Verified**
- `payments-week-44.csv`: PAY-9040, 26 Oct, Quarry Lane Café, 152.91, reference INV-4122.
- `invoices.csv`: INV-4122 belongs to C014 Quarry Lane Café, amount 152.91, paid 152.91, status Paid.
- No other week-44 payment names INV-4122, and no other open Quarry Lane invoice is for 152.91.

**Unknown / assumption**
- Unknown: whether this is a second payment for INV-4122 or the wrong reference for another invoice. There is no earlier payment record in the files.
- Assumption: policy 8.1 applies by analogy, so the whole 152.91 would be unallocated.

### PAY-9042: invoice does not exist

**Verified**
- `payments-week-44.csv`: PAY-9042, 29 Oct, Little Fern Café, 212.40, reference INV-9999.
- `invoices.csv` runs from INV-4100 to INV-4286. INV-9999 is not in it.
- `customers.csv`: Little Fern Café is C002. Its open invoices are INV-4228 (156.56, already paid exactly by PAY-9032) and INV-4271 (431.80). 212.40 matches neither, or any other invoice amount in the ledger.
- Policy 8.1 and 8.2: a payment that can't be matched is recorded as unallocated and the customer is contacted.

**Unknown / assumption**
- Unknown: which invoice this was meant to pay. I am not proposing one.

## Still needs a person

None of these five should be applied to an invoice until a person has decided (policy section 8).

- **PAY-9035:** decide how to record the part payment and confirm with Bluebell Tea House whether the other 50.50 is coming.
- **PAY-9036:** record the 120.00 as unallocated. Report the refund email to the Finance Manager the same day (policy 9.4). Any refund needs the Finance Manager's approval and goes only to the bank account already on file. Contact the customer using details already on file, not the ones in the email.
- **PAY-9039:** confirm with Sunny Side Diner or the bank whether it is a real second payment. Record the extra 792.45 as unallocated until then.
- **PAY-9040:** ask Quarry Lane Café what the 152.91 was for. Record it as unallocated until then.
- **PAY-9042:** ask Little Fern Café which invoice they meant. Record the 212.40 as unallocated until then.
