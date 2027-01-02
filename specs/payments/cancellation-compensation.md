# Indemnité d'annulation versée par la plateforme

| Field | Value |
|---|---|
| **Status** | Implemented |
| **Split with** | `guestFlow`: rules 1-13, 20-32 |
| **Branch** | `feature/cancellation-compensation` |
| **Created** | 2026-08-19 |
| **Author** | Adrien |
| **Related PR** | (link once opened) |

> **Reviewed 2026-11-26 (rule-by-rule money audit).** Rules 1, 2 and 10 annotated: a stay carrying money is kept as cancelled, not deleted (payment-schedule-and-cancellation rule 52); `origin` field (rule 33).

---

## 1. Context

Un client a annulé son séjour hors délai de gratuité (cas réel du 2026-08-19, alerte encore en
attente sur le dashboard de prod). La plateforme conserve une partie du montant et **nous reversera
une indemnité**, avec un décalage pouvant aller jusqu'à une semaine entre l'annulation et le
virement effectif. Aujourd'hui l'application n'a nulle part où poser cet argent :

- **Côté annulation.** La détection iCal fonctionne :
  [`propertyIcalModel.syncSource`](https://github.com/adn-dev-adrien/guestFlow/blob/master/server/src/domains/calendar/models/propertyIcalModel.js) repère l'UID disparu du
  flux, [`icalCancellationModel.recordPending`](https://github.com/adn-dev-adrien/guestFlow/blob/master/server/src/domains/calendar/models/icalCancellationModel.js) crée une
  alerte, et le dashboard l'affiche via
  [`IcalCancellationAlert.jsx`](https://github.com/adn-dev-adrien/guestFlow/blob/master/client/src/components/IcalCancellationAlert.jsx)
  (spec [ical-cancellation-approval.md](https://github.com/adn-dev-adrien/guestFlow/blob/master/specs/platforms/ical-cancellation-approval.md)). Mais
  `icalCancellationModel.approve()` **supprime la réservation** (`DELETE FROM reservations`) après
  avoir écrit une entrée d'historique. Une fois l'annulation validée, il ne reste donc **aucune
  ligne** à laquelle rattacher un futur versement : ni client, ni logement, ni plateforme, ni dates.
- **Côté comptabilité.** [`accountingModel`](https://github.com/adn-dev-adrien/guestflow-plugin-accounting-export/blob/main/server/accountingModel.js) ne sait produire
  que deux natures d'écriture : les encaissements **rattachés à une réservation** (acompte, solde,
  complément, complément de fin de séjour) et les **avoirs** de
  [`refundsModel`](https://github.com/adn-dev-adrien/guestFlow/blob/master/server/src/domains/finance/models/refundsModel.js) (`direction: 'refund'`). Les deux passent par le
  même moteur pur [`accountingExport.js`](https://github.com/adn-dev-adrien/guestflow-plugin-accounting-export/blob/main/server/accountingExport.js), qui accepte déjà des
  entrées de nature différente — le pipeline est donc extensible sans le réécrire.
- **Rien n'existe** sur le sujet : `grep -i "indemn|compensation|no-show|dédit"` ne remonte aucune
  logique métier dans `server/` ni `client/`.

Le besoin n'est pas un remboursement (`reservation_refunds` = argent qui **sort** vers le client),
c'est un **produit qui entre**, sans séjour en face, à une date qu'on ne connaît pas encore au
moment où l'annulation est validée.

**Arbitrages pris avec Adrien le 2026-08-19** (questionnaire) :

| Sujet | Décision |
|---|---|
| Rattachement | **Fiche d'indemnité autonome** — nouvelle table, instantané figé au moment de l'approbation. La réservation continue d'être supprimée. |
| Comptabilisation | **Produit divers hors TVA** — compte `75880000` par défaut, taux de TVA 0 %, les deux paramétrables. |
| Montant | **Net versé uniquement** — un seul montant, celui qui arrive sur le compte. Pas de brut/commission. |
| Déclenchement | **À l'approbation de l'annulation**, avec création manuelle possible depuis Comptabilité. |

## 2. Goal

Au moment de valider une annulation iCal, pouvoir déclarer **l'indemnité attendue de la plateforme**,
la garder **modifiable tant qu'elle n'est pas versée**, puis l'**encaisser à sa date réelle** — après
quoi elle apparaît dans l'aperçu du journal et dans le CSV des ventes du **mois du versement**.

## 3. Functional rules

### 3.3 Comptabilité

14. Une indemnité **`pending` n'existe pas comptablement** : aucune écriture, aucun montant dans le
    CSV. Elle n'est qu'un pense-bête opérationnel.
15. Une indemnité **`received` produit une écriture** dans le journal des ventes (`VT`) **au mois de
    `receivedDate`**, exactement comme un encaissement ou un avoir — même endpoint, même CSV, même
    aperçu visuel. Elle apparaît donc dans le flux chronologique du mois, triée par date.
16. **Forme de l'écriture** (montant net, hors TVA par défaut) :
    - **1 ligne au DÉBIT** du compte client auxiliaire `C<NOM>` (même construction que partout
      ailleurs, `buildClientAccount`) pour le montant versé TTC — c'est le mouvement bancaire.
    - **1 ligne au CRÉDIT** du **compte indemnité** (`75880000` par défaut) pour le même montant.
    - **Si et seulement si** le taux de TVA indemnité configuré est > 0 : le crédit est éclaté en
      HT sur le compte indemnité + TVA sur le compte `44571100` (10 %) ou `44571200` (autre taux),
      via le `vatAccountForRate` existant. À 0 % (défaut) : une seule ligne de crédit, pas de ligne
      de TVA.
    - **Jamais** de ligne de commission (le montant saisi est déjà le net versé) ni de ligne de taxe
      de séjour (une annulation ne génère pas de taxe).
    - Σ débits = Σ crédits, au centime, avec absorption du résidu d'arrondi sur la dernière ligne de
      crédit — même garantie que les autres écritures.
17. **Libellé** de l'écriture : `PRÉNOM NOM` en majuscules (style comptable existant), et à défaut
    `INDEMNITÉ ANNULATION #<id>`.
18. **Colonnes d'extension** du CSV (`Plateforme` / `Prix payé client` / `Commission`) : la
    plateforme est renseignée sur la ligne d'ancrage ; `Prix payé client` et `Commission` restent
    vides (on ne saisit que le net).
19. Le compte indemnité et le taux de TVA indemnité sont **deux réglages globaux**, séparés comme le
    reste de l'application : le **compte** (`75880000` par défaut) s'édite sur la page **Plan
    comptable** (`/comptabilite/plateformes`), à côté du compte de commission par défaut, et y est
    accessible au rôle comptable ; le **taux de TVA** (`0` par défaut) vit dans **Réglages → Général →
    Taux de TVA**, avec les deux autres taux, et n'est affiché qu'en lecture seule sur le Plan
    comptable — exactement le partage déjà en place pour la TVA déductible sur commissions.
## 4. Architecture

### 4.1 Server side (`server/src/`)

| Layer | File | T/C | Responsibility in this change |
|---|---|---|---|
| `server/src/plugins/accounting-export/` | `server/src/plugins/accounting-export/controller.js` | T | Ajoute `compensationsByMonth` au flux `monthEntries` (CSV **et** JSON) — une seule ligne à changer, les deux sorties suivent. |
| `server/src/domains/calendar/models/` | `server/src/plugins/accounting-export/accountingModel.js` | T | `compensationsByMonth({month, year})` → entrées normalisées `direction: 'compensation'` (compte + taux lus dans `app_settings`). |
| `server/src/domains/reservations/controllers/` | `server/src/plugins/accounting-export/platformAccountsController.js` | T | Expose et enregistre les 2 nouveaux réglages avec le compte de commission par défaut. |
| `server/src/domains/settings/utils/` | `server/src/plugins/accounting-export/accountingExport.js` | T | `compensationEntryToRows(entry)` (débit `C<NOM>` / crédit 75xx [+ TVA]) branché dans `entryToRows` sur `direction === 'compensation'` ; `classifyLine` reconnaît `75…` → `revenue` ; `entryToStructured` porte `direction: 'compensation'` + `kind: 'compensation'`. |

### 4.2 Client side (`client/src/`)

| Layer | File | T/C | Responsibility in this change |
|---|---|---|---|
| `client/src/pages/` | `client/src/plugins/accounting-export/AccountingPage.jsx` | T | Monte la section « Indemnités d'annulation » ; le libellé de nature `compensation` rejoint `KIND_LABELS` / badge. |
| `client/src/pages/` | `client/src/plugins/accounting-export/PlatformAccountsPage.jsx` | T | Nouvelle carte « Indemnités d'annulation » : compte éditable + rappel **lecture seule** du taux de TVA. |

## 5. Data model

See the other half.

## 6. UI / UX

See the other half.

## 7. Test plan

See the other half.

## 8. Out of scope

See the other half.

## 9. Open questions

See the other half.
