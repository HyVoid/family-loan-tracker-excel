[ 🌐 عربي ](README.ar.md) | [ 🇩🇪 Deutsch ](README.de.md) | [ 🇫🇷 Français ](README.fr.md) | [ 🇳🇱 Nederlands ](README.nl.md) | [ 🇪🇸 Español ](README.sp.md) | [ 🇬🇧 English ](README.md)

# Family Loan & Fund Flow Reconciliation Toolkit: Running Balance & Interest Calculator Excel Template

<img width="1920" height="790" alt="Family Loan Tracker & Running Balance Interest Calculator Excel Preview" src="https://github.com/user-attachments/assets/b1fcefc9-08d3-467c-b57f-d3ce84c85dc4" />

[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](#license)
![Platform](https://img.shields.io/badge/Platform-Free%20Web%20App%20%2B%20Excel%20.XLSX-2ea44f.svg)
![Tool Type](https://img.shields.io/badge/Tool-Loan%20%26%20Interest%20Reconciliation-8b5cf6.svg)
![Automation](https://img.shields.io/badge/Formulas-Auto--Sorting%20%7C%20No%20Macros-brightgreen.svg)

> **Stop arguing over years of messy bank transfers, WhatsApp screenshots, and guesswork.**
>
> **Family Loan & Fund Flow Reconciliation Toolkit** is a plug-and-play **private loan tracker and interest calculator Excel template** paired with a **free browser demo**. Paste years of two-way transfers—even completely out of chronological order—to automatically sort every payment, rebuild the exact **daily running principal balance**, match **changing historical interest rates** (such as IRS AFR or custom family rates), and generate a fair, transparent **Principal vs. Accrued Interest** balance up to today.

### Try Free in Your Browser — Or Keep Your Private Records Offline Forever

Test the reconciliation logic right now with synthetic numbers in your browser, inspect the layout in Google Sheets, or own the complete **100% offline Excel workbook** with a **one-time purchase** (no subscriptions, backed by a **30-day, no-questions-asked money-back guarantee**):

- 🌐 **[Launch the Free Inter-Family Loan Tracker Web App](https://hyvoid.github.io/family-loan-tracker-excel/)**
  No signup. No installation. Test how two-way advances, partial repayments, and variable interest rates work right in your browser.
- 📥 **[Get the Offline Excel Loan Reconciliation Template (.XLSX) — One-Time Purchase](https://theseusworkshop.com/l/auauhp?utm_source=github&utm_medium=GitHub%20README&utm_campaign=readme%20new%20launch&utm_content=family-fund-interest-reconciliation)**
  Keep sensitive family, estate, or co-investor financial records **100% private on your own computer**, update ongoing monthly repayments in seconds, and generate clean audit trails. *30-day money-back guarantee.*
- 👀 **[Inspect the 5-Tab Spreadsheet Layout on Google Sheets](https://docs.google.com/spreadsheets/d/1RSSBntal8NpCcZ7kQkvuOOjyZfdIQcxt/edit?usp=sharing&ouid=108770714531989318327&rtpof=true&sd=true)**
  Preview every worksheet, parameter setup, and output summary before buying. *(Note: Google Sheets preview may display occasional `#NAME?` compatibility warnings that do not occur when opened in Microsoft Excel.)*

> 💡 *Using family funds or co-investor capital to buy land or build a small townhouse project? Screen the property deal first with our **[Free ($0+) Real Estate Development Deal Screening Tool](https://github.com/HyVoid/real-estate-development-feasibility-excel)**, then track every partner or family contribution cleanly here.*

---

## Free Browser Demo vs. Full Offline Excel Workbook

Personal and family finances are sensitive. Use the browser demo to test the calculation logic with sample numbers, then upgrade to the offline `.xlsx` file when you are ready to enter real records and maintain a permanent, private ledger:

| Capability | Free Browser Demo | Full Offline Excel Workbook (.XLSX) |
| :--- | :--- | :--- |
| **Test Running Balance & Interest Logic** | Included (Instant) | Included (Copy-Paste CSV Ready) |
| **100% Private Local Storage (No Cloud Upload)** | Browser Session Only | **Saved Privately on Your Own Device** |
| **Auto-Sorting Out-of-Order Bank Transfers** | Quick Demo | **Full Dynamic Engine (`SORTBY` + `SCAN`)** |
| **Historical Variable Rate Schedule (e.g., IRS AFR)** | Sample Setup | **Fully Editable Effective-Date Rate Table** |
| **Permanent Monthly Repayment Servicing** | Session Only | **Append New Rows & Auto-Roll to `TODAY()`** |
| **Shareable Audit Trail (Principal vs. Interest)** | Basic View | **Clean `04_Summary` & Full Chronological Audit Sheet** |
| **Pricing & Guarantee** | 100% Free | **One-Time Payment (No SaaS) + 30-Day Money-Back Guarantee** |

---

## 6 Messy Family & Co-Investor Loan Problems Solved Automatically

Whether you are tracking a parent-funded home down payment, reconciling an estate, or splitting informal funding between siblings on a real estate deal, this spreadsheet turns scattered records into clear, fair numbers:

| Common Pain Point (Without This Tool) | Automated Reconciliation Solution (Inside the Workbook) |
| :--- | :--- |
| **Lost track of money lent vs. repaid** | **Standardized Cash Flow Directions:** Cleanly separates advances (outflows) from partial repayments (inflows) so you never flip a `+` or `-` sign by mistake. |
| **Bank statements pasted out of order** | **Zero-Effort Auto-Sorting:** Paste raw dates from multiple bank CSVs in any order—the engine automatically sorts the entire timeline chronologically before calculating. |
| **Unfair flat interest on changing balances** | **Exact Interval Interest Accrual:** Calculates interest day-by-day against the actual running balance between every single transfer—not on one end-of-year guess. |
| **Interest rates changed over the years** | **Effective-Date Rate Matching:** Map changing market rates (like annual IRS AFR or custom agreed rates) to exact dates—each period automatically pulls its matching rate. |
| **Hard-to-explain lump-sum payoff numbers** | **Transparent Principal vs. Interest Split:** Isolates remaining principal from accrued interest so every family member or co-investor can verify the math line by line. |
| **Manually dragging formulas every month** | **Self-Extending to Today:** Add a new repayment at the bottom of the ledger and the dynamic-array engine automatically rolls accrued interest forward to `TODAY()`. |

---

## Why a Simple `SUM()` Starts Family Arguments (And How This Fixes It)

Informal financial arrangements—like parents helping with a property down payment, or siblings co-funding a renovation—almost never start with bank software. Money moves back and forth for years across checking accounts, Venmo, and emails.

Eventually, everyone asks the hardest question:
> **"What is actually owed today—and how much fair interest accrued while balances went up and down over the years?"**

A simple `=SUM()` tells you net principal, but it ignores **time**. Consider just four transfers:
- **Jan 2020:** Advance `$20,000` -> Running balance: **`$20,000`**
- **Sep 2020:** Advance `$10,000` -> Running balance: **`$30,000`**
- **Jun 2021:** Repay `$8,000` -> Running balance: **`$22,000`**
- **Mar 2022:** Repay `$5,000` -> Running balance: **`$17,000`** (accruing through `TODAY()`)

Charging interest on the final `$17,000` undercounts the years when `$30,000` was outstanding; guessing a flat rate overcharges repayments already made. This workbook reconstructs every single interval automatically so the final settlement number is **mathematically fair, traceable, and drama-free**.

---

## Quick Start: From Messy Bank Records to a Fair Settlement in 4 Steps

No accounting degree required. Zero VBA macros. **Zero manual formula dragging.**

1. **Set Your Agreement Rules (`01_Parameters`):** Choose your currency symbol, day-count basis (e.g., `365` or `360`), transfer direction labels, and enter your fixed or historical effective-date interest rate schedule.
2. **Paste Your Raw Transfers (`02_Transactions`):** Copy-paste Transaction ID, Date, Direction (Advance/Repayment), Amount, and Memo straight from your bank exports—even if the dates are mixed up.
3. **Let the Dynamic Engine Reconstruct the Timeline (`03_CalcEngine`):** The workbook automatically sorts every date, rebuilds the daily running principal, matches historical rates, and computes exact interest for every open interval through today.
4. **Share the Clean Balance Breakdown (`04_Summary`):** Review **Net Outstanding Principal**, **Accrued Interest**, and **Current Total Outstanding** in one clear summary—then simply append future repayments whenever they happen.

👉 **[Download the Offline Family Loan & Interest Reconciliation Excel Template (.XLSX) — One-Time Purchase with 30-Day Guarantee](https://theseusworkshop.com/l/auauhp?utm_source=github&utm_medium=GitHub%20README&utm_campaign=readme%20new%20launch&utm_content=family-fund-interest-reconciliation)**

---

## Who This Toolkit Is Built For

Built for everyday people and small operators who need a **fair, transparent record** without paying for bloated bookkeeping software:

- **Parents & Adult Children ("Bank of Mom & Dad")**: Track home down-payment loans, tuition support, or family bridge loans with clear, fair terms that protect family relationships.
- **Siblings, Friends & Real Estate Co-Investors (JV Partners)**: Track informal capital injections, repair advances, and partial distributions on a shared rental, flip, or land project.
- **Estate Executors & Family Trustees**: Reconcile years of historical inter-family transfers and produce a clean, traceable balance schedule for probate or estate settlements.
- **Small Business Owners & Family Offices**: Monitor informal owner draws, shareholder advances, and inter-entity cash movements without setting up an ERP.
- **Private / Peer-to-Peer (P2P) Lenders**: Replace fragile homemade spreadsheets with an automated running-balance ledger that stays accurate as partial payments arrive.

> **Honest Scope Note:** This toolkit provides transparent mathematical reconciliation and decision support. It does not replace a Certified Public Accountant (CPA), formal legal loan contracts, or official tax/estate legal advice.

---

## Technical Details & Formula Audit

<details>
<summary><strong>Click to expand: 5-Sheet Architecture, 3 Reconciliation Traps, Dynamic-Array Formulas & Validation Rules</strong></summary>

### Workbook Architecture (5 Connected Worksheets)

| Sheet | Role | Input / Output |
| :--- | :--- | :--- |
| **`00_Instructions`** | Plain-English setup guide, version notes, and operating rules | Static guide |
| **`01_Parameters`** | Currency, direction labels, day-count basis, interest method & effective-date rate table | User input |
| **`02_Transactions`** | Two-way historical fund movement ledger (copy-paste ready) | User input + signed movement |
| **`03_CalcEngine`** | Auto-sorting, running principal, rate lookup, interval days & interest engine | 100% dynamic-array formulas |
| **`04_Summary`** | Current outstanding principal, accrued interest & total balance summary | Formula-driven executive view |

Data flows strictly in one direction:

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

### Three Common Traps This Engine Eliminates

1. **Treating cumulative net transfers as the full answer:** Subtracting repayments from advances yields net principal, but ignores how long higher balances remained unpaid. The engine uses `SCAN()` to rebuild the running principal after every event.
2. **Applying one interest rate across multiple years:** Market rates (e.g., IRS AFR) change over time. The engine uses `XLOOKUP(..., -1)` against an ordered effective-date schedule so every period applies the rate active on that date.
3. **Computing flat date-to-date interest across changing balances:** Instead of guessing one static timeframe, the engine computes exact elapsed days between consecutive transfers and automatically extends the final open balance to `TODAY()`.

---

### Core Dynamic-Array Formula Reference (Zero VBA / No Macros)

> **Excel Version Note:** Because this engine uses modern dynamic-array functions (`LET`, `LAMBDA`, `SCAN`, `MAP`, `SORTBY`, `HSTACK`, `FILTER`, `XLOOKUP`) to deliver **zero-formula-dragging automation**, **Microsoft 365** (or Excel 2024+) is recommended for full native compatibility.

<details>
<summary>Transaction Direction -> Standardized Signed Movement</summary>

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
<summary>Chronological Auto-Sorting & Running Principal</summary>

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
<summary>Effective-Date Rate Matching, Interval Days & Accrued Interest</summary>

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

### Operational Validation & Troubleshooting Rules

| Field / Area | Rule | Safeguard / Behavior |
| :--- | :--- | :--- |
| **Transaction ID & Date** | Valid unique ID and Excel date format | Ensures clean chronological sorting |
| **Direction Label** | Must match `01_Parameters` Advance/Repayment labels | Exact match guarantees correct `+` / `-` sign |
| **Amount** | Enter as positive absolute numbers | Prevents accidental double-negative sign flips |
| **Effective-Date Rate Table** | Maintain in chronological ascending order | Required for accurate `XLOOKUP(..., -1)` matching |
| **Day-Count Basis** | Standard `365` or `360` | Controls exact daily accrual rate |
| **Dynamic Spill Area** | Keep formula output columns below clear | Prevents `#SPILL!` obstruction errors |
| **Excel Calculation Mode** | Keep set to `Automatic` | Ensures `TODAY()` and new rows refresh instantly |

</details>

---

## About Theseus Workshop

I build **plug-and-play Excel decision toolkits** for practical financial and business problems that have too many moving parts for mental math—without forcing you to learn complex accounting software or pay monthly subscriptions.

Every workbook starts from one simple principle: **put messy numbers into a clean timeline so you can make the next decision with confidence.**

👉 **Explore all 25+ ready-to-use Excel templates:** [**Visit Theseus Workshop**](https://theseusworkshop.com?utm_source=github&utm_medium=GitHub%20README_About&utm_content=family-fund-interest-reconciliation)

## More Ready-to-Use Business & Personal Decision Toolkits

### Personal Finance, Cash Flow & Private Capital
- **[Personal-Business-Dual-Track-Budget-Manager](https://github.com/HyVoid/Personal-Business-Dual-Track-Budget-Manager)** — Where are personal and business finances getting mixed up?
- **[investment-pool-nav-excel-template](https://github.com/HyVoid/investment-pool-nav-excel-template)** — What is each investor or family participant owed based on entry timing and current NAV?
- **[rolling-cashflow-forecast](https://github.com/HyVoid/rolling-cashflow-forecast)** — Why is cash always tight, and when will liquidity dip next?
- **[3-statement-financial-model-excel](https://github.com/HyVoid/3-statement-financial-model-excel)** — How do operating and financing choices flow through your integrated P&L, Balance Sheet, and Cash Flow?
- **[saas-finance-mrr-burn-rate-excel](https://github.com/HyVoid/saas-finance-mrr-burn-rate-excel)** — Can you afford this month's hiring and marketing without burning through runway?
- **[startup-financial-model-excel](https://github.com/HyVoid/startup-financial-model-excel)** — Will growth run out of cash before customer cohorts pay back?

### Real Estate, Property & Construction
- **[real-estate-development-feasibility-excel](https://github.com/HyVoid/real-estate-development-feasibility-excel)** *(Free / $0+)* — At what maximum land price does a residential subdivision or townhouse build become a bankable investment?
- **[Real-Estate-Valuation-all-in-one-calculator](https://github.com/HyVoid/Real-Estate-Valuation-all-in-one-calculator)** — Evaluate rentals, fix-and-flips, BRRRR, Airbnbs, and builds with a 60-month cash-shortfall radar.
- **[Multifamily-Value-Add-Acquisition-Model](https://github.com/HyVoid/Multifamily-Value-Add-Acquisition-Model)** — Does a 5+ unit apartment acquisition still build equity after unit-by-unit rent roll rollovers and LTV/DSCR/Debt Yield loan caps?
- **[RTL_Loan_Sizer_Pricer](https://github.com/HyVoid/RTL_Loan_Sizer_Pricer)** — What bridge or fix-and-flip loan structure works under different borrower and collateral assumptions?
- **[construction-job-costing-excel-template](https://github.com/HyVoid/construction-job-costing-excel-template)** — Which contractor projects and clients are actually profitable after real site costs?
- **[uk-residential-costing-software](https://github.com/HyVoid/uk-residential-costing-software)** — Will a UK residential build hit target margin once trade rates, waste factors, and site logistics shift?

### E-Commerce, Retail & Marketplace Profitability
- **[ecommerce-profit-calculator-excel](https://github.com/HyVoid/ecommerce-profit-calculator-excel)** — Which orders actually make money after shipping, payment fees, and marketplace commissions?
- **[shopify-cash-flow-forecast-excel-toolkit](https://github.com/HyVoid/shopify-cash-flow-forecast-excel-toolkit)** — Which inventory and ad commitments will trigger a cash crunch in the next 12 weeks?
- **[shopify-pnl-reconciliation-excel](https://github.com/HyVoid/shopify-pnl-reconciliation-excel)** — Is each Shopify store genuinely profitable once SKU COGS, bank charges, and shared OPEX are reconciled?
- **[amazon-wbr-sqp-analytics-template](https://github.com/HyVoid/amazon-wbr-sqp-analytics-template)** — Which products and keywords actually drove this week's Amazon performance changes?
- **[landed-cost-calculator-retail-deduction-excel](https://github.com/HyVoid/landed-cost-calculator-retail-deduction-excel)** — What is true net SKU margin after real freight, duties, and retailer deductions?

### Pricing, Manufacturing & Cost Allocation
- **[b2b-pricing-landed-cost-excel-model](https://github.com/HyVoid/b2b-pricing-landed-cost-excel-model)** — Which wholesale prices preserve margin after freight, duties, payment terms, and FX?
- **[food-manufacturing-cost-calculator-excel](https://github.com/HyVoid/food-manufacturing-cost-calculator-excel)** — Which SKUs are profitable after factory labor, utilities, overhead, and ingredients?
- **[custom-label-pricing-calculator](https://github.com/HyVoid/custom-label-pricing-calculator)** — What should you quote at each quantity tier to stay competitive and profitable?
- **[Revenue-Management-Decision-Engine](https://github.com/HyVoid/Revenue-Management-Decision-Engine)** — Has enough real demand changed to justify a price adjustment?
- **[multi-entity-expense-allocation](https://github.com/HyVoid/multi-entity-expense-allocation)** — Are shared supplier invoices allocated fairly across entities and operating assets?
- **[assisted-living-cost-allocation-excel](https://github.com/HyVoid/assisted-living-cost-allocation-excel)** — How much building margin is real versus distorted by corporate cost allocation?

### Logistics, Cross-Border Trade & Service Operations
- **[Multi-Currency-Trade-Financial-Analyzer](https://github.com/HyVoid/Multi-Currency-Trade-Financial-Analyzer)** — Which cross-border trade flows remain profitable after currency shifts?
- **[freight-forwarder-job-costing-excel](https://github.com/HyVoid/freight-forwarder-job-costing-excel)** — Which freight bookings actually turn a profit across mixed currencies, fees, and container costs?
- **[cross-entity-logistics-console](https://github.com/HyVoid/cross-entity-logistics-console)** — Which containers and clients are profitable across customs and fleet operations?
- **[Flora-Pastry-Coffee-Shop-Operating-Control-System](https://github.com/HyVoid/Flora-Pastry-Coffee-Shop-Operating-Control-System)** — Is a cafe or bakery truly profitable after recipe costs, labor, and daily operating expenses?
- **[travel-agency-accounting-excel-template](https://github.com/HyVoid/travel-agency-accounting-excel-template)** — Which tour bookings generate net profit and positive cash flow across currencies?

---

## Questions, Feedback & Product Updates

This repository supports **Family Loan & Fund Flow Reconciliation Toolkit**. Use the channels below to keep reproducible technical issues separate from usage questions and workflow ideas:

- **Questions & workflow fit:** [Ask about transaction direction, day-count basis, or rate schedules in Community Q&A](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/questions)
- **Ideas & improvements:** [Suggest new reconciliation features or templates](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/ideas)
- **Product updates:** [Follow maintenance notes & new releases](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/product-updates)
- **Report a technical bug:** [Open a bug report](https://github.com/HyVoid/family-loan-tracker-excel/issues/new?template=bug-report.yml) with your Excel version, affected sheet, and synthetic example steps.

### Privacy & Safe Examples

For your privacy, **never post real family names, bank details, account numbers, CSV exports, loan contracts, addresses, or identifiable financial data** in public GitHub Issues or Discussions. Always use fictional dates and synthetic example amounts.

For the free browser demo, do not enter sensitive personal financial records unless you have independently verified its current privacy and data-handling behavior—for real private records, use the **offline `.xlsx` workbook** saved locally on your own device.

## License

This project is released under the **Apache License 2.0**.

See the repository `LICENSE` file for the complete terms and conditions.
