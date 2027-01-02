# Remboursements — return money to a guest without touching the sale

| Field | Value |
|---|---|
| **Status** | Implemented |
| **Split with** | `guestFlow`: rules 1-20, 27-46, 48-57 |
| **Branch** | `feature/reservation-refunds` |
| **Created** | 2026-08-10 |
| **Author** | Adrien |
| **Related PR** | (link once opened) |

> **Reviewed 2026-11-26 (rule-by-rule money audit).** Rules 1, 4, 6, 7, 10, 11, 14, 19, 20, 22, 34, 35, 37, 38, 48 amended to the current code (card means, caps on cancelled stays, overpayment formula, VAT period rate, save disabled on book means). Divergence reported on rules 30-31 (not edited).

---

## 1. Context

A guest left the gîte before the end of the stay. The unstayed **night is still billed** (no-show /
early-departure policy), but the **breakfasts that were never served must be given back**. The money
flow is: the guest pays the **full** stay (acompte + solde already collected), then the owner sends a
**bank transfer** back for the breakfasts.

GuestFlow has no way to represent that today. Every euro that exists on a reservation is an
**encaissement** — one of five buckets, all of them *incoming*:

| Bucket | Column(s) | Journal entry kind |
|---|---|---|
| Acompte | `depositAmount` / `depositPaid` / `depositPaidDate` | `deposit` |
| Solde | `balanceAmount` / `balancePaid` / `balancePaidDate` | `balance` |
| Complément d'arrivée | `complementAmount` / … | `complement` |
| Complément de fin de séjour | `endOfStayComplementAmount` / … | `endOfStayComplement` |
| Notes en séjour | `midStaySettledNotes` (register) | `midStayComplement` |

`accountingModel.encaissementsByMonth()` walks exactly those buckets and
`utils/accountingExport.js` turns each into one debit on the client auxiliary account + N credits
(70xxx revenue, 44571xx VAT, 46710000 tourist-tax pass-through). There is **no negative movement
anywhere in the chain**, and no `refund` concept in the DB.

The two workarounds available today are both wrong:

- **Shrink the billed line** (6 breakfasts → 4): `finalPrice` drops below what was already collected,
  so the reservation reads « trop-perçu » everywhere (`remainingToPay` goes negative, the collection
  alert and the operational payments table lie), it fights
  [reservation-option-immutability.md](https://github.com/adn-dev-adrien/guestFlow/blob/master/specs/reservations/reservation-option-immutability.md), and the accounting keeps
  the original full-price entries — the CA is never actually corrected.
- **A negative custom option**: same `finalPrice` corruption, plus it silently rewrites a sale that
  was genuinely made at that price on that date.

What is missing is the accountant's own primitive: an **avoir** — a separate, dated event that
reverses part of a sale without rewriting it.

## 2. Goal

From the reservation fiche, the operator records a **remboursement**: which prestations are being
given back, for how much, on which date, by which means. The sale and every collected échéance stay
exactly as they were; the refunded amount is deducted from the « total de séjour » and from the CA,
and the monthly accounting export carries a **reversed journal entry (avoir)** dated at the refund.

## 3. Functional rules

### 3.4 Accounting — the avoir

21. Every **non-`internal`** refund emits **one journal entry** of kind **`refund`** in the month of
    its `refundDate`, sourced by a dedicated `refundsByMonth()` query (a real table, so the month
    filter is a plain range predicate — no `LIKE` scan like the notes register needs).
22. The entry is the **exact mirror** of an encaissement:

    | Side | Account | Amount |
    |---|---|---|
    | **Crédit** | `C<NOM>` (client auxiliary) | refund total TTC |
    | **Débit** | `70600000` / `70600010` / `70601000` per bucket | HT of that bucket's lines |
    | **Débit** | `44571100` / `44571200` per rate | VAT of those lines |
    | **Débit** | `46710000` | tourist-tax lines, in full (no VAT) |

    Σ débits = Σ crédits = refund TTC, the rounding residue absorbed on the **last debit** line (the
    encaissement path absorbs it on the last credit).
    _(Reviewed 2026-11-26: three later rules depart from the line-by-line mirror. (1) A refund that gives back the
    last of a stay's book money debits what is left on each sale account instead of its own lines
    (`closeStayBooks`, [mixed-method-payments.md](https://github.com/adn-dev-adrien/guestFlow/blob/master/specs/payments/mixed-method-payments.md) rules 56 and 58). (2) Lines taken from a
    cancellation indemnity debit the indemnity account (rule 48). (3) On a stay whose sale lines are read, the avoir
    is cut by `vatOf` ([pricing-components.md](https://github.com/adn-dev-adrien/guestFlow/blob/master/specs/pricing/pricing-components.md) rule 61). The account numbers and
    the `VT` journal of rules 22 and 24 are the account plan's defaults, which the operator can rename.)_
23. **No commission line, ever** — the owner refunds the guest directly, out of their own bank
    account, whatever the platform of the original sale.
24. Journal `VT`, `Pièce` empty, libellé = the same uppercased « PRÉNOM NOM » as the sale's entries
    — so the accountant reads the avoir next to the invoice it corrects.
25. The visual journal preview on `/comptabilite` shows the refund as its own card, flagged
    « Remboursement », built from the very same row walk as the CSV (the existing
    `entryToStructured` guarantee that preview == export must keep holding).
26. **`internal` refunds never reach the export nor the preview**, exactly like a cash complement or
    a caisse-interne note.

**Edge cases:**

- **The trigger case** — early departure, night billed, 2 breakfasts (2 × 12 €) refunded by transfer:
  the sale stays at its full price, the solde stays « payé » at its full amount, one refund of 24 €
  is recorded → the fiche shows « Remboursements −24,00 € », the CA of the transfer's month drops by
  21,82 € HT + 2,18 € de TVA, and the accountant gets a balanced avoir.
- **Refund recorded before the money is fully collected**: refused above what was collected
  (rule 50, D10 of 2026-11-05, reversing the earlier « allowed, warning only »); within it, the fiche's
  « reste à payer » is unaffected.
- **A refunded line is later shrunk or removed on the fiche**: existing refunds keep their money (it
  physically left the bank). `refundableTtc` clamps to 0, so no *further* refund is possible on that
  key.
- **Tourist-tax refund**: single debit on `46710000`, no VAT, no revenue account touched.
- **Reservation deleted**: refunds cascade away (`ON DELETE CASCADE`).
- **Devis (`kind='devis'`)**: no refunds. The endpoints answer 404 « Réservation non trouvée », because
  `getByIdWithDetails` reads no devis, as every stay write does for a devis id
  ([reservations-backend-mvc.md](https://github.com/adn-dev-adrien/guestFlow/blob/master/specs/tech/reservations-backend-mvc.md) rule 25; reviewed 2026-11-26, it used to say 400).

### 3.6 Trop-perçu (2026-10-18)
47. **A `retained` avoir is split HT / VAT line by line in the export (review of PR #921, 2026-11-01).**
    `accountingModel.buildRefundEntry` splits each line of a `retained` refund on its own and sums the HT
    and the VAT per bucket; a real refund keeps one split per bucket and rate. A cancellation's avoir
    reverses encaissements line for line (`specs/payments/direct-installments.md` rule 46, reading of 2026-11-01),
    so this is the split each encaissement was booked with, and the accounts net to the cent. Every
    `retained` avoir booked before carries at most one line per bucket and rate, where both splits are the
    same numbers: no exported month moves. *Why:* 2 × 351,38 € of options split into 2 × 319,44 € HT on
    the installments, but 702,76 € split at once gave 638,87 € HT: 70600010 kept 0,01 €.
## 4. Architecture

### 4.1 Server side (`server/src/`)

| Layer | File | T/C | Responsibility in this change |
|---|---|---|---|
| `server/src/domains/finance/models/` | `server/src/plugins/accounting-export/accountingModel.js` | T | New `refundsByMonth({month, year})` → `refund` entries (bucket HT/VAT already split, `direction: 'refund'`); `encaissementsByMonth` untouched |
| `server/src/plugins/accounting-export/` | `server/src/plugins/accounting-export/controller.js` | T | Merges encaissement + refund entries, sorted by date, for both `sales.csv` and `sales` |
| `server/src/plugins/accounting-export/` | `server/src/plugins/accounting-export/accountingModel.js`, `server/src/plugins/accounting-export/accountingExport.js` | T | Rule 48 — `buildRefundEntry` carries `indemnity` (account + rate of the compensation settings); `refundEntryToRows` debits it |
| `server/src/domains/finance/utils/` | `server/src/plugins/accounting-export/accountingExport.js` | T | `refundEntryToRows()` (credit client / debit revenue+VAT+pass-through, residue on the last debit) routed from `entryToRows` on `entry.direction === 'refund'`; `entryToStructured` inherits it for free |

### 4.2 Client side (`client/src/`)

| Layer | File | T/C | Responsibility in this change |
|---|---|---|---|
| `client/src/pages/` | `client/src/plugins/accounting-export/AccountingPage.jsx` | T | Renders `refund` entries as avoir cards (chip « Remboursement », inverted debit/credit reading) |

## 5. Data model

See the other half.

## 6. UI / UX

See the other half.

## 7. Test plan

### Server unit tests (38 new — full suite 2421 ✅)
- [x] `tests/live-refund-per-line.unit.test.js` (18) — rule 51 (D15). `tests/untick-with-open-refund.unit.test.js` (24),
      `plugins/online-payment/tests/reconciliation-undo-open-refund.unit.test.js` (4) — rule 52.
      `plugins/accounting-export/tests/cancelled-register-plan-and-eos-lines.unit.test.js` (11) — rule 49 readings N5, N6 and D15's
      give-back. Client: `RefundDialog.line-collected.test.jsx` (6). The auditor's unheld lines (R23-S3):
      `complement-split-stamped-on-every-flip` (+5), `cancelled-register-complement-no-split` (+2), `removed-line-contribs` (+4),
      `platform-added-guests-tourist-tax-books` (+1).

Round 22 (2026-11-05): `live-refund-above-collected` (6, rule 50), `plugins/accounting-export/tests/cancelled-register-complement-before-solde` (10, rule 49 reading), `cancelled-register-lowered-line` (5, rule 49 reading), `cancelled-register-complement-no-split` (10, the same readings on a complement with no split, as every production complement has today); `refunds-model` and `refund-exceeds-overpayment` reviewed: their stubs now hold a paid solde, the assertions unchanged.

## 8. Out of scope

See the other half.

## 9. Open questions

See the other half.
