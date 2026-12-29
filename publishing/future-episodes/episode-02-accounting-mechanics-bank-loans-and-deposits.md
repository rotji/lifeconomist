# Episode 02 — Accounting Mechanics: Bank Loans and Deposits

**Date:** 2026-12-29  
**Workstream:** B — Accounting mechanics  
**Status:** First-pass conceptual model, source-backed; transaction-specific accounting remains bank- and contract-dependent.

## 1. Purpose and central distinction

This note explains how an ordinary deposit-taking bank can recognise a loan asset and a matching customer deposit liability when it advances credit. It distinguishes that original loan recognition from (a) issuing or purchasing a separate negotiable promissory note, (b) payment settlement, (c) principal repayment, and (d) a later transfer or securitisation of the receivable.

**Central finding:** a bank can recognise a loan receivable because it becomes party to a contractual lending arrangement that gives it a right to receive cash. IFRS does not require that every loan receivable be evidenced by a separate negotiable promissory note. IAS 32 lists “loans receivable” and “notes receivable” as separate examples of financial assets. A note may exist in a particular transaction, but it is not a universal prerequisite for recognising a loan asset.

## 2. What is the bank's asset and what is its liability?

Under IAS 32:
- A financial asset includes a contractual right to receive cash or another financial asset.
- A financial liability includes a contractual obligation to deliver cash or another financial asset.
- IAS 32 application guidance gives loans receivable and notes receivable as separate examples of contractual financial assets, each matched by the other party's obligation.

For an ordinary loan:
- The bank's contractual right to receive principal and interest is its financial asset (loan receivable).
- The customer's deposit balance is the bank's financial liability because the bank owes the customer the balance and must honour valid payment/withdrawal instructions under the account terms.
- The borrower's loan obligation is the corresponding contractual obligation owed to the bank.

This is a financial-instrument relationship. It does not by itself establish that the borrower issued a negotiable instrument, that the bank purchased a note, or that the loan is a capital-market security.

Sources: IAS 32 overview https://www.ifrs.org/issued-standards/list-of-standards/ias-32-financial-instruments-presentation/ ; IAS 32 2021 issued text, Appendix AG3–AG4 https://www.ifrs.org/content/dam/ifrs/publications/pdf-standards/english/2021/issued/part-a/ias-32-financial-instruments-presentation.pdf ; IFRIC Update June 2019 summary of IAS 32 financial asset definition https://www.ifrs.org/news-and-events/updates/ifric/2019/ifric-update-june-2019/.

## 3. Simplified origination example — ₦1,000,000

Assume a licensed deposit-taking bank approves a ₦1,000,000 personal loan and credits the borrower's deposit account. Ignore fees, taxes, interest accrual, impairment and capital effects for this first illustration.

### Illustrative journal entry at drawdown

| Account | Debit | Credit |
|---|---:|---:|
| Loan receivable (asset) | ₦1,000,000 | — |
| Customer deposit (liability) | — | ₦1,000,000 |

The debit recognises the bank's contractual right to receive repayment. The credit recognises the deposit balance the bank now owes to the customer. The entry balances: the bank has a new asset and an equal new liability. No pre-existing customer's deposit had to be transferred to the borrower in this simplified case.

### Mechanism in plain language

The bank records that the borrower owes it ₦1,000,000, while also recording that it owes the borrower a spendable ₦1,000,000 deposit. The bank has created a deposit liability alongside the loan asset. This is why the transaction can increase commercial-bank deposit money without the bank first taking ₦1,000,000 from another depositor.

This is an illustrative balance-sheet explanation, not a claim that every bank's internal ledger uses these exact account labels or that every loan is paid into the borrower's own account. A lender may credit a seller, supplier or other payee directly; the relevant deposit may therefore arise in the recipient's account.

Source: Bank of England, “Money creation in the modern economy” (14 March 2014) https://www.bankofengland.co.uk/quarterly-bulletin/2014/q1/money-creation-in-the-modern-economy ; current explainer https://www.bankofengland.co.uk/explainers/how-is-money-created.

## 4. Why this does not prove a note purchase

The recognition event under IFRS 9 occurs when the entity becomes party to the contractual provisions of the financial instrument. The loan agreement and associated contractual terms can create the bank's right to receive cash. IAS 32's separate examples of loans receivable and notes receivable reinforce that a loan receivable is not synonymous with a negotiable note receivable.

A separate promissory note would be an additional legal/documentary question:
1. Is there a distinct instrument, separate from or incorporated into the facility agreement?
2. Does its wording satisfy the applicable Bills of Exchange Act test?
3. Is it signed by the maker?
4. Is the promise unconditional and for a sum certain?
5. Is payment on demand or at a fixed/determinable time?
6. Is it payable to a specified person, order or bearer?
7. Was it delivered/issued as required?
8. What transaction documents show whether the bank received it as security, collateral, an additional promise, or by way of purchase/discount?

The fact that the bank records a loan asset does not answer these questions. Neither does the fact that a borrower signed a repayment undertaking.

Source: IFRS 9 https://www.ifrs.org/issued-standards/list-of-standards/ifrs-9-financial-instruments/ ; IAS 32 AG3–AG4 (link above).

## 5. What happens when the borrower spends the deposit?

Suppose the borrower uses the ₦1,000,000 to pay a merchant.

- If the merchant banks at the same bank, the bank generally transfers the deposit liability from the borrower's account to the merchant's account. The bank's total deposit liabilities do not necessarily fall merely because the customer made an internal payment.
- If the merchant banks elsewhere, the originating bank must settle the interbank payment using central-bank money/reserves through the applicable payment system. The receiving bank credits the merchant's deposit account. The deposit has moved across banks; the originating bank must manage its reserve/liquidity position.

### Mechanism in plain language

The borrower can spend the deposit, but the bank cannot assume that the money will remain in the borrower's account. If payment goes to another bank, the originating bank must settle with that bank. This is why lending creates both a credit exposure and a liquidity/settlement obligation. It is not accurate to say the bank can create unlimited deposits without regard to funding, reserves, liquidity, capital, regulation, risk and profitability.

Source: Bank of England explainer https://www.bankofengland.co.uk/explainers/how-is-money-created ; Bank of England 2014 article linked above.

## 6. Principal repayment — simplified case

Assume the borrower repays ₦100,000 of principal from a deposit held at the same bank. Ignore interest.

### Illustrative journal entry

| Account | Debit | Credit |
|---|---:|---:|
| Customer deposit (liability) | ₦100,000 | — |
| Loan receivable (asset) | — | ₦100,000 |

The bank reduces the deposit liability it owes to the customer and reduces the loan asset the borrower owes to the bank. In this simplified same-bank example, the principal repayment reduces both the bank's deposit liabilities and its loan assets by ₦100,000.

### Mechanism in plain language

The borrower no longer has that ₦100,000 deposit balance, and the bank is no longer owed that ₦100,000 of loan principal. The deposit money used to repay principal is extinguished in this simplified example. If the payment comes from a deposit at another bank, settlement involves interbank reserves; the payer bank's deposit liability is reduced and the lending bank's loan asset is reduced when repayment is received/applied. The exact entries depend on the payment route and settlement timing.

Do not conflate principal repayment with interest. Interest is income to the bank and has different accounting entries. When the bank later spends wages, supplier payments or dividends, it can create or transfer deposits again. A full system-wide money-supply explanation must account for those flows.

Source: Bank of England explainer https://www.bankofengland.co.uk/explainers/how-is-money-created.

## 7. Interest, impairment and measurement — what the first model leaves out

The simplified journal entries deliberately omit important accounting:
- Interest income is generally recognised over time using the effective interest method for assets measured at amortised cost or FVOCI, subject to IFRS 9 rules and impairment status.
- IFRS 9 classification depends on the bank's business model for managing the financial asset and the contractual cash-flow characteristics. A loan held to collect contractual cash flows and meeting the solely-payments-of-principal-and-interest condition may be measured at amortised cost; other outcomes include FVOCI or FVTPL.
- IFRS 9 also requires expected-credit-loss impairment accounting. The bank's loan asset is not the same as cash already received; the bank must account for expected non-payment risk.
- Initial measurement is generally fair value, adjusted for directly attributable transaction costs where the asset is not at FVTPL.

These accounting rules explain how the bank measures and manages the loan asset. They do not establish that the borrower executed a negotiable note or that the bank purchased such a note.

Sources: IFRS 9 overview https://www.ifrs.org/issued-standards/list-of-standards/ifrs-9-financial-instruments/ ; IFRS 9 project summary https://www.ifrs.org/content/dam/ifrs/project/fi-impairment/ifrs-standard/published-documents/project-summary-july-2014.pdf.

## 8. Later assignment, sale or securitisation is a separate event

A bank may later transfer contractual rights to receive cash flows, sell a portfolio of receivables, securitise loans, or arrange for another party to collect payments. These events occur after origination and must be analysed separately.

IFRS 9 derecognition is not triggered merely because a contract contains a clause permitting assignment or because a collection agent is appointed. The accounting analysis asks whether contractual cash-flow rights expired or were transferred, and then evaluates the applicable risks-and-rewards and control tests. Depending on those tests, the transferor may derecognise the asset, continue recognising it, or recognise continuing involvement and related liabilities.

Legal assignment and accounting derecognition are related but not identical questions. A legal opinion on transfer of rights depends on governing law and documents; IFRS derecognition is an accounting conclusion. Neither should be inferred solely from a bank's balance-sheet label.

Sources: IFRS 9 official overview https://www.ifrs.org/issued-standards/list-of-standards/ifrs-9-financial-instruments/ ; IFRS Interpretations Committee material on derecognition and transfer https://www.ifrs.org/content/dam/ifrs/meetings/2015/november/ifrs-ic/ifrs-9-ias-39-financial-instruments/ap4-derecognition.pdf ; IFRIC Update September 2021 https://www.ifrs.org/news-and-events/updates/ifric/2021/ifric-update-september-2021/.

## 9. Bank loan versus non-bank loan

The distinction matters because only deposit-taking banks create new bank deposits through the loan origination mechanism described above.

If a non-bank lender makes a ₦1,000,000 loan by transferring ₦1,000,000 from its existing bank deposit to the borrower's bank deposit, the borrower receives a deposit but the non-bank lender's deposit is reduced by the same amount. In that simplified case, the loan itself does not create an additional deposit in the banking system. The non-bank has transferred existing bank money.

A bank loan is different because the bank records a new loan asset and credits a deposit liability. The Bank of England describes this distinction explicitly in its 2021 paper on new forms of digital money. Source: https://www.bankofengland.co.uk/paper/2021/new-forms-of-digital-money.

## 10. What this establishes — and what it does not

### Established at the conceptual/accounting level
1. A bank loan can be recognised as a contractual financial asset without a separate negotiable promissory note being a universal prerequisite.
2. A deposit is a liability of the deposit-taking bank and an asset of the depositor.
3. A bank's loan origination can create a matching deposit when it credits an account.
4. Spending the deposit creates payment and settlement flows; it does not mean the bank can ignore liquidity or reserves.
5. Principal repayment can reduce the loan asset and deposit liabilities in the simplified case.
6. IFRS 9 classification, impairment and derecognition rules govern accounting for the loan asset.
7. Later assignment/securitisation is distinct from initial loan origination.

### Not established by this accounting model
1. The exact legal document a particular Nigerian borrower signs.
2. Whether a specific bank uses a separate promissory note for a specific product/customer.
3. Whether a particular note is negotiable under Nigerian law.
4. Whether a specific loan receivable was assigned, sold, pledged or securitised.
5. Whether a particular bank complied with all disclosure, prudential or accounting obligations in an individual transaction.
6. The precise internal journal accounts used by a named Nigerian bank.

## 11. Research implications and next actions

1. Use this accounting model to test the episode's central proposition: a bank's loan asset and deposit liability can arise from the contractual lending relationship itself; a separate negotiable note is a distinct legal question.
2. Compare the model with the exact wording of CBN's 2019 BA/CP framework: CP has an issuer, note documentation, investor purchase and maturity/repayment mechanics. It is a separate product structure.
3. When Access Bank Partnerships or UBA replies, map their supplied documents to the accounting/legal categories without assuming a note exists or does not exist.
4. Next, build a four-transaction explanatory matrix: ordinary personal loan; loan secured by collateral; purchase/investment in commercial paper or a promissory note; later assignment/securitisation of a receivable.
5. Then conduct the research-readiness gate before any script is drafted.

**No interviews, script, storyboard or production are authorised at this stage.**
