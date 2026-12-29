# Family Loan & Fund Flow Reconciliation Toolkit: Running Balance & Interest Calculator Excel Template

<img width="1920" height="790" alt="Family Loan Tracker & Running Balance Interest Calculator Excel Preview" src="https://github.com/user-attachments/assets/b1fcefc9-08d3-467c-b57f-d3ce84c85dc4" />

[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](#license)
![Format](https://img.shields.io/badge/Format-Browser%20Trial%20%2B%20Excel%20.XLSX-2ea44f.svg)
![Tool Type](https://img.shields.io/badge/Tool-Loan%20%26%20Interest%20Reconciliation-8b5cf6.svg)
![Automation](https://img.shields.io/badge/Formulas-Auto--Sorting%20%7C%20No%20Macros-brightgreen.svg)

**Family Loan & Fund Flow Reconciliation Toolkit** is an offline **private loan tracker and running-balance interest calculator Excel workbook (`.xlsx`)** built for families, co-investors, estate executors, and private lenders reconciling multi-year, two-way cash transfers.

Paste historical advances and partial repayments—even completely out of chronological order—to automatically sort every transfer, reconstruct the exact **daily running principal balance**, match **changing historical interest rates** (such as annual IRS AFR or custom agreed family rates), and separate **Net Outstanding Principal** from **Accrued Interest** up to today—with zero VBA macros and zero manual formula dragging.

- **Try the workflow:** [Open the Interactive Browser Trial](https://hyvoid.github.io/family-loan-tracker-excel/). Explore a representative reconciliation workflow with sample numbers in your browser. This trial demonstrates how two-way transfers and variable rates affect the balance; it does not include the full dynamic-array engine, local file storage, or ongoing ledger servicing of the Excel workbook.
- **Use the full offline workbook:** [Get the Full Offline Excel Workbook (.XLSX)](https://theseusworkshop.com/l/auauhp?utm_source=github&utm_medium=GitHub%20README&utm_campaign=readme%20new%20launch&utm_content=family-fund-interest-reconciliation). Keep real family, estate, or co-investor records 100% private on your own computer with full copy-paste CSV support and automatic roll-forward to `TODAY()`. *(One-time purchase, no subscription, backed by a 30-day money-back guarantee.)*

---

## Browser Demo vs. Full Offline Excel Workbook at a Glance

This toolkit is delivered as one complete offline Excel workbook (`.xlsx`), paired with an interactive browser trial on GitHub Pages. Use the **Browser Demo** to walk through the reconciliation logic with sample figures, and use the **Full Offline Excel Workbook** when you are ready to enter real financial records, customize historical rate schedules, and maintain a permanent private ledger.

| Capability / Component | Browser Demo (GitHub Pages Trial) | Full Offline Excel Workbook (`.xlsx`) |
| :--- | :--- | :--- |
| **Best For** | Exploring how running-balance interest reconciliation works | Reconciling real multi-year loans and servicing ongoing repayments |
| **Privacy & Offline Storage** | Browser session only (use sample numbers only; no local ledger file) | **100% offline local file** saved privately on your own device |
| **Save & Reuse Ongoing Records** | Session-only demonstration | **Permanent workbook** — save, duplicate per loan, and reuse anytime |
| **Two-Way Transfer Ledger (`02_Transactions`)** | Representative sample entry flow | **Full copy-paste ready ledger** supporting bulk bank CSV pastes |
| **Out-of-Order Auto-Sorting Engine (`03_CalcEngine`)** | Simplified web demonstration | **Full dynamic-array engine** (`SORTBY`, `SCAN`, `MAP`, `LET`, `LAMBDA`) |
| **Historical Variable Rate Schedule (`01_Parameters`)** | Sample rate preview | **Fully editable effective-date rate table** (e.g., IRS AFR or custom rates) |
| **Ongoing Servicing & Auto-Roll to `TODAY()`** | — | **Included** — append new repayments and roll open balances automatically |
| **Audit Trail & Executive Breakdown (`04_Summary`)** | Basic demonstration view | **Complete 5-sheet workbook** with chronological audit trail and summary |
| **Access & Commercial Terms** | Free browser trial (no signup required) | **One-time purchase** (no SaaS) + **30-day money-back guarantee** |

> **Get started:** Preview the core calculation flow in the **[Interactive Browser Trial](https://hyvoid.github.io/family-loan-tracker-excel/)**, or obtain the complete 5-sheet workbook on the **[Theseus Workshop Product Page](https://theseusworkshop.com/l/auauhp?utm_source=github&utm_medium=GitHub%20README&utm_campaign=readme%20new%20launch&utm_content=family-fund-interest-reconciliation)**.

---

## What It Helps You Track

Informal family loans and co-investor cash movements rarely stay simple. This workbook turns scattered bank exports, payment app logs, and multi-year transfers into a structured, verifiable balance statement.

| User Question / Problem | What the Workbook Handles | Result or Decision Supported |
| :--- | :--- | :--- |
| **How much was lent vs. repaid across years of mixed transfers?** | Standardized cash-flow direction rules (`01_Parameters`) convert Advance and Repayment labels into signed movements automatically. | Eliminates `+`/`-` sign errors and establishes a clean, verifiable net principal figure. |
| **What if bank statements and Venmo logs are pasted out of order?** | Dynamic chronological sorting (`SORTBY`) orders every raw transaction by date before any balance or interest math runs. | Lets you paste multi-bank exports directly without manual sorting or broken rows. |
| **How do I calculate fair interest when balances changed over time?** | Rebuilds the daily running principal (`SCAN`) after each transfer and computes exact elapsed days per interval. | Produces a time-weighted interest figure that reflects what was actually owed each day. |
| **What if the agreed rate or IRS AFR changed across the years?** | Matches every transfer interval against an editable effective-date interest rate table using `XLOOKUP(..., -1)`. | Applies the exact historical rate active during each period without splitting sheets. |
| **How do I explain a lump-sum payoff figure to family or partners?** | Separates **Net Outstanding Principal**, **Cumulative Accrued Interest**, and **Total Current Balance** in `04_Summary` and `03_CalcEngine`. | Gives every family member, executor, or co-investor a transparent, line-by-line audit trail. |
| **How do I keep the balance accurate as new partial payments arrive?** | Self-extending dynamic arrays automatically include newly appended rows and extend the final open interval to `TODAY()`. | Turns a one-time historical cleanup into an ongoing loan servicing ledger with zero formula dragging. |

*(Note: The Browser Demo lets you preview the core running-balance and interest logic on sample transfers; full multi-year CSV pasting, custom effective-date rate tables, local offline storage, and ongoing `TODAY()` servicing are provided in the offline `.xlsx` workbook.)*

---

## Quick Start Workflow

Move from scattered bank records to a clean, auditable loan settlement in four steps:

1. **Configure Agreement Rules (`01_Parameters`):** Set your currency symbol, day-count basis (e.g., `365` or `360`), Advance/Repayment direction labels, and enter either a fixed rate or your historical effective-date interest rate schedule.
2. **Paste Raw Transfers (`02_Transactions`):** Copy-paste Transaction ID, Date, Direction, Amount, and Memo straight from bank statements or payment logs—even if dates from multiple accounts are mixed out of order.
3. **Review the Reconstructed Timeline (`03_CalcEngine`):** The dynamic-array engine automatically sorts every date chronologically, recalculates running principal after every event, matches the active historical rate, and computes interval interest through today.
4. **Share the Settlement Summary (`04_Summary`):** Review **Net Outstanding Principal**, **Accrued Interest**, and **Current Total Outstanding** in one executive view—and simply append future repayments at the bottom of `02_Transactions` whenever they occur.

> **Browser Trial vs. Excel Workbook Workflow:** You can test a simplified version of **Steps 1–3** with synthetic sample numbers in the **[Interactive Browser Trial](https://hyvoid.github.io/family-loan-tracker-excel/)** to see how transfer timing and rate changes affect accrued interest. Complete **Steps 1–4** in the **Full Offline Excel Workbook (`.xlsx`)** for real private records, custom historical rate schedules, full audit trails, and ongoing monthly servicing.

---

## The Business Logic & Methodology

### The Logic Behind Inter-Family Loan Reconciliation (and 3 Costly Blind Spots)

> **Core reconciliation principle:** In an informal two-way loan, fair interest is determined by **time-weighted running principal across each exact holding period**—not by the final net balance remaining at the end.

Informal loans—such as parents helping with a home down payment or siblings co-funding a renovation—rarely begin inside accounting software. Money moves back and forth for years until everyone asks: *"What is actually owed today, and how much fair interest accrued along the way?"*

Consider an illustrative four-transfer example:
- **Jan 2020:** Advance `$20,000` → Running principal: **`$20,000`**
- **Sep 2020:** Advance `$10,000` → Running principal: **`$30,000`**
- **Jun 2021:** Repay `$8,000` → Running principal: **`$22,000`**
- **Mar 2022:** Repay `$5,000` → Running principal: **`$17,000`** (accruing forward to `TODAY()`)

When people try to reconcile a timeline like this with basic spreadsheet math, three recurring blind spots distort the result:

1. **The Net-Sum Illusion**
   - **What happens in practice:** Someone runs `=SUM()` on all transfers, sees `$17,000` remaining, and either ignores interest altogether or applies an interest rate only to the final `$17,000`.
   - **Why it fails:** Subtracting repayments from advances gives net principal, but erases the time dimension—ignoring the months or years when `$30,000` was outstanding before partial repayments arrived.
   - **The consequence:** The lender is systematically undercompensated for higher historical balances, or parties argue over arbitrary "round-number" estimates.
   - **How this workbook addresses it:** `03_CalcEngine` uses `SCAN()` to rebuild the exact running principal after every chronologically sorted transfer so every dollar is weighted by the days it was actually outstanding.

2. **The Static-Rate Shortcut**
   - **What happens in practice:** A single interest rate (such as today's rate or the original rate from year one) is applied across a 4- to 10-year loan history.
   - **Why it fails:** Benchmark rates—such as IRS Applicable Federal Rates (AFR) or family-agreed adjustment milestones—change over time.
   - **The consequence:** Either the borrower overpays during low-rate years or the lender loses fair return during higher-rate periods, creating friction during estate or payoff reviews.
   - **How this workbook addresses it:** `01_Parameters` holds an ordered effective-date rate table, and `03_CalcEngine` uses `XLOOKUP(..., -1)` to pull the exact rate active on each interval's date.

3. **The Flat Date-to-Date Approximation**
   - **What happens in practice:** Users calculate rough annual or start-to-end simple interest across a static calendar period, or forget to update the final open balance past the last recorded payment date.
   - **Why it fails:** Real cash flows happen on irregular dates, and an unpaid balance continues accruing daily interest between the last repayment and today's payoff date.
   - **The consequence:** Payoff statements become outdated the week after they are prepared, requiring repeated manual recalculations whenever someone asks for an updated payoff figure.
   - **How this workbook addresses it:** The engine calculates exact elapsed calendar days between every consecutive transfer date and automatically rolls the final open interval forward to `TODAY()` using the selected `365` or `360` day-count basis.

---

### Why Understanding Running-Balance Interest Is Easy — But Applying It Yourself Breaks Down

The formula `Principal × Rate × (Days / Day Basis)` looks simple on paper. In a live multi-year spreadsheet, however, six interacting variables must stay synchronized every time a forgotten receipt is found or a new payment arrives:

| Interacting Factor | What Goes Wrong in a DIY Spreadsheet / Manual Process | How This Workbook Handles It |
| :--- | :--- | :--- |
| **Out-of-order multi-bank records** | Inserting an older forgotten transfer in the middle of a manual sheet breaks running-balance cell references (`=C14+B15`) or forces manual re-sorting. | `SORTBY` + `HSTACK` automatically sort raw inputs chronologically in `03_CalcEngine` without touching your source log. |
| **Two-way sign conventions** | Manually typing positive and negative numbers makes it easy to flip a repayment into an advance (doubling the error). | `02_Transactions` keeps all amounts positive and converts explicit Advance/Repayment labels into signed movements via `01_Parameters`. |
| **Running principal recomputation** | Dragged cumulative-sum formulas quietly stop short when new rows are added or break with `#REF!` after deletions. | `SCAN()` spills the entire running principal column dynamically from one formula with zero dragging. |
| **Historical rate transitions** | Hardcoding rates into individual rows makes updating or auditing an IRS AFR schedule error-prone and tedious. | Centralized effective-date rate table in `01_Parameters` matched dynamically per interval via `XLOOKUP(..., -1)`. |
| **Open-ended final accrual interval** | Users frequently forget to add a "Today" row, freezing accrued interest at the date of the last transaction. | The interval-days `MAP()` formula automatically detects the final row and computes `TODAY() - Last_Date`. |
| **Principal vs. interest visibility** | Mixing principal and accrued interest into one manual running total makes it hard to verify what is original capital vs. interest. | `03_CalcEngine` and `04_Summary` track running principal and cumulative accrued interest in separate, transparent columns. |

---

### Everyday DIY Spreadsheets vs. This Workbook

| Real-World Challenge | Common DIY / Manual Approach | How This Workbook Handles It |
| :--- | :--- | :--- |
| **Importing years of messy bank transfers** | Manually combining CSVs, sorting rows by hand, and double-checking signs across dozens of lines. | Paste raw transfers into `02_Transactions` in any order; `03_CalcEngine` auto-sorts and signs them automatically. |
| **Updating the ledger after a new repayment** | Inserting rows, dragging down 5–6 formula columns, and updating the payoff cutoff date manually. | Append one row at the bottom of `02_Transactions`; dynamic arrays expand and roll forward to `TODAY()` automatically. |
| **Auditing historical rate changes** | Inspecting individual cell formulas to see which interest rate was typed into each year. | One visible effective-date table in `01_Parameters` drives every historical rate lookup across the timeline. |
| **Sharing a payoff number with family or co-investors** | Sending a dense homemade sheet where others struggle to verify how the final figure was calculated. | `04_Summary` presents a clean executive split of Principal, Accrued Interest, and Total Outstanding backed by a chronological audit sheet. |

---

## Real-World Users & Supported Scenarios

This toolkit is built for everyday individuals and small operators who need a **fair, transparent reconciliation ledger** without adopting complex accounting software:

- **Parents & Adult Children ("Bank of Mom & Dad"):** Track home down-payment assistance, tuition loans, or family bridge loans with clear, verifiable terms that help protect family relationships.
- **Siblings, Friends & Real Estate Co-Investors (JV Partners):** Reconcile informal capital contributions, renovation advances, and partial repayments on a shared rental, flip, or land purchase.
- **Estate Executors & Family Trustees:** Reconstruct years of historical inter-family transfers and produce a traceable balance schedule to support estate or trust settlement discussions.
- **Small Business Owners & Family Offices:** Track informal shareholder advances, owner draws, and inter-entity cash movements without configuring an ERP system.
- **Private / Peer-to-Peer (P2P) Lenders:** Maintain a clean running-balance ledger for flexible, irregular partial repayments without fragile dragged formulas.

### Scope Boundaries & Honest Limitations

- **Simple time-weighted interval interest:** Out of the box, the engine tracks running principal and cumulative simple interval interest (`Principal × Rate × Days / Day Basis`) separately so principal and accrued interest remain clearly isolated. It is not a commercial loan amortization tool with automated compounding capitalization, escrow accounts, or late-fee penalty tiers.
- **Decision support, not professional advice:** This toolkit provides transparent mathematical reconciliation and record-keeping support. It does not replace a Certified Public Accountant (CPA), tax advisor, estate attorney, or formal written loan agreement.

---

## Technical Details

<details>
<summary><strong>Click to expand: 5-Sheet Architecture, Browser Trial Technical Scope, Dynamic-Array Formulas & Validation Rules</strong></summary>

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

### Browser Trial vs. Full Workbook Technical Scope

- **Browser Demo (GitHub Pages):** A lightweight, client-side web trial designed solely to let visitors explore the concept of two-way running-balance reconciliation using sample figures. It does not store persistent offline `.xlsx` ledgers, replicate the full 5-sheet dynamic-array Excel architecture, or replace the workbook for real record-keeping.
- **Full Offline Excel Workbook (`.xlsx`):** Built natively in Excel with **zero VBA macros** using modern dynamic-array functions (`LET`, `LAMBDA`, `SCAN`, `MAP`, `SORTBY`, `HSTACK`, `FILTER`, `XLOOKUP`). **Microsoft 365** (or Excel 2024+) is recommended for full native dynamic-array compatibility.

### Core Dynamic-Array Formula Reference (Zero VBA / No Macros)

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

## Questions, Feedback & Ongoing Product Updates

This product is maintained and improved through practical use and user feedback. If you use **Family Loan & Fund Flow Reconciliation Toolkit**, you can ask questions, suggest improvements, report technical issues, or follow product updates through the links below:

- **Questions & workflow fit:** [Ask about transaction directions, day-count basis, or rate schedules](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/questions)
- **Ideas & improvements:** [Suggest new reconciliation features or enhancements](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/ideas)
- **Report a bug or issue:** [Open the product bug-report form](https://github.com/HyVoid/family-loan-tracker-excel/issues/new?template=bug-report.yml) *(include your Excel version, affected sheet, and synthetic reproduction steps)*
- **Product updates & changelog:** [Follow maintenance notes and new releases](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/product-updates)

_Privacy reminder: Share anonymized or synthetic sample data only. Never post real family names, bank details, account numbers, CSV exports, loan contracts, addresses, or identifiable financial records in public GitHub Issues or Discussions. For the browser trial, avoid entering sensitive personal records—use the offline `.xlsx` workbook saved locally on your device for real private finances._

---

## About Theseus Workshop

**Practical Tools for Clearer Business Decisions.**

Theseus Workshop turns recurring operational and industry logic into editable, unlocked Excel workbooks and operational guides. We build focused spreadsheet systems for teams and independent operators who need traceable calculations in familiar tools.

- **Get this workbook:** [View Family Loan & Interest Tracker in the Workshop](https://theseusworkshop.com/l/auauhp?utm_source=github&utm_medium=GitHub%20README&utm_campaign=readme%20new%20launch&utm_content=family-fund-interest-reconciliation)
- **Explore all nine domains on GitHub:** [Business Decision Toolbox](https://github.com/HyVoid/business-decision-toolbox)
- **Publisher standards and background:** [About Theseus Workshop](https://github.com/HyVoid/HyVoid)

### Companion Tools

If your family loan or co-investor capital connects to broader personal cash flow, shared investment pools, or real estate projects, these adjacent toolkits cover the next stage of the workflow:

- **[Personal-Business-Dual-Track-Budget-Manager](https://github.com/HyVoid/Personal-Business-Dual-Track-Budget-Manager)** — Untangle mixed personal and business cash flows cleanly before reconciling owner or family transfers.
- **[investment-pool-nav-excel-template](https://github.com/HyVoid/investment-pool-nav-excel-template)** — Track what each family participant or co-investor is owed when capital enters or exits a shared pool at different times based on NAV.
- **[rolling-cashflow-forecast](https://github.com/HyVoid/rolling-cashflow-forecast)** — Forecast upcoming cash tightness so you can plan when loan advances or repayments are sustainable.
- **[real-estate-development-feasibility-excel](https://github.com/HyVoid/real-estate-development-feasibility-excel)** *(Free / $0+)* — Screen land or small residential build deals before committing family or co-investor capital.
- **[Real-Estate-Valuation](https://github.com/HyVoid/Real-Estate-Valuation)** — Evaluate shared rentals, fix-and-flips, BRRRR deals, or short-term rentals funded with family or partner loans.

---

## License

The public documentation, examples, and browser trial source files in this GitHub repository are released under the **Apache License 2.0** (see the repository `LICENSE` file for complete terms).

The separately purchased **Full Offline Excel Workbook (`.xlsx`)** obtained via the Theseus Workshop product page is governed by its own purchase and usage terms rather than the repository's Apache 2.0 source license.

---

## Keep Thinking with Theseus Workshop

Every repository in Theseus Workshop documents the logic behind a recurring operational decision. Pick up where it helps most:

1. **Put this method to work:** [View Family Loan & Interest Tracker in the Workshop](https://theseusworkshop.com/l/auauhp?utm_source=github&utm_medium=GitHub%20README&utm_campaign=readme%20new%20launch&utm_content=family-fund-interest-reconciliation) to inspect workbook previews and download the editable Excel workbook.
2. **Read the logic behind the numbers:** [Explore the Journal](https://blog.theseusworkshop.com/) for operational guides on calculation rules, assumptions, and decision trade-offs.
3. **Look through other operational domains:** [Browse the Workshop](https://theseusworkshop.com/) to inspect editable workbooks and free starter sheets across nine domains. Buying is optional.
4. **Follow for the long term:** [Subscribe by email](https://theseusworkshop.com/subscribe) or follow the [RSS feed](https://blog.theseusworkshop.com/feed.xml) for quiet notes on new operational guides, free starter sheets, and domain workbooks.

---

**Theseus Workshop**  
*Stay Curious. Choose Thoughtfully. Deliver Reliably.*

Build the judgment everyday work rarely teaches.  
**Keep thinking with Theseus Workshop.**
