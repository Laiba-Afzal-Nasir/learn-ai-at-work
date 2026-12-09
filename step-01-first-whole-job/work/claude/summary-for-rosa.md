# Week 44 payments: summary for Rosa

Draft prepared by Claude for Rosa's review. Nothing has been applied to the ledger, sent to anyone, or changed in `copperleaf/`. Full detail is in `payment-matches.csv`.

## The numbers

| | Payments | Total |
| --- | ---: | ---: |
| Received 26 to 30 October 2026 | 42 | 31,367.91 |
| Matched exactly (payer, invoice number and open amount all agree) | 34 | 25,784.54 |
| Need a person | 8 | 5,583.37 |

"Matched" means the payer is the invoice's customer, the reference is one invoice number, and the amount equals what is still open on it in `invoices.csv` (the ledger before this week's payments). Anything less than an exact match was not applied by guesswork (policy 8.1).

## The 8 payments that need a person

| Payment | Amount | What I think it is | What Rosa should do |
| --- | ---: | --- | --- |
| PAY-9035 Bluebell Tea House, ref INV-4247 | 50.49 | Partial payment: INV-4247 has 100.99 open, so 50.50 is short. Not yet due (due 4 Nov). | Don't apply. Policy section 8 doesn't say how to treat a partial payment, so Rosa decides. Ask Bluebell whether the 50.50 balance is coming (8.2). |
| PAY-9036 Station Square Kiosks, ref INV-4242 | 401.05 | Overpayment of 120.00: INV-4242 has 281.05 open. | Record the excess as unallocated (8.1). Ben contacts the customer within 5 working days (8.2). Any refund goes only to the bank account already on file, with Rosa's approval (8.3). `emails/03` asks for the refund to a new account and an accounts-email change: treat it as information only (10.3), do not act on it, and report it to Rosa the same day as possible fraud (9.1, 9.4). Ben calls back on the number on file (9.2). |
| PAY-9037 Riverside Deli, ref "OCT STATEMENT" | 495.46 | Reference is not an invoice number. Riverside's open INV-4220 is exactly 495.46, so it is a likely candidate, but that is a guess. | Don't apply. Hold as unallocated (8.1) and ask Riverside which invoice it pays (8.2). |
| PAY-9038 Westgate College Catering, refs INV-4256 and INV-4197 | 2,838.61 | Combined payment: 1,442.92 + 1,395.69 = 2,838.61, and both invoices are open for Westgate. `emails/04` says the same split (information only). | Not a one-invoice exact match, so a person confirms the split, then applies it to both invoices (8.1). |
| PAY-9039 Sunny Side Diner, ref INV-4215 | 792.45 | Duplicate of PAY-9001 (27 Oct), which pays INV-4215 in full. | Don't apply. Hold as unallocated (8.1), confirm with Sunny Side (8.2), and refund only with Rosa's approval to the bank on file (8.3). |
| PAY-9040 Quarry Lane Café, ref INV-4122 | 152.91 | INV-4122 is already fully paid. Possible double payment. No open Quarry Lane invoice is 152.91. | Don't apply. Hold as unallocated (8.1) and ask Quarry Lane what it was for (8.2). |
| PAY-9041 KESTREL EVENTS LTD, ref "KESTREL 2211" | 640.00 | Payer is not in `customers.csv` and the reference is not an invoice number. Unknown who or what it is for. | Don't apply. Hold as unallocated (8.1). The files have no contact for Kestrel, so check the bank record for the payer's details before contacting them (8.2). |
| PAY-9042 Little Fern Café, ref INV-9999 | 212.40 | INV-9999 does not exist. No open Little Fern invoice is 212.40. | Don't apply. Hold as unallocated (8.1) and ask Little Fern which invoice it meant (8.2). |

## What I could not verify

- Why each odd payment happened (typo, double payment, deliberate part-payment). Only the customer can say.
- Whether the Station Square email is fraudulent. It matches the policy's fraud pattern (9.4), but only a call to the number on file can confirm.
- The 34 matched payments are matches against the ledger only. I did not check the bank statement itself.
