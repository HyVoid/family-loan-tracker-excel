[ 🌐 عربي ](README.ar.md) | [ 🇩🇪 Deutsch ](README.de.md) | [ 🇫🇷 Français ](README.fr.md) | [ 🇳🇱 Nederlands ](README.nl.md) | [ 🇪🇸 Español ](README.sp.md) | [ 🇬🇧 English ](README.md)

# Toolkit für Familienkredit- & Geldfluss-Abstimmung: Excel-Vorlage mit laufendem Saldo und Zinsrechner

<img width="1920" height="790" alt="Family Loan Tracker & Running Balance Interest Calculator Excel Preview" src="https://github.com/user-attachments/assets/b1fcefc9-08d3-467c-b57f-d3ce84c85dc4" />

[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](#license)
![Platform](https://img.shields.io/badge/Platform-Free%20Web%20App%20%2B%20Excel%20.XLSX-2ea44f.svg)
![Tool Type](https://img.shields.io/badge/Tool-Loan%20%26%20Interest%20Reconciliation-8b5cf6.svg)
![Automation](https://img.shields.io/badge/Formulas-Auto--Sorting%20%7C%20No%20Macros-brightgreen.svg)

> **Schluss mit jahrelangen Streitereien über unübersichtliche Banküberweisungen, WhatsApp-Screenshots und Mutmaßungen.**
>
> Das **Family Loan & Fund Flow Reconciliation Toolkit** ist eine Plug-and-Play-**Excel-Vorlage für private Kreditverfolgung und Zinsberechnung**, gekoppelt mit einer **kostenlosen Browser-Demo**. Fügen Sie jahrelange zweiseitige Überweisungen ein – auch völlig durcheinander –, und das Tool sortiert jede Zahlung automatisch, rekonstruiert den exakten **täglichen laufenden Kapitalsaldo**, gleicht **historisch veränderliche Zinssätze** ab (etwa IRS AFR oder individuelle Familienzinssätze) und erzeugt bis heute einen fairen, transparenten **Kapital-vs.-Zinsen**-Saldo.

### Kostenlos im Browser testen — oder Ihre privaten Unterlagen für immer offline behalten

Testen Sie die Abstimmungslogik sofort mit synthetischen Zahlen in Ihrem Browser, sehen Sie sich das Layout in Google Sheets an oder sichern Sie sich die vollständige **100% offline laufende Excel-Arbeitsmappe** per **Einmalkauf** (keine Abos, mit **30-tägiger Geld-zurück-Garantie ohne Wenn und Aber**):

- 🌐 **[Kostenlose Web-App für den Familienkredit-Tracker im Browser starten](https://hyvoid.github.io/family-loan-tracker-excel/)**
  Keine Registrierung, keine Installation. Testen Sie direkt im Browser, wie zweiseitige Vorschüsse, Teilrückzahlungen und variable Zinssätze funktionieren.
- 📥 **[Offline-Excel-Vorlage für die Kreditabstimmung (.XLSX) holen — Einmalkauf](https://theseusworkshop.com/l/auauhp?utm_source=github&utm_medium=GitHub%20README&utm_campaign=readme%20new%20launch&utm_content=family-fund-interest-reconciliation)**
  Behalten Sie sensible Familien-, Nachlass- oder Co-Investor-Finanzdaten **100% privat auf Ihrem eigenen Rechner**, pflegen Sie laufende monatliche Rückzahlungen in Sekunden ein und erzeugen Sie saubere Prüfpfade. *30-tägige Geld-zurück-Garantie.*
- 👀 **[Das 5-Blatt-Tabellenlayout auf Google Sheets ansehen](https://docs.google.com/spreadsheets/d/1RSSBntal8NpCcZ7kQkvuOOjyZfdIQcxt/edit?usp=sharing&ouid=108770714531989318327&rtpof=true&sd=true)**
  Sehen Sie sich vor dem Kauf jedes Arbeitsblatt, die Parametereinrichtung und die Ausgabenzusammenfassung an. *(Hinweis: Die Google-Sheets-Vorschau zeigt gelegentlich `#NAME?`-Kompatibilitätswarnungen, die in Microsoft Excel nicht auftreten.)*

> 💡 *Planen Sie mit Familien- oder Co-Investor-Kapital ein Grundstück zu kaufen oder ein kleines Reihenhausprojekt zu bauen? Prüfen Sie das Deal zuerst mit unserem **[kostenlosen ($0+) Screening-Tool für Immobilienentwicklungsprojekte](https://github.com/HyVoid/real-estate-development-feasibility-excel)** und erfassen Sie dann hier jeden Partner- oder Familienbeitrag sauber.*

---

## Kostenlose Browser-Demo vs. vollständige Offline-Excel-Arbeitsmappe

Private und familiäre Finanzen sind sensibel. Testen Sie mit der Browser-Demo die Rechenlogik mit Beispielzahlen und steigen Sie auf die Offline-`.xlsx`-Datei um, sobald Sie echte Einträge erfassen und ein dauerhaftes, privates Konto führen möchten:

| Funktion | Kostenlose Browser-Demo | Vollständige Offline-Excel-Arbeitsmappe (.XLSX) |
| :--- | :--- | :--- |
| **Laufende Saldo- & Zinslogik testen** | Enthalten (sofort) | Enthalten (Copy-Paste-CSV bereit) |
| **100% private lokale Speicherung (kein Cloud-Upload)** | Nur Browsersitzung | **Privat auf Ihrem eigenen Gerät gespeichert** |
| **Automatisches Sortieren durcheinander geratener Banküberweisungen** | Kurze Demo | **Vollständig dynamische Engine (`SORTBY` + `SCAN`)** |
| **Historischer variabler Zinsplan (z. B. IRS AFR)** | Beispieleinrichtung | **Vollständig bearbeitbare Geltungsdatum-Zinstabelle** |
| **Dauerhafte monatliche Rückzahlungsbetreuung** | Nur Sitzung | **Neue Zeilen anhängen & automatisch bis `TODAY()` weiterrollen** |
| **Teilbarer Prüfpfad (Kapital vs. Zinsen)** | Einfache Ansicht | **Sauberes `04_Summary` & vollständiger chronologischer Prüflauf** |
| **Preis & Garantie** | 100% kostenlos | **Einmalzahlung (kein SaaS) + 30-tägige Geld-zurück-Garantie** |

---

## 6 chaotische Familien- & Co-Investor-Kreditprobleme, automatisch gelöst

Ob Sie eine von den Eltern finanzierte Immobilienanzahlung verfolgen, einen Nachlass abstimmen oder informelle Finanzierungen zwischen Geschwistern bei einem Immobiliendeal aufteilen – dieses Tabellenwerk verwandelt verstreute Aufzeichnungen in klare, faire Zahlen:

| Häufiges Problem (ohne dieses Tool) | Automatisierte Abstimmungslösung (in der Arbeitsmappe) |
| :--- | :--- |
| **Verlorener Überblick über geliehenes vs. zurückgezahltes Geld** | **Standardisierte Cashflow-Richtungen:** Trennt sauber Vorschüsse (Abflüsse) von Teilrückzahlungen (Zuflüssen), damit Sie nie versehentlich ein `+`- oder `-`-Vorzeichen drehen. |
| **Bankauszüge in falscher Reihenfolge eingefügt** | **Müheloses automatisches Sortieren:** Fügen Sie Rohdaten aus mehreren Bank-CSVs in beliebiger Reihenfolge ein – die Engine sortiert die gesamte Zeitlinie vor der Berechnung automatisch chronologisch. |
| **Unfaire Pauschalverzinsung bei wechselnden Salden** | **Exakte Intervallzinsberechnung:** Berechnet die Zinsen taggenau auf den tatsächlichen laufenden Saldo zwischen jeder einzelnen Überweisung – nicht auf eine Schätzung zum Jahresende. |
| **Zinssätze haben sich über die Jahre geändert** | **Geltungsdatum-Zinszuordnung:** Ordnen Sie veränderliche Marktzinssätze (etwa jährliche IRS AFR oder individuell vereinbarte Sätze) exakten Daten zu – jede Periode zieht automatisch ihren passenden Satz. |
| **Schwer erklärbare Pauschalabgeltungszahlen** | **Transparente Kapital-vs.-Zinsen-Aufteilung:** Trennt das Restkapital von den aufgelaufenen Zinsen, damit jedes Familienmitglied oder jeder Co-Investor die Rechnung Zeile für Zeile nachprüfen kann. |
| **Monatliches manuelles Formelziehen** | **Selbst erweiternd bis heute:** Hängen Sie unten im Register eine neue Rückzahlung an, und die Dynamic-Array-Engine rollt die aufgelaufenen Zinsen automatisch bis `TODAY()` weiter. |

---

## Warum ein einfacher `SUM()` Familienstreit beginnt (und wie das hier ihn behebt)

Informelle Finanzierungsvereinbarungen – etwa Eltern, die bei der Immobilienanzahlung helfen, oder Geschwister, die gemeinsam eine Renovierung finanzieren – beginnen fast nie mit Banksoftware. Das Geld bewegt sich jahrelang hin und her, über Girokonten, Venmo und E-Mails.

Schließlich stellt jeder die schwerste Frage:
> **„Was ist heute tatsächlich geschuldet – und wie viele faire Zinsen sind aufgelaufen, während die Salden über die Jahre auf und ab gingen?"**

Ein einfaches `=SUM()` liefert Ihnen das Netto-Kapital, ignoriert aber die **Zeit**. Betrachten Sie nur vier Überweisungen:
- **Jan 2020:** Vorschuss `$20,000` -> Laufender Saldo: **`$20,000`**
- **Sep 2020:** Vorschuss `$10,000` -> Laufender Saldo: **`$30,000`**
- **Jun 2021:** Rückzahlung `$8,000` -> Laufender Saldo: **`$22,000`**
- **Mär 2022:** Rückzahlung `$5,000` -> Laufender Saldo: **`$17,000`** (läuft bis `TODAY()` weiter auf)

Zinsen auf die letzten `$17,000` zu erheben, unterschätzt die Jahre, in denen `$30,000` ausstehend waren; ein flacher Schätzsatz rechnet bereits geleistete Rückzahlungen zu hoch an. Diese Arbeitsmappe rekonstruiert jedes einzelne Intervall automatisch, damit die endgültige Abgeltungszahl **mathematisch fair, nachvollziehbar und streitfrei** ist.

---

## Schnellstart: In 4 Schritten von chaotischen Bankunterlagen zur fairen Abgeltung

Kein Bilanzbuchhalter-Diplom nötig. Null VBA-Makros. **Null manuelles Formelziehen.**

1. **Vereinbarungsregeln festlegen (`01_Parameters`):** Wählen Sie Ihr Währungssymbol, die Tagebasis (z. B. `365` oder `360`), die Richtungsbeschriftungen für Überweisungen und erfassen Sie Ihren festen oder historischen Geltungsdatum-Zinsplan.
2. **Rohüberweisungen einfügen (`02_Transactions`):** Kopieren Sie Transaktions-ID, Datum, Richtung (Vorschuss/Rückzahlung), Betrag und Notiz direkt aus Ihren Bankexporten – auch wenn die Daten durcheinander sind.
3. **Die dynamische Engine die Zeitlinie rekonstruieren lassen (`03_CalcEngine`):** Die Arbeitsmappe sortiert automatisch jedes Datum, baut den täglichen laufenden Kapitalsaldo wieder auf, ordnet historische Sätze zu und berechnet für jedes offene Intervall bis heute die exakten Zinsen.
4. **Die saubere Saldoaufschlüsselung teilen (`04_Summary`):** Prüfen Sie **Netto-Ausstehendes Kapital**, **Aufgelaufene Zinsen** und **Aktuelle Gesamtverbindlichkeit** in einer klaren Zusammenfassung – und hängen Sie künftige Rückzahlungen einfach an, sobald sie erfolgen.

👉 **[Offline-Excel-Vorlage für die Familienkredit- & Zinsabstimmung herunterladen (.XLSX) — Einmalkauf mit 30-Tage-Garantie](https://theseusworkshop.com/l/auauhp?utm_source=github&utm_medium=GitHub%20README&utm_campaign=readme%20new%20launch&utm_content=family-fund-interest-reconciliation)**

---

## Für wen dieses Toolkit gebaut ist

Gebaut für ganz normale Menschen und kleine Betreiber, die eine **faire, transparente Aufzeichnung** brauchen, ohne für überfrachtete Buchhaltungssoftware zu zahlen:

- **Eltern & erwachsene Kinder („Bank of Mom & Dad")**: Verfolgen Sie Immobilienanzahlungs-Kredite, Studiengebühren-Hilfe oder familiäre Überbrückungskredite mit klaren, fairen Konditionen, die Familienbeziehungen schützen.
- **Geschwister, Freunde & Immobilien-Co-Investoren (JV-Partner)**: Verfolgen Sie informelle Kapitaleinzahlungen, Reparaturvorschüsse und teilweise Ausschüttungen bei einer gemeinsam vermieteten, geflippten oder bebauten Immobilie.
- **Nachlassvollstrecker & Familientrustees**: Stimmen Sie jahrelange familiäre Überweisungen ab und erzeugen Sie einen sauberen, nachvollziehbaren Saldenplan für Nachlassverfahren oder Erbregelungen.
- **Kleine Unternehmer & Family Offices**: Überwachen Sie informelle Gesellschafterentnahmen, Aktionärsvorschüsse und Geldflüsse zwischen Gesellschaften, ohne ein ERP aufzusetzen.
- **Private / Peer-to-Peer (P2P)-Kreditgeber**: Ersetzen Sie zerbrechliche selbstgebaute Tabellen durch ein automatisiertes laufendes Saldenregister, das bei Teilzahlungen genau bleibt.

> **Ehrlicher Geltungshinweis:** Dieses Toolkit bietet transparente mathematische Abstimmung und Entscheidungsunterstützung. Es ersetzt keinen Wirtschaftsprüfer (CPA), keine formellen Darlehensverträge und keine offizielle Steuer- oder Erbrechtsberatung.

---

## Technische Details & Formelprüfung

<details>
<summary><strong>Aufklappen: 5-Blatt-Architektur, 3 Abstimmungsfallen, Dynamic-Array-Formeln & Validierungsregeln</strong></summary>

### Arbeitsmappen-Architektur (5 verbundene Arbeitsblätter)

| Blatt | Rolle | Eingabe / Ausgabe |
| :--- | :--- | :--- |
| **`00_Instructions`** | Setup-Anleitung in klarem Deutsch, Versionshinweise und Betriebsregeln | Statische Anleitung |
| **`01_Parameters`** | Währung, Richtungsbeschriftungen, Tagebasis, Zinsmethode & Geltungsdatum-Zinstabelle | Benutzereingabe |
| **`02_Transactions`** | Register zweiseitiger historischer Geldbewegungen (Copy-Paste bereit) | Benutzereingabe + signierte Bewegung |
| **`03_CalcEngine`** | Auto-Sortierung, laufendes Kapital, Zinssatz-Zuordnung, Intervalltage & Zinsengine | 100% Dynamic-Array-Formeln |
| **`04_Summary`** | Aktuell offenes Kapital, aufgelaufene Zinsen & Gesamtsaldo als Zusammenfassung | Formelgesteuerte Führungssicht |

Die Daten fließen streng in eine Richtung:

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

### Drei häufige Fallen, die diese Engine beseitigt

1. **Kumulative Netto-Überweisungen als endgültige Antwort behandeln:** Rückzahlungen von Vorschüssen abzuziehen ergibt das Netto-Kapital, ignoriert aber, wie lange höhere Salden unbezahlt blieben. Die Engine nutzt `SCAN()`, um nach jedem Ereignis das laufende Kapital neu aufzubauen.
2. **Einen einzigen Zinssatz über mehrere Jahre anwenden:** Marktzinssätze (z. B. IRS AFR) ändern sich im Laufe der Zeit. Die Engine nutzt `XLOOKUP(..., -1)` gegen einen geordneten Geltungsdatum-Zinsplan, sodass jede Periode den an diesem Datum gültigen Satz anwendet.
3. **Flache Datum-zu-Datum-Zinsen über veränderliche Salden hinweg berechnen:** Statt einen statischen Zeitraum zu schätzen, berechnet die Engine die exakt verstrichenen Tage zwischen aufeinanderfolgenden Überweisungen und verlängert den letzten offenen Saldo automatisch bis `TODAY()`.

---

### Referenz der zentralen Dynamic-Array-Formeln (Null VBA / keine Makros)

> **Excel-Versionshinweis:** Da diese Engine moderne Dynamic-Array-Funktionen (`LET`, `LAMBDA`, `SCAN`, `MAP`, `SORTBY`, `HSTACK`, `FILTER`, `XLOOKUP`) verwendet, um **Automatisierung ganz ohne Formelziehen** zu liefern, wird **Microsoft 365** (oder Excel 2024+) für volle native Kompatibilität empfohlen.

<details>
<summary>Transaktionsrichtung -> standardisierte signierte Bewegung</summary>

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
<summary>Chronologische Auto-Sortierung & laufendes Kapital</summary>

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
<summary>Geltungsdatum-Zinszuordnung, Intervalltage & aufgelaufene Zinsen</summary>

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

### Betriebliche Validierungs- & Fehlerbehebungsregeln

| Feld / Bereich | Regel | Schutz / Verhalten |
| :--- | :--- | :--- |
| **Transaktions-ID & Datum** | Gültige eindeutige ID und Excel-Datumsformat | Sorgt für saubere chronologische Sortierung |
| **Richtungsbeschriftung** | Muss den Vorschuss-/Rückzahlungsbeschriftungen aus `01_Parameters` entsprechen | Exakte Übereinstimmung garantiert das korrekte `+` / `-`-Vorzeichen |
| **Betrag** | Als positive Absolutwerte eingeben | Verhindert versehentliches doppeltes Umdrehen der Vorzeichen |
| **Geltungsdatum-Zinstabelle** | Chronologisch aufsteigend pflegen | Erforderlich für korrektes `XLOOKUP(..., -1)`-Matching |
| **Tagebasis** | Standard `365` oder `360` | Steuert den exakten täglichen Verzinsungssatz |
| **Dynamischer Ausgabebereich (Spill)** | Formelausgabespalten darunter frei halten | Verhindert `#SPILL!`-Blockierungsfehler |
| **Excel-Berechnungsmodus** | Auf `Automatisch` belassen | Sorgt dafür, dass `TODAY()` und neue Zeilen sofort aktualisieren |

</details>

---

## Über Theseus Workshop

Ich baue **Plug-and-Play-Excel-Entscheidungs-Toolkits** für praktische Finanz- und Geschäftsprobleme, die zu viele bewegliche Teile für Kopfrechnen haben – ohne Sie zu zwingen, komplexe Buchhaltungssoftware zu lernen oder monatliche Abos zu zahlen.

Jede Arbeitsmappe beginnt mit einem einfachen Prinzip: **bringen Sie chaotische Zahlen in eine saubere Zeitlinie, damit Sie die nächste Entscheidung mit Sicherheit treffen können.**

👉 **Alle 25+ einsatzbereiten Excel-Vorlagen entdecken:** [**Theseus Workshop besuchen**](https://theseusworkshop.com?utm_source=github&utm_medium=GitHub%20README_About&utm_content=family-fund-interest-reconciliation)

## Weitere einsatzbereite Geschäfts- & Privat-Entscheidungs-Toolkits

### Private Finanzen, Cashflow & privates Kapital
- **[Personal-Business-Dual-Track-Budget-Manager](https://github.com/HyVoid/Personal-Business-Dual-Track-Budget-Manager)** — Wo vermischen sich private und geschäftliche Finanzen?
- **[investment-pool-nav-excel-template](https://github.com/HyVoid/investment-pool-nav-excel-template)** — Was steht jedem Investor oder Familienbeteiligten auf Basis des Einstiegszeitpunkts und des aktuellen NAV zu?
- **[rolling-cashflow-forecast](https://github.com/HyVoid/rolling-cashflow-forecast)** — Warum ist das Geld immer knapp, und wann wird die Liquidität das nächste Mal knapp?
- **[3-statement-financial-model-excel](https://github.com/HyVoid/3-statement-financial-model-excel)** — Wie wirken sich operative und Finanzierungsentscheidungen auf Ihre integrierte GuV, Bilanz und Kapitalflussrechnung aus?
- **[saas-finance-mrr-burn-rate-excel](https://github.com/HyVoid/saas-finance-mrr-burn-rate-excel)** — Können Sie sich diesen Monat Hiring und Marketing leisten, ohne die Runway zu verbrennen?
- **[startup-financial-model-excel](https://github.com/HyVoid/startup-financial-model-excel)** — Geht das Wachstum das Cash aus, bevor die Kundencohorten zurückzahlen?

### Immobilien, Grundbesitz & Bau
- **[real-estate-development-feasibility-excel](https://github.com/HyVoid/real-estate-development-feasibility-excel)** *(Kostenlos / $0+)* — Bei welchem maximalen Grundstückspreis wird eine Wohnparzellierung oder ein Reihenhausbau zu einer bankfähigen Investition?
- **[Real-Estate-Valuation-all-in-one-calculator](https://github.com/HyVoid/Real-Estate-Valuation-all-in-one-calculator)** — Bewerten Sie Mietobjekte, Fix-and-Flips, BRRRR, Airbnbs und Neubauten mit einem 60-Monate-Cashlücken-Radar.
- **[Multifamily-Value-Add-Acquisition-Model](https://github.com/HyVoid/Multifamily-Value-Add-Acquisition-Model)** — Baut ein Mehrfamilienhaus-Kauf mit 5+ Einheiten noch Eigenkapital auf, nach Mieterrollover je Einheit und LTV/DSCR/Debt-Yield-Kreditobergrenzen?
- **[RTL_Loan_Sizer_Pricer](https://github.com/HyVoid/RTL_Loan_Sizer_Pricer)** — Welche Brücken- oder Fix-and-Flip-Kreditstruktur funktioniert unter verschiedenen Kreditnehmer- und Sicherheitenannahmen?
- **[construction-job-costing-excel-template](https://github.com/HyVoid/construction-job-costing-excel-template)** — Welche Bauunternehmer-Projekte und Kunden sind nach echten Baustellenkosten tatsächlich profitabel?
- **[uk-residential-costing-software](https://github.com/HyVoid/uk-residential-costing-software)** — Erreicht ein britisches Wohnbauprojekt die Zielmarge, sobald Handwerkerraten, Verschnittfaktoren und Baustellenlogistik sich verschieben?

### E-Commerce, Einzelhandel & Marktplatz-Rentabilität
- **[ecommerce-profit-calculator-excel](https://github.com/HyVoid/ecommerce-profit-calculator-excel)** — Welche Bestellungen machen nach Versand, Zahlungsgebühren und Marktplatzprovisionen wirklich Geld?
- **[shopify-cash-flow-forecast-excel-toolkit](https://github.com/HyVoid/shopify-cash-flow-forecast-excel-toolkit)** — Welche Lager- und Werbeverpflichtungen lösen in den nächsten 12 Wochen eine Cash-Klemme aus?
- **[shopify-pnl-reconciliation-excel](https://github.com/HyVoid/shopify-pnl-reconciliation-excel)** — Ist jeder Shopify-Shop wirklich profitabel, sobald SKU-COGS, Bankgebühren und gemeinsame OPEX abgestimmt sind?
- **[amazon-wbr-sqp-analytics-template](https://github.com/HyVoid/amazon-wbr-sqp-analytics-template)** — Welche Produkte und Keywords haben die Amazon-Performanceänderungen dieser Woche tatsächlich angetrieben?
- **[landed-cost-calculator-retail-deduction-excel](https://github.com/HyVoid/landed-cost-calculator-retail-deduction-excel)** — Wie hoch ist die echte Netto-SKU-Marge nach realen Frachtkosten, Zöllen und Einzelhandelsabzügen?

### Pricing, Fertigung & Kostenverrechnung
- **[b2b-pricing-landed-cost-excel-model](https://github.com/HyVoid/b2b-pricing-landed-cost-excel-model)** — Welche Großhandelspreise bewahren die Marge nach Fracht, Zöllen, Zahlungszielen und Währungskursen?
- **[food-manufacturing-cost-calculator-excel](https://github.com/HyVoid/food-manufacturing-cost-calculator-excel)** — Welche SKUs sind nach Fabrikarbeit, Versorgungsleistungen, Gemeinkosten und Zutaten profitabel?
- **[custom-label-pricing-calculator](https://github.com/HyVoid/custom-label-pricing-calculator)** — Was sollten Sie je Mengenstaffel kalkulieren, um wettbewerbsfähig und profitabel zu bleiben?
- **[Revenue-Management-Decision-Engine](https://github.com/HyVoid/Revenue-Management-Decision-Engine)** — Hat sich die echte Nachfrage genug verändert, um eine Preisanpassung zu rechtfertigen?
- **[multi-entity-expense-allocation](https://github.com/HyVoid/multi-entity-expense-allocation)** — Werden gemeinsame Lieferantenrechnungen fair auf Gesellschaften und Betriebsvermögen verteilt?
- **[assisted-living-cost-allocation-excel](https://github.com/HyVoid/assisted-living-cost-allocation-excel)** — Wie viel Gebäude-Betriebsmarge ist echt, und wie viel wird durch die Konzernkostenverrechnung verzerrt?

### Logistik, grenzüberschreitender Handel & Servicebetrieb
- **[Multi-Currency-Trade-Financial-Analyzer](https://github.com/HyVoid/Multi-Currency-Trade-Financial-Analyzer)** — Welche grenzüberschreitenden Handelsflüsse bleiben nach Währungsverschiebungen profitabel?
- **[freight-forwarder-job-costing-excel](https://github.com/HyVoid/freight-forwarder-job-costing-excel)** — Welche Frachtbuchungen drehen über gemischte Währungen, Gebühren und Containerkosten hinweg tatsächlich Gewinn heraus?
- **[cross-entity-logistics-console](https://github.com/HyVoid/cross-entity-logistics-console)** — Welche Container und Kunden sind über Zoll- und Flottenbetrieb hinweg profitabel?
- **[Flora-Pastry-Coffee-Shop-Operating-Control-System](https://github.com/HyVoid/Flora-Pastry-Coffee-Shop-Operating-Control-System)** — Ist ein Café oder eine Bäckerei nach Rezeptkosten, Arbeit und täglichen Betriebsausgaben wirklich profitabel?
- **[travel-agency-accounting-excel-template](https://github.com/HyVoid/travel-agency-accounting-excel-template)** — Welche Tourbuchungen erzeugen über Währungen hinweg Nettogewinn und positiven Cashflow?

---

## Fragen, Feedback & Produktaktualisierungen

Dieses Repository unterstützt das **Family Loan & Fund Flow Reconciliation Toolkit**. Nutzen Sie die folgenden Kanäle, um reproduzierbare technische Probleme von Nutzungsfragen und Workflow-Ideen getrennt zu halten:

- **Fragen & Workflow-Passung:** [Stellen Sie Fragen zu Transaktionsrichtung, Tagebasis oder Zinsplänen in der Community-Q&A](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/questions)
- **Ideen & Verbesserungen:** [Schlagen Sie neue Abstimmungsfunktionen oder Vorlagen vor](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/ideas)
- **Produktaktualisierungen:** [Folgen Sie Wartungshinweisen & neuen Releases](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/product-updates)
- **Technischen Fehler melden:** [Öffnen Sie einen Fehlerbericht](https://github.com/HyVoid/family-loan-tracker-excel/issues/new?template=bug-report.yml) mit Ihrer Excel-Version, dem betroffenen Blatt und Schritten anhand eines synthetischen Beispiels.

### Datenschutz & sichere Beispiele

Zum Schutz Ihrer Privatsphäre: **Posten Sie niemals echte Familiennamen, Bankdaten, Kontonummern, CSV-Exporte, Darlehensverträge, Adressen oder identifizierbare Finanzdaten** in öffentlichen GitHub-Issues oder Discussions. Verwenden Sie stets fiktive Daten und synthetische Beispielbeträge.

Geben Sie in der kostenlosen Browser-Demo keine sensiblen persönlichen Finanzdaten ein, es sei denn, Sie haben ihr aktuelles Datenschutz- und Datenverarbeitungsverhalten unabhängig überprüft – für echte private Unterlagen nutzen Sie die **Offline-`.xlsx`-Arbeitsmappe**, die lokal auf Ihrem eigenen Gerät gespeichert wird.

## Lizenz

Dieses Projekt wird unter der **Apache License 2.0** veröffentlicht.

Die vollständigen Bedingungen finden Sie in der `LICENSE`-Datei des Repositorys.
