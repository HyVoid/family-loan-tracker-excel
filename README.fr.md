[ 🌐 عربي ](README.ar.md) | [ 🇩🇪 Deutsch ](README.de.md) | [ 🇫🇷 Français ](README.fr.md) | [ 🇳🇱 Nederlands ](README.nl.md) | [ 🇪🇸 Español ](README.sp.md) | [ 🇬🇧 English ](README.md)

# Kit de rapprochement des prêts familiaux et des flux de fonds : modèle Excel de solde courant et de calcul des intérêts

<img width="1920" height="790" alt="Family Loan Tracker & Running Balance Interest Calculator Excel Preview" src="https://github.com/user-attachments/assets/b1fcefc9-08d3-467c-b57f-d3ce84c85dc4" />

[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](#license)
![Platform](https://img.shields.io/badge/Platform-Free%20Web%20App%20%2B%20Excel%20.XLSX-2ea44f.svg)
![Tool Type](https://img.shields.io/badge/Tool-Loan%20%26%20Interest%20Reconciliation-8b5cf6.svg)
![Automation](https://img.shields.io/badge/Formulas-Auto--Sorting%20%7C%20No%20Macros-brightgreen.svg)

> **Arrêtez de vous disputer pendant des années à propos de virements bancaires désordonnés, de captures d'écran WhatsApp et d'estimations à l'aveugle.**
>
> **Kit de rapprochement des prêts familiaux et des flux de fonds** est un **modèle Excel de suivi de prêts privés et de calcul des intérêts** prêt à l'emploi, associé à une **démo gratuite dans le navigateur**. Collez des années de virements dans les deux sens — même complètement dans le désordre chronologique — pour trier automatiquement chaque paiement, reconstruire le **solde quotidien courant du capital** exact, prendre en compte les **taux d'intérêt historiques variables** (tels que les taux AFR de l'IRS ou des taux familiaux personnalisés) et générer un solde équitable et transparent **Capital vs. Intérêts courus** à ce jour.

### Essayez gratuitement dans votre navigateur — ou gardez vos registres privés hors ligne pour toujours

Testez dès maintenant la logique de rapprochement avec des chiffres synthétiques dans votre navigateur, examinez la mise en page dans Google Sheets, ou devenez propriétaire du **classeur Excel 100% hors ligne** complet avec un **achat unique** (aucun abonnement, adossé à une **garantie de remboursement de 30 jours sans conditions**) :

- 🌐 **[Lancez l'application web gratuite de suivi des prêts intra-familiaux](https://hyvoid.github.io/family-loan-tracker-excel/)**
  Aucune inscription. Aucune installation. Testez directement dans votre navigateur le fonctionnement des avances dans les deux sens, des remboursements partiels et des taux d'intérêt variables.
- 📥 **[Obtenez le modèle Excel hors ligne de rapprochement de prêts (.XLSX) — achat unique](https://theseusworkshop.com/l/auauhp?utm_source=github&utm_medium=GitHub%20README&utm_campaign=readme%20new%20launch&utm_content=family-fund-interest-reconciliation)**
  Conservez les dossiers financiers sensibles de famille, de succession ou de co-investissement **100% privés sur votre propre ordinateur**, mettez à jour les remboursements mensuels en cours en quelques secondes et générez des pistes d'audit propres. *Garantie de remboursement de 30 jours.*
- 👀 **[Examinez la mise en page à 5 onglets sur Google Sheets](https://docs.google.com/spreadsheets/d/1RSSBntal8NpCcZ7kQkvuOOjyZfdIQcxt/edit?usp=sharing&ouid=108770714531989318327&rtpof=true&sd=true)**
  Prévisualisez chaque feuille de calcul, chaque configuration de paramètres et chaque résumé de sortie avant l'achat. *(Remarque : l'aperçu Google Sheets peut afficher occasionnellement des avertissements de compatibilité `#NAME?` qui n'apparaissent pas à l'ouverture dans Microsoft Excel.)*

> 💡 *Vous utilisez des fonds familiaux ou du capital de co-investisseurs pour acheter un terrain ou construire un petit projet de maisons en bande ? Présélectionnez d'abord l'opération immobilière avec notre **[outil gratuit (0 $+) de présélection d'opérations de promotion immobilière](https://github.com/HyVoid/real-estate-development-feasibility-excel)**, puis suivez ici proprement chaque contribution de partenaire ou de membre de la famille.*

---

## Démo navigateur gratuite vs. classeur Excel hors ligne complet

Les finances personnelles et familiales sont sensibles. Utilisez la démo navigateur pour tester la logique de calcul avec des chiffres d'exemple, puis passez au fichier `.xlsx` hors ligne lorsque vous êtes prêt à saisir des enregistrements réels et à tenir un registre permanent et privé :

| Capacité | Démo navigateur gratuite | Classeur Excel hors ligne complet (.XLSX) |
| :--- | :--- | :--- |
| **Test de la logique de solde courant et d'intérêts** | Inclus (instantané) | Inclus (prêt pour copier-coller CSV) |
| **Stockage local 100% privé (aucun envoi dans le cloud)** | Session navigateur uniquement | **Enregistré en privé sur votre propre appareil** |
| **Tri automatique des virements bancaires hors ordre** | Démo rapide | **Moteur dynamique complet (`SORTBY` + `SCAN`)** |
| **Grille de taux variables historiques (ex. IRS AFR)** | Configuration d'exemple | **Table de taux à dates d'effet entièrement modifiable** |
| **Gestion permanente des remboursements mensuels** | Session uniquement | **Ajout de nouvelles lignes & report automatique à `TODAY()`** |
| **Piste d'audit partageable (Capital vs. Intérêts)** | Vue basique | **`04_Summary` propre & feuille d'audit chronologique complète** |
| **Tarification & garantie** | 100% gratuit | **Paiement unique (pas de SaaS) + garantie de remboursement de 30 jours** |

---

## 6 problèmes de prêts familiaux et entre co-investisseurs résolus automatiquement

Que vous suiviez un apport immobilier financé par un parent, que vous régliez une succession ou que vous partagiez un financement informel entre frères et sœurs sur une opération immobilière, ce tableur transforme des enregistrements dispersés en chiffres clairs et équitables :

| Point de friction courant (sans cet outil) | Solution de rapprochement automatisée (dans le classeur) |
| :--- | :--- |
| **Perte de suivi entre sommes prêtées et remboursées** | **Directions de flux de trésorerie normalisées :** sépare proprement les avances (sorties) des remboursements partiels (entrées), pour ne jamais inverser un signe `+` ou `-` par erreur. |
| **Relevés bancaires collés dans le désordre** | **Tri automatique sans effort :** collez des dates brutes issues de plusieurs exports CSV bancaires dans n'importe quel ordre — le moteur trie automatiquement toute la chronologie par ordre chronologique avant de calculer. |
| **Intérêts forfaitaires injustes sur des soldes variables** | **Calcul exact des intérêts par intervalle :** calcule les intérêts jour par jour sur le solde courant réel entre chaque virement — et non sur une estimation de fin d'année. |
| **Taux d'intérêt modifiés au fil des années** | **Correspondance des taux par dates d'effet :** associez des taux de marché changeants (comme les taux AFR annuels de l'IRS ou des taux convenus personnalisés) à des dates exactes — chaque période tire automatiquement son taux correspondant. |
| **Montants de règlement forfaitaires difficiles à expliquer** | **Ventilation transparente Capital vs. Intérêts :** isole le capital restant dû des intérêts courus afin que chaque membre de la famille ou co-investisseur puisse vérifier les calculs ligne par ligne. |
| **Glissement manuel des formules chaque mois** | **Auto-extension jusqu'à aujourd'hui :** ajoutez un nouveau remboursement en bas du registre et le moteur à tableaux dynamiques reporte automatiquement les intérêts courus jusqu'à `TODAY()`. |

---

## Pourquoi un simple `SUM()` déclenche des disputes familiales (et comment ce tableur y remédie)

Les arrangements financiers informels — des parents qui aident pour un apport immobilier, ou des frères et sœurs qui cofinancent une rénovation — ne commencent presque jamais avec un logiciel bancaire. L'argent circule dans les deux sens pendant des années entre comptes courants, Venmo et courriels.

Finalement, tout le monde pose la question la plus difficile :
> **« Combien est réellement dû aujourd'hui — et combien d'intérêts équitables se sont accumulés pendant que les soldes montaient et descendaient au fil des ans ? »**

Un simple `=SUM()` indique le capital net, mais ignore le **temps**. Considérez seulement quatre virements :
- **Janv. 2020 :** Avance `$20,000` -> Solde courant : **`$20,000`**
- **Sept. 2020 :** Avance `$10,000` -> Solde courant : **`$30,000`**
- **Juin 2021 :** Remboursement `$8,000` -> Solde courant : **`$22,000`**
- **Mars 2022 :** Remboursement `$5,000` -> Solde courant : **`$17,000`** (en cours d'accumulation jusqu'à `TODAY()`)

Facturer des intérêts sur les `$17,000` finaux sous-estime les années pendant lesquelles `$30,000` sont restés dus ; deviner un taux forfaitaire surfacture les remboursements déjà effectués. Ce classeur reconstruit automatiquement chaque intervalle afin que le chiffre de règlement final soit **mathématiquement équitable, traçable et sans drame**.

---

## Démarrage rapide : de relevés bancaires désordonnés à un règlement équitable en 4 étapes

Aucun diplôme de comptabilité requis. Zéro macro VBA. **Zéro glissement manuel de formules.**

1. **Définissez les règles de votre accord (`01_Parameters`) :** choisissez votre symbole monétaire, la base de décompte des jours (ex. `365` ou `360`), les libellés de sens des virements, et saisissez votre grille de taux d'intérêt à dates d'effet, fixe ou historique.
2. **Collez vos virements bruts (`02_Transactions`) :** copiez-collez l'identifiant de transaction, la date, le sens (Avance/Remboursement), le montant et le mémo directement depuis vos exports bancaires — même si les dates sont mélangées.
3. **Laissez le moteur dynamique reconstruire la chronologie (`03_CalcEngine`) :** le classeur trie automatiquement chaque date, reconstruit le capital courant quotidien, fait correspondre les taux historiques et calcule les intérêts exacts pour chaque intervalle ouvert jusqu'à aujourd'hui.
4. **Partagez la ventilation claire du solde (`04_Summary`) :** examinez le **Capital restant dû net**, les **Intérêts courus** et le **Total actuellement dû** dans un résumé clair — puis ajoutez simplement les remboursements futurs dès qu'ils surviennent.

👉 **[Téléchargez le modèle Excel hors ligne de rapprochement des prêts familiaux et des intérêts (.XLSX) — achat unique avec garantie de 30 jours](https://theseusworkshop.com/l/auauhp?utm_source=github&utm_medium=GitHub%20README&utm_campaign=readme%20new%20launch&utm_content=family-fund-interest-reconciliation)**

---

## À qui s'adresse ce kit

Conçu pour des particuliers et de petits opérateurs qui ont besoin d'un **enregistrement équitable et transparent** sans payer pour un logiciel comptable surchargé :

- **Parents et enfants adultes (« banque de papa et maman »)** : suivez les prêts d'apport immobilier, le soutien aux études ou les prêts-relais familiaux avec des conditions claires et équitables qui protègent les relations familiales.
- **Frères et sœurs, amis et co-investisseurs immobiliers (partenaires JV)** : suivez les injections de capital informelles, les avances pour réparations et les distributions partielles sur une location partagée, une revente ou un projet foncier.
- **Exécuteurs testamentaires et fiduciaires familiaux** : rapprochez des années de virements historiques intra-familiaux et produisez une grille de soldes propre et traçable pour un règlement successoral ou de succession.
- **Propriétaires de petites entreprises et family offices** : surveillez les prélèvements informels des dirigeants, les avances aux actionnaires et les mouvements de trésorerie entre entités sans mettre en place un ERP.
- **Prêteurs privés / entre particuliers (P2P)** : remplacez des tableurs maison fragiles par un registre automatisé à solde courant qui reste exact à mesure que les paiements partiels arrivent.

> **Remarque honnête sur le périmètre :** ce kit fournit un rapprochement mathématique transparent et une aide à la décision. Il ne remplace ni un expert-comptable certifié (CPA), ni des contrats de prêt juridiques formels, ni des conseils fiscaux ou successoraux officiels.

---

## Détails techniques et audit des formules

<details>
<summary><strong>Cliquez pour développer : architecture à 5 feuilles, 3 pièges de rapprochement, formules à tableaux dynamiques et règles de validation</strong></summary>

### Architecture du classeur (5 feuilles connectées)

| Feuille | Rôle | Entrée / Sortie |
| :--- | :--- | :--- |
| **`00_Instructions`** | Guide de configuration en langage clair, notes de version et règles d'utilisation | Guide statique |
| **`01_Parameters`** | Monnaie, libellés de sens, base de décompte des jours, méthode d'intérêts & table de taux à dates d'effet | Saisie utilisateur |
| **`02_Transactions`** | Registre historique des mouvements de fonds dans les deux sens (prêt pour copier-coller) | Saisie utilisateur + mouvement signé |
| **`03_CalcEngine`** | Tri automatique, capital courant, recherche de taux, jours par intervalle & moteur d'intérêts | 100% formules à tableaux dynamiques |
| **`04_Summary`** | Capital actuellement dû, intérêts courus & résumé du solde total | Vue de direction pilotée par formules |

Les données circulent strictement dans un seul sens :

```text
01_Parameters
      │
      ├──────────────┐
      │              ▼
      │       02_Transactions
      │              │
      │              ▼
      └──────► 03_CalcEngine (Auto-Sort -> Running Principal -> Rate Match -> Period Interest)
                     │
                     ▼
                 04_Summary (Net Principal + Accrued Interest = Total Outstanding)
```

---

### Trois pièges courants que ce moteur élimine

1. **Traiter les virements nets cumulés comme la réponse complète :** soustraire les remboursements des avances donne le capital net, mais ignore combien de temps des soldes plus élevés sont restés impayés. Le moteur utilise `SCAN()` pour reconstruire le capital courant après chaque événement.
2. **Appliquer un seul taux d'intérêt sur plusieurs années :** les taux de marché (ex. IRS AFR) évoluent dans le temps. Le moteur utilise `XLOOKUP(..., -1)` contre une grille de dates d'effet ordonnée afin que chaque période applique le taux en vigueur à cette date.
3. **Calculer des intérêts forfaitaires entre deux dates sur des soldes changeants :** au lieu de deviner une période statique unique, le moteur calcule les jours exacts écoulés entre virements consécutifs et étend automatiquement le dernier solde ouvert jusqu'à `TODAY()`.

---

### Référence des formules à tableaux dynamiques (zéro VBA / aucune macro)

> **Note sur la version d'Excel :** comme ce moteur utilise des fonctions modernes à tableaux dynamiques (`LET`, `LAMBDA`, `SCAN`, `MAP`, `SORTBY`, `HSTACK`, `FILTER`, `XLOOKUP`) pour fournir une **automatisation sans aucun glissement de formule**, **Microsoft 365** (ou Excel 2024+) est recommandé pour une compatibilité native complète.

<details>
<summary>Sens de transaction -> mouvement signé normalisé</summary>

```excel
=LET(
    tx_dates, FILTER(A2:A10000, A2:A10000<>""),
    dirs, FILTER(C2:C10000, A2:A10000<>""),
    amts, FILTER(D2:D10000, A2:A10000<>""),
    out_dir, '01_Parameters'!$B$8,
    in_dir, '01_Parameters'!$B$9,
    MAP(
        dirs,
        amts,
        LAMBDA(d, a,
            IF(d=out_dir, a, IF(d=in_dir, -a, 0))
        )
    )
)
```

</details>

<details>
<summary>Tri chronologique automatique & capital courant</summary>

```excel
/* Chronological sorting regardless of input order */
=LET(
    raw_dates, FILTER('02_Transactions'!B2:B10000, '02_Transactions'!A2:A10000<>""),
    raw_mvmt, FILTER('02_Transactions'!E2:E10000, '02_Transactions'!A2:A10000<>""),
    SORTBY(HSTACK(raw_dates, raw_mvmt), raw_dates, 1)
)

/* Running principal balance */
=SCAN(0, B2#, LAMBDA(prev_bal, curr_mvmt, prev_bal + curr_mvmt))
```

</details>

<details>
<summary>Correspondance des taux par dates d'effet, jours par intervalle & intérêts courus</summary>

```excel
/* Match applicable historical rate */
=MAP(A2#, LAMBDA(d,
    XLOOKUP(d, '01_Parameters'!$A$13:$A$20, '01_Parameters'!$B$13:$B$20, 0, -1)
))

/* Days elapsed per balance interval (extending final row to TODAY) */
=LET(
    dates, A2#,
    n, ROWS(dates),
    MAP(SEQUENCE(n), LAMBDA(i,
        IF(i = n, TODAY() - INDEX(dates, i), INDEX(dates, i + 1) - INDEX(dates, i))
    ))
)

/* Period interest & cumulative accrued interest */
=LET(
    principals, C2#,
    rates, D2#,
    days, E2#,
    day_base, '01_Parameters'!$B$4,
    principals * rates * (days / day_base)
)

=SCAN(0, F2#, LAMBDA(prev_int, curr_int, prev_int + curr_int))
```

</details>

---

### Règles de validation opérationnelle et de dépannage

| Champ / Zone | Règle | Sauvegarde / comportement |
| :--- | :--- | :--- |
| **Identifiant & date de transaction** | Identifiant unique valide et format de date Excel | Garantit un tri chronologique propre |
| **Libellé de sens** | Doit correspondre aux libellés Avance/Remboursement de `01_Parameters` | La correspondance exacte garantit le signe `+` / `-` correct |
| **Montant** | Saisir des nombres absolus positifs | Évite les inversions accidentelles de signe double négatif |
| **Table de taux à dates d'effet** | Tenir dans l'ordre chronologique croissant | Requis pour une correspondance `XLOOKUP(..., -1)` exacte |
| **Base de décompte des jours** | Standard `365` ou `360` | Contrôle le taux d'accumulation quotidien exact |
| **Zone de débordement dynamique** | Garder les colonnes de sortie des formules dégagées en dessous | Évite les erreurs d'obstruction `#SPILL!` |
| **Mode de calcul Excel** | Garder réglé sur `Automatic` | Garantit l'actualisation instantanée de `TODAY()` et des nouvelles lignes |

</details>

---

## À propos de Theseus Workshop

Je conçois des **kits de décision Excel prêts à l'emploi** pour des problèmes financiers et professionnels pratiques qui comportent trop de paramètres pour un calcul mental — sans vous obliger à apprendre un logiciel comptable complexe ni à payer des abonnements mensuels.

Chaque classeur part d'un principe simple : **mettre des chiffres désordonnés dans une chronologie propre afin de prendre la prochaine décision en toute confiance.**

👉 **Explorez plus de 25 modèles Excel prêts à l'emploi :** [**Visitez Theseus Workshop**](https://theseusworkshop.com?utm_source=github&utm_medium=GitHub%20README_About&utm_content=family-fund-interest-reconciliation)

## Plus de kits de décision professionnels et personnels prêts à l'emploi

### Finances personnelles, trésorerie et capital privé
- **[Personal-Business-Dual-Track-Budget-Manager](https://github.com/HyVoid/Personal-Business-Dual-Track-Budget-Manager)** — Où les finances personnelles et professionnelles se mélangent-elles ?
- **[investment-pool-nav-excel-template](https://github.com/HyVoid/investment-pool-nav-excel-template)** — Combien revient à chaque investisseur ou participant familial selon la date d'entrée et la valeur liquidative actuelle ?
- **[rolling-cashflow-forecast](https://github.com/HyVoid/rolling-cashflow-forecast)** — Pourquoi la trésorerie est-elle toujours tendue, et quand la liquidité baissera-t-elle la prochaine fois ?
- **[3-statement-financial-model-excel](https://github.com/HyVoid/3-statement-financial-model-excel)** — Comment les choix opérationnels et de financement se répercutent-ils sur votre compte de résultat, votre bilan et votre flux de trésorerie intégrés ?
- **[saas-finance-mrr-burn-rate-excel](https://github.com/HyVoid/saas-finance-mrr-burn-rate-excel)** — Pouvez-vous financer les recrutements et le marketing de ce mois sans épuiser vos réserves ?
- **[startup-financial-model-excel](https://github.com/HyVoid/startup-financial-model-excel)** — La croissance manquera-t-elle de trésorerie avant que les premières cohortes de clients ne remboursent ?

### Immobilier, biens et construction
- **[real-estate-development-feasibility-excel](https://github.com/HyVoid/real-estate-development-feasibility-excel)** *(Gratuit / 0 $+)* — À quel prix maximum du terrain un lotissement résidentiel ou une construction de maisons en bande devient-il un investissement finançable ?
- **[Real-Estate-Valuation-all-in-one-calculator](https://github.com/HyVoid/Real-Estate-Valuation-all-in-one-calculator)** — Évaluez locations, achats-reventes avec travaux, BRRRR, Airbnbs et constructions avec un radar de déficit de trésorerie sur 60 mois.
- **[Multifamily-Value-Add-Acquisition-Model](https://github.com/HyVoid/Multifamily-Value-Add-Acquisition-Model)** — Une acquisition d'immeuble de 5 logements et plus crée-t-elle encore de la valeur après le renouvellement des baux logement par logement et les plafonds de prêt LTV/DSCR/Debt Yield ?
- **[RTL_Loan_Sizer_Pricer](https://github.com/HyVoid/RTL_Loan_Sizer_Pricer)** — Quelle structure de prêt relais ou de prêt pour achat-revente avec travaux fonctionne sous différentes hypothèses d'emprunteur et de garantie ?
- **[construction-job-costing-excel-template](https://github.com/HyVoid/construction-job-costing-excel-template)** — Quels projets et clients d'entrepreneurs sont réellement rentables après les coûts réels de chantier ?
- **[uk-residential-costing-software](https://github.com/HyVoid/uk-residential-costing-software)** — Une construction résidentielle au Royaume-Uni atteindra-t-elle sa marge cible une fois les tarifs d'artisans, les facteurs de gaspillage et la logistique de chantier modifiés ?

### E-commerce, distribution et rentabilité des places de marché
- **[ecommerce-profit-calculator-excel](https://github.com/HyVoid/ecommerce-profit-calculator-excel)** — Quelles commandes gagnent réellement de l'argent après l'expédition, les frais de paiement et les commissions des places de marché ?
- **[shopify-cash-flow-forecast-excel-toolkit](https://github.com/HyVoid/shopify-cash-flow-forecast-excel-toolkit)** — Quels engagements d'inventaire et publicitaires déclencheront une crise de trésorerie dans les 12 prochaines semaines ?
- **[shopify-pnl-reconciliation-excel](https://github.com/HyVoid/shopify-pnl-reconciliation-excel)** — Chaque boutique Shopify est-elle réellement rentable une fois le COGS par SKU, les frais bancaires et les frais généraux partagés rapprochés ?
- **[amazon-wbr-sqp-analytics-template](https://github.com/HyVoid/amazon-wbr-sqp-analytics-template)** — Quels produits et mots-clés ont réellement motivé les variations de performance Amazon de cette semaine ?
- **[landed-cost-calculator-retail-deduction-excel](https://github.com/HyVoid/landed-cost-calculator-retail-deduction-excel)** — Quelle est la marge nette réelle par SKU après le fret réel, les droits de douane et les retenues des distributeurs ?

### Tarification, fabrication et allocation des coûts
- **[b2b-pricing-landed-cost-excel-model](https://github.com/HyVoid/b2b-pricing-landed-cost-excel-model)** — Quels prix de gros préservent la marge après le fret, les droits de douane, les conditions de paiement et le change ?
- **[food-manufacturing-cost-calculator-excel](https://github.com/HyVoid/food-manufacturing-cost-calculator-excel)** — Quels SKUs sont rentables après la main-d'œuvre d'usine, les services, les frais généraux et les ingrédients ?
- **[custom-label-pricing-calculator](https://github.com/HyVoid/custom-label-pricing-calculator)** — Que devez-vous chiffrer à chaque palier de quantité pour rester compétitif et rentable ?
- **[Revenue-Management-Decision-Engine](https://github.com/HyVoid/Revenue-Management-Decision-Engine)** — La demande réelle a-t-elle suffisamment changé pour justifier un ajustement de prix ?
- **[multi-entity-expense-allocation](https://github.com/HyVoid/multi-entity-expense-allocation)** — Les factures fournisseurs partagées sont-elles réparties équitablement entre entités et actifs d'exploitation ?
- **[assisted-living-cost-allocation-excel](https://github.com/HyVoid/assisted-living-cost-allocation-excel)** — Quelle part de la marge du bâtiment est réelle et quelle part est déformée par l'allocation des coûts du groupe ?

### Logistique, commerce transfrontalier et opérations de services
- **[Multi-Currency-Trade-Financial-Analyzer](https://github.com/HyVoid/Multi-Currency-Trade-Financial-Analyzer)** — Quels flux commerciaux transfrontaliers restent rentables après les variations de devises ?
- **[freight-forwarder-job-costing-excel](https://github.com/HyVoid/freight-forwarder-job-costing-excel)** — Quelles réservations de fret sont réellement bénéficiaires entre devises mixtes, frais et coûts de conteneurs ?
- **[cross-entity-logistics-console](https://github.com/HyVoid/cross-entity-logistics-console)** — Quels conteneurs et clients sont rentables entre les opérations de douane et de flotte ?
- **[Flora-Pastry-Coffee-Shop-Operating-Control-System](https://github.com/HyVoid/Flora-Pastry-Coffee-Shop-Operating-Control-System)** — Un café ou une boulangerie est-il réellement rentable après les coûts des recettes, la main-d'œuvre et les dépenses d'exploitation quotidiennes ?
- **[travel-agency-accounting-excel-template](https://github.com/HyVoid/travel-agency-accounting-excel-template)** — Quelles réservations de circuits génèrent un bénéfice net et une trésorerie positive entre plusieurs devises ?

---

## Questions, retours et mises à jour du produit

Ce dépôt prend en charge le **Kit de rapprochement des prêts familiaux et des flux de fonds**. Utilisez les canaux ci-dessous pour séparer les problèmes techniques reproductibles des questions d'utilisation et des idées de flux de travail :

- **Questions et adéquation au flux de travail :** [Posez vos questions sur le sens des transactions, la base de décompte des jours ou les grilles de taux dans la Q&A communautaire](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/questions)
- **Idées et améliorations :** [Suggérez de nouvelles fonctionnalités de rapprochement ou de nouveaux modèles](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/ideas)
- **Mises à jour du produit :** [Suivez les notes de maintenance et les nouvelles versions](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/product-updates)
- **Signaler un bug technique :** [Ouvrez un rapport de bug](https://github.com/HyVoid/family-loan-tracker-excel/issues/new?template=bug-report.yml) avec votre version d'Excel, la feuille concernée et des étapes d'exemple synthétiques.

### Confidentialité et exemples sûrs

Pour préserver votre vie privée, **ne publiez jamais de vrais noms de famille, coordonnées bancaires, numéros de compte, exports CSV, contrats de prêt, adresses ou données financières identifiables** dans les Issues ou Discussions publiques de GitHub. Utilisez toujours des dates fictives et des montants d'exemple synthétiques.

Pour la démo navigateur gratuite, ne saisissez pas de données financières personnelles sensibles sans avoir vérifié indépendamment son comportement actuel en matière de confidentialité et de traitement des données — pour de vrais registres privés, utilisez le **classeur `.xlsx` hors ligne** enregistré localement sur votre propre appareil.

## Licence

Ce projet est publié sous la licence **Apache License 2.0**.

Consultez le fichier `LICENSE` du dépôt pour connaître les conditions complètes.
