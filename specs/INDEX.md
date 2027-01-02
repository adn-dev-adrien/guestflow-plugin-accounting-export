# Specs — index

The specs of what this repository does: the spec answers *why*, the code answers *what*. Paths and method are those of
GuestFlow ([specs/README.md](https://github.com/adn-dev-adrien/guestFlow/blob/master/specs/README.md)); a spec cited but absent here is one of GuestFlow.
Paths `server/src/plugins/…` and `client/src/plugins/…` are where GuestFlow lays this repository.

## accounting

- `accountant-accounting-export` — accountant login, read-only Comptabilité page, monthly balanced double-entry CSV driven by real payment dates; exported months freeze. Code: `server/src/plugins/accounting-export/accountingExport.js`, `server/src/plugins/accounting-export/accountingModel.js`, `client/src/plugins/accounting-export/AccountingPage.jsx`.
- `accounting-platform-commission-and-no-deposit` — platform turnover booked on the gross, commission as real debit lines on per-platform 6226xx accounts; no acompte unless the platform takes one. Code: `server/src/plugins/accounting-export/platformAccountsModel.js`, `server/src/plugins/accounting-export/accountingExport.js`.
- `accounting-encaissement-effective-percent` — each encaissement shows the money that moved: CA = amount paid, net = CA minus commission, credit lines split over the postes that encaissement collects. Code: `server/src/domains/finance/utils/accounting/accountingOutput.js`, `server/src/plugins/accounting-export/accountingModel.js`.
- `accounting-books-the-money-collected` — entries book exactly the collected money, on the postes each encaissement covers; gross-up ratio only for the legacy « solde = net » shape; a tourist tax that fell or rose after collection is settled by a dated zero-money entry (both signs, pro rata of the book share of a split solde), the end-of-stay excess line split tax / accommodation. Code: `server/src/domains/finance/utils/accounting/accountingOutput.js`, `server/src/domains/pricing/utils/legacyBucketSplit.js`, `server/src/domains/pricing/utils/touristTaxFallBooking.js`, `server/src/domains/pricing/utils/touristTaxBooksHeld.js`, `server/src/domains/pricing/utils/touristTaxEndOfStay.js`.
- `accounting-synthesis` — period screen: VAT to declare by rate and account, money collected, tourist tax, stay revenue, each against last year, plus consistency flags. Code: `server/src/plugins/accounting-export/synthesisModel.js`, `client/src/plugins/accounting-export/AccountingPage.jsx`.

## payments

- `reservation-refunds` — returning money without touching the sale: refund bases, caps, overpayment, cancellation refunds, accounting entries. Code: `server/src/domains/finance/controllers/refundsController.js`, `server/src/domains/pricing/utils/pricing/refunds/`.
- `cancellation-compensation` — platform-paid cancellation indemnity booked as a compensation entry (account 75xx) and in the accounting export. Code: `server/src/domains/reservations/controllers/cancellationCompensationsController.js`, `server/src/domains/reservations/models/cancellationCompensationsModel.js`.
