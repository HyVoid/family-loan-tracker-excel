[ 🌐 عربي ](README.ar.md) | [ 🇩🇪 Deutsch ](README.de.md) | [ 🇫🇷 Français ](README.fr.md) | [ 🇳🇱 Nederlands ](README.nl.md) | [ 🇪🇸 Español ](README.sp.md) | [ 🇬🇧 English ](README.md)

# Kit de conciliación de préstamos familiares y flujos de fondos: plantilla de Excel con saldo corriente y calculadora de intereses

<img width="1920" height="790" alt="Family Loan Tracker & Running Balance Interest Calculator Excel Preview" src="https://github.com/user-attachments/assets/b1fcefc9-08d3-467c-b57f-d3ce84c85dc4" />

[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](#license)
![Platform](https://img.shields.io/badge/Platform-Free%20Web%20App%20%2B%20Excel%20.XLSX-2ea44f.svg)
![Tool Type](https://img.shields.io/badge/Tool-Loan%20%26%20Interest%20Reconciliation-8b5cf6.svg)
![Automation](https://img.shields.io/badge/Formulas-Auto--Sorting%20%7C%20No%20Macros-brightgreen.svg)

> **Deja de discutir por años de transferencias bancarias desordenadas, capturas de WhatsApp y puras suposiciones.**
>
> El **Kit de conciliación de préstamos familiares y flujos de fondos** es una **plantilla de Excel de seguimiento de préstamos privados y cálculo de intereses**, lista para usar, que viene acompañada de una **demostración gratuita en el navegador**. Pega años de transferencias en ambos sentidos—incluso completamente fuera de orden cronológico—para ordenar automáticamente cada pago, reconstruir el **saldo corriente diario del capital** exacto, aplicar las **tasas de interés históricas variables** (como el AFR del IRS o tasas familiares personalizadas) y generar un saldo justo y transparente de **capital frente a interés devengado** hasta el día de hoy.

### Pruébalo gratis en tu navegador — o conserva tus registros privados sin conexión para siempre

Prueba la lógica de conciliación ahora mismo con números sintéticos en tu navegador, inspecciona el diseño en Google Sheets, o haz tuyo el **libro de Excel 100% sin conexión** con una **compra única** (sin suscripciones, con **garantía de devolución de 30 días sin preguntas**):

- 🌐 **[Abre la aplicación web gratuita de seguimiento de préstamos entre familiares](https://hyvoid.github.io/family-loan-tracker-excel/)**
  Sin registro. Sin instalación. Comprueba en tu propio navegador cómo funcionan los adelantos bidireccionales, los reembolsos parciales y las tasas de interés variables.
- 📥 **[Consigue la plantilla de Excel sin conexión para conciliación de préstamos (.XLSX) — compra única](https://theseusworkshop.com/l/auauhp?utm_source=github&utm_medium=GitHub%20README&utm_campaign=readme%20new%20launch&utm_content=family-fund-interest-reconciliation)**
  Mantén los registros financieros sensibles de la familia, del patrimonio o de coinversores **100% privados en tu propio ordenador**, actualiza los reembolsos mensuales en curso en segundos y genera pistas de auditoría limpias. *Garantía de devolución de 30 días.*
- 👀 **[Inspecciona el diseño de 5 pestañas de la hoja de cálculo en Google Sheets](https://docs.google.com/spreadsheets/d/1RSSBntal8NpCcZ7kQkvuOOjyZfdIQcxt/edit?usp=sharing&ouid=108770714531989318327&rtpof=true&sd=true)**
  Previsualiza cada hoja de cálculo, la configuración de parámetros y el resumen de resultados antes de comprar. *(Nota: la vista previa de Google Sheets puede mostrar advertencias ocasionales de compatibilidad `#NAME?` que no aparecen al abrir el archivo en Microsoft Excel.)*

> 💡 *¿Usas fondos familiares o capital de coinversores para comprar un terreno o construir un pequeño proyecto de casas adosadas? Filtra primero la operación inmobiliaria con nuestra **[herramienta gratuita ($0+) de evaluación de oportunidades de desarrollo inmobiliario](https://github.com/HyVoid/real-estate-development-feasibility-excel)** y luego registra aquí, de forma ordenada, cada aportación de socios o familiares.*

---

## Demostración gratuita en el navegador frente a libro completo de Excel sin conexión

Las finanzas personales y familiares son sensibles. Usa la demostración del navegador para probar la lógica de cálculo con números de ejemplo y, cuando estés listo para introducir registros reales y mantener un libro mayor permanente y privado, pasa al archivo `.xlsx` sin conexión:

| Capacidad | Demostración gratuita en el navegador | Libro completo de Excel sin conexión (.XLSX) |
| :--- | :--- | :--- |
| **Prueba de la lógica de saldo corriente e intereses** | Incluida (instantánea) | Incluida (lista para copiar y pegar CSV) |
| **Almacenamiento local 100% privado (sin subida a la nube)** | Solo sesión del navegador | **Guardado de forma privada en tu propio dispositivo** |
| **Ordenación automática de transferencias bancarias desordenadas** | Demostración rápida | **Motor dinámico completo (`SORTBY` + `SCAN`)** |
| **Programación de tasas variables históricas (p. ej., IRS AFR)** | Configuración de ejemplo | **Tabla de tasas por fecha efectiva totalmente editable** |
| **Servicio permanente de reembolsos mensuales** | Solo sesión | **Añade nuevas filas y actualización automática hasta `TODAY()`** |
| **Pista de auditoría compartible (capital frente a intereses)** | Vista básica | **`04_Summary` limpio y hoja de auditoría cronológica completa** |
| **Precio y garantía** | 100% gratis | **Pago único (sin SaaS) + garantía de devolución de 30 días** |

---

## 6 problemas de préstamos familiares y de coinversores resueltos automáticamente

Ya sea que lleves el control de un pago inicial de vivienda financiado por tus padres, la conciliación de un patrimonio o el reparto de financiamiento informal entre hermanos en una operación inmobiliaria, esta hoja de cálculo convierte registros dispersos en números claros y justos:

| Problema común (sin esta herramienta) | Solución de conciliación automática (dentro del libro) |
| :--- | :--- |
| **Perder la cuenta de lo prestado frente a lo reembolsado** | **Direcciones de flujo de efectivo estandarizadas:** separa con claridad los adelantos (salidas) de los reembolsos parciales (entradas) para que nunca inviertas por error un signo `+` o `-`. |
| **Extractos bancarios pegados en desorden** | **Ordenación automática sin esfuerzo:** pega fechas sin procesar de varios CSV bancarios en cualquier orden—el motor ordena cronológicamente toda la línea de tiempo antes de calcular. |
| **Interés plano injusto sobre saldos cambiantes** | **Devengo de interés exacto por intervalo:** calcula el interés día a día sobre el saldo corriente real entre cada transferencia—no sobre una única estimación de fin de año. |
| **Tasas de interés que cambiaron con los años** | **Asignación de tasas por fecha efectiva:** mapea tasas de mercado cambiantes (como el AFR anual del IRS o tasas acordadas a medida) a fechas exactas—cada período toma automáticamente su tasa correspondiente. |
| **Cifras de liquidación global difíciles de explicar** | **Desglose transparente de capital frente a interés:** aísla el capital restante del interés devengado para que cada familiar o coinversor pueda verificar los cálculos línea por línea. |
| **Arrastrar fórmulas manualmente cada mes** | **Se extiende solo hasta hoy:** añade un nuevo reembolso al final del libro mayor y el motor de matrices dinámicas traslada automáticamente el interés devengado hasta `TODAY()`. |

---

## Por qué un simple `SUM()` desata discusiones familiares (y cómo lo resuelve esto)

Los acuerdos financieros informales—como unos padres que ayudan con el pago inicial de una vivienda, o hermanos que cofinancian una reforma—casi nunca empiezan con software bancario. El dinero va y viene durante años entre cuentas corrientes, Venmo y correos electrónicos.

Con el tiempo, todos acaban haciéndose la pregunta más difícil:
> **"¿Cuánto se debe realmente hoy—y cuánto interés justo se devengó mientras los saldos subían y bajaban a lo largo de los años?"**

Un simple `=SUM()` te da el capital neto, pero ignora el **tiempo**. Piensa en solo cuatro transferencias:
- **Ene 2020:** Adelanto `$20,000` -> Saldo corriente: **`$20,000`**
- **Sep 2020:** Adelanto `$10,000` -> Saldo corriente: **`$30,000`**
- **Jun 2021:** Reembolso `$8,000` -> Saldo corriente: **`$22,000`**
- **Mar 2022:** Reembolso `$5,000` -> Saldo corriente: **`$17,000`** (devengando hasta `TODAY()`)

Cobrar interés sobre los `$17,000` finales subestima los años en que `$30,000` estuvieron pendientes; suponer una tasa plana sobrecobra los reembolsos ya realizados. Este libro reconstruye automáticamente cada intervalo para que la cifra de liquidación final sea **matemáticamente justa, trazable y libre de conflictos**.

---

## Inicio rápido: de registros bancarios desordenados a una liquidación justa en 4 pasos

No se necesita ningún título en contabilidad. Cero macros VBA. **Cero arrastre manual de fórmulas.**

1. **Define las reglas de tu acuerdo (`01_Parameters`):** elige el símbolo de moneda, la base de cómputo de días (p. ej., `365` o `360`), las etiquetas de dirección de transferencia, e introduce tu programa de tasas de interés fijo o histórico por fecha efectiva.
2. **Pega tus transferencias sin procesar (`02_Transactions`):** copia y pega el ID de transacción, la fecha, la dirección (Adelanto/Reembolso), el importe y la nota directamente desde las exportaciones de tu banco—aunque las fechas estén mezcladas.
3. **Deja que el motor dinámico reconstruya la línea de tiempo (`03_CalcEngine`):** el libro ordena automáticamente cada fecha, reconstruye el capital corriente diario, asigna las tasas históricas y calcula el interés exacto de cada intervalo abierto hasta hoy.
4. **Comparte el desglose limpio del saldo (`04_Summary`):** revisa el **capital pendiente neto**, el **interés devengado** y el **total pendiente actual** en un resumen claro—y simplemente añade los reembolsos futuros cuando ocurran.

👉 **[Descarga la plantilla de Excel sin conexión para conciliación de préstamos familiares e intereses (.XLSX) — compra única con garantía de 30 días](https://theseusworkshop.com/l/auauhp?utm_source=github&utm_medium=GitHub%20README&utm_campaign=readme%20new%20launch&utm_content=family-fund-interest-reconciliation)**

---

## Para quién está diseñado este kit de herramientas

Creado para personas corrientes y pequeños operadores que necesitan un **registro justo y transparente** sin pagar por software de contabilidad inflado:

- **Padres e hijos adultos («el banco de mamá y papá»)**: lleva el control de préstamos para el pago inicial de una vivienda, apoyo para los estudios o préstamos puente familiares, con términos claros y justos que protegen las relaciones familiares.
- **Hermanos, amigos y coinversores inmobiliarios (socios de JV)**: registra aportaciones de capital informales, adelantos para reparaciones y distribuciones parciales en un alquiler compartido, un flip o un proyecto de terreno.
- **Ejecutores testamentarios y fideicomisarios familiares**: concilia años de transferencias históricas entre familiares y produce un programa de saldos limpio y trazable para sucesiones o liquidaciones patrimoniales.
- **Propietarios de pequeños negocios y family offices**: monitoriza retiros informales de socios, adelantos a accionistas y movimientos de efectivo entre entidades sin montar un ERP.
- **Prestamistas privados / entre pares (P2P)**: sustituye hojas de cálculo caseras frágiles por un libro mayor automatizado de saldo corriente que se mantiene exacto a medida que llegan los pagos parciales.

> **Nota honesta sobre el alcance:** este kit ofrece una conciliación matemática transparente y apoyo a la decisión. No sustituye a un contador público certificado (CPA), a contratos de préstamo formales ni al asesoramiento legal o fiscal oficial.

---

## Detalles técnicos y auditoría de fórmulas

<details>
<summary><strong>Haz clic para ampliar: arquitectura de 5 hojas, 3 trampas de conciliación, fórmulas de matrices dinámicas y reglas de validación</strong></summary>

### Arquitectura del libro (5 hojas conectadas)

| Hoja | Función | Entrada / Salida |
| :--- | :--- | :--- |
| **`00_Instructions`** | Guía de configuración en lenguaje sencillo, notas de versión y reglas de operación | Guía estática |
| **`01_Parameters`** | Moneda, etiquetas de dirección, base de cómputo de días, método de interés y tabla de tasas por fecha efectiva | Entrada del usuario |
| **`02_Transactions`** | Libro mayor histórico de movimientos de fondos bidireccionales (listo para copiar y pegar) | Entrada del usuario + movimiento con signo |
| **`03_CalcEngine`** | Ordenación automática, capital corriente, búsqueda de tasas, días por intervalo y motor de interés | 100% fórmulas de matrices dinámicas |
| **`04_Summary`** | Capital pendiente actual, interés devengado y resumen del saldo total | Vista ejecutiva basada en fórmulas |

Los datos fluyen estrictamente en una sola dirección:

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

### Tres trampas comunes que este motor elimina

1. **Tratar las transferencias netas acumuladas como la respuesta completa:** restar reembolsos de adelantos da el capital neto, pero ignora cuánto tiempo permanecieron impagos los saldos más altos. El motor usa `SCAN()` para reconstruir el capital corriente tras cada evento.
2. **Aplicar una sola tasa de interés a varios años:** las tasas de mercado (p. ej., el AFR del IRS) cambian con el tiempo. El motor usa `XLOOKUP(..., -1)` contra un programa ordenado por fecha efectiva para que cada período aplique la tasa vigente en esa fecha.
3. **Calcular interés plano de fecha a fecha sobre saldos cambiantes:** en lugar de adivinar un único plazo estático, el motor calcula los días exactos transcurridos entre transferencias consecutivas y extiende automáticamente el saldo final abierto hasta `TODAY()`.

---

### Referencia de fórmulas de matrices dinámicas (cero VBA / sin macros)

> **Nota sobre la versión de Excel:** como este motor usa funciones modernas de matrices dinámicas (`LET`, `LAMBDA`, `SCAN`, `MAP`, `SORTBY`, `HSTACK`, `FILTER`, `XLOOKUP`) para ofrecer **automatización sin arrastrar fórmulas**, se recomienda **Microsoft 365** (o Excel 2024+) para una compatibilidad nativa completa.

<details>
<summary>Dirección de transacción -> Movimiento estandarizado con signo</summary>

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
<summary>Ordenación cronológica automática y capital corriente</summary>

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
<summary>Asignación de tasas por fecha efectiva, días por intervalo e interés devengado</summary>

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

### Validación operativa y reglas de solución de problemas

| Campo / Área | Regla | Salvaguarda / Comportamiento |
| :--- | :--- | :--- |
| **ID de transacción y fecha** | ID único válido y formato de fecha de Excel | Garantiza una ordenación cronológica limpia |
| **Etiqueta de dirección** | Debe coincidir con las etiquetas de Adelanto/Reembolso de `01_Parameters` | La coincidencia exacta garantiza el signo correcto `+` / `-` |
| **Importe** | Introducir como números absolutos positivos | Evita inversiones de signo dobles negativas accidentales |
| **Tabla de tasas por fecha efectiva** | Mantener en orden cronológico ascendente | Necesaria para una asignación precisa con `XLOOKUP(..., -1)` |
| **Base de cómputo de días** | Estándar `365` o `360` | Controla la tasa diaria exacta de devengo |
| **Área de derrame dinámica** | Mantener despejadas las columnas de salida de las fórmulas | Evita errores de obstrucción `#SPILL!` |
| **Modo de cálculo de Excel** | Mantener en `Automatic` | Garantiza que `TODAY()` y las filas nuevas se actualicen al instante |

</details>

---

## Sobre Theseus Workshop

Creo **kits de herramientas de decisión en Excel, listos para usar**, para problemas financieros y de negocio prácticos que tienen demasiadas variables para el cálculo mental—sin obligarte a aprender software contable complejo ni a pagar suscripciones mensuales.

Cada libro parte de un principio simple: **ordenar números desordenados en una línea de tiempo limpia para que puedas tomar la siguiente decisión con confianza.**

👉 **Explora las más de 25 plantillas de Excel listas para usar:** [**Visita Theseus Workshop**](https://theseusworkshop.com?utm_source=github&utm_medium=GitHub%20README_About&utm_content=family-fund-interest-reconciliation)

## Más kits de herramientas listos para usar para decisiones de negocio y personales

### Finanzas personales, flujo de efectivo y capital privado
- **[Personal-Business-Dual-Track-Budget-Manager](https://github.com/HyVoid/Personal-Business-Dual-Track-Budget-Manager)** — ¿Dónde se están mezclando tus finanzas personales y de negocio?
- **[investment-pool-nav-excel-template](https://github.com/HyVoid/investment-pool-nav-excel-template)** — ¿Cuánto se le debe a cada inversor o participante familiar según el momento de entrada y el NAV actual?
- **[rolling-cashflow-forecast](https://github.com/HyVoid/rolling-cashflow-forecast)** — ¿Por qué el efectivo siempre está justo y cuándo volverá a caer la liquidez?
- **[3-statement-financial-model-excel](https://github.com/HyVoid/3-statement-financial-model-excel)** — ¿Cómo fluyen las decisiones operativas y de financiamiento a través de tu P&L, balance y flujo de efectivo integrados?
- **[saas-finance-mrr-burn-rate-excel](https://github.com/HyVoid/saas-finance-mrr-burn-rate-excel)** — ¿Puedes costear las contrataciones y el marketing de este mes sin agotar tu runway?
- **[startup-financial-model-excel](https://github.com/HyVoid/startup-financial-model-excel)** — ¿Se quedará el crecimiento sin efectivo antes de que las cohortes de clientes devuelvan la inversión?

### Inmobiliario, propiedades y construcción
- **[real-estate-development-feasibility-excel](https://github.com/HyVoid/real-estate-development-feasibility-excel)** *(Gratis / $0+)* — ¿A qué precio máximo de terreno un desarrollo residencial o una construcción de casas adosadas se convierte en una inversión bancable?
- **[Real-Estate-Valuation-all-in-one-calculator](https://github.com/HyVoid/Real-Estate-Valuation-all-in-one-calculator)** — Evalúa alquileres, fix-and-flips, BRRRR, Airbnbs y construcciones con un radar de déficit de efectivo a 60 meses.
- **[Multifamily-Value-Add-Acquisition-Model](https://github.com/HyVoid/Multifamily-Value-Add-Acquisition-Model)** — ¿Sigue generando capital una adquisición de edificios de 5+ unidades tras las renovaciones de contratos de alquiler unidad por unidad y los topes de préstamo LTV/DSCR/Debt Yield?
- **[RTL_Loan_Sizer_Pricer](https://github.com/HyVoid/RTL_Loan_Sizer_Pricer)** — ¿Qué estructura de préstamo puente o fix-and-flip funciona bajo distintas hipótesis de prestatario y garantía?
- **[construction-job-costing-excel-template](https://github.com/HyVoid/construction-job-costing-excel-template)** — ¿Qué proyectos y clientes de contratistas son realmente rentables tras los costes reales de obra?
- **[uk-residential-costing-software](https://github.com/HyVoid/uk-residential-costing-software)** — ¿Alcanzará el margen objetivo una construcción residencial en Reino Unido cuando cambien las tarifas de los gremios, los factores de desperdicio y la logística de obra?

### Rentabilidad en e-commerce, venta minorista y marketplaces
- **[ecommerce-profit-calculator-excel](https://github.com/HyVoid/ecommerce-profit-calculator-excel)** — ¿Qué pedidos ganan dinero de verdad tras envíos, comisiones de pago y comisiones del marketplace?
- **[shopify-cash-flow-forecast-excel-toolkit](https://github.com/HyVoid/shopify-cash-flow-forecast-excel-toolkit)** — ¿Qué compromisos de inventario y publicidad desencadenarán un apuro de efectivo en las próximas 12 semanas?
- **[shopify-pnl-reconciliation-excel](https://github.com/HyVoid/shopify-pnl-reconciliation-excel)** — ¿Es realmente rentable cada tienda Shopify una vez conciliados el COGS por SKU, los cargos bancarios y el OPEX compartido?
- **[amazon-wbr-sqp-analytics-template](https://github.com/HyVoid/amazon-wbr-sqp-analytics-template)** — ¿Qué productos y palabras clave impulsaron realmente los cambios de rendimiento de Amazon esta semana?
- **[landed-cost-calculator-retail-deduction-excel](https://github.com/HyVoid/landed-cost-calculator-retail-deduction-excel)** — ¿Cuál es el margen neto real por SKU tras fletes, aranceles y deducciones del minorista?

### Fijación de precios, fabricación y asignación de costes
- **[b2b-pricing-landed-cost-excel-model](https://github.com/HyVoid/b2b-pricing-landed-cost-excel-model)** — ¿Qué precios mayoristas preservan el margen tras fletes, aranceles, plazos de pago y tipo de cambio?
- **[food-manufacturing-cost-calculator-excel](https://github.com/HyVoid/food-manufacturing-cost-calculator-excel)** — ¿Qué SKUs son rentables tras mano de obra de fábrica, servicios, gastos generales e ingredientes?
- **[custom-label-pricing-calculator](https://github.com/HyVoid/custom-label-pricing-calculator)** — ¿Qué deberías cotizar en cada nivel de cantidad para seguir siendo competitivo y rentable?
- **[Revenue-Management-Decision-Engine](https://github.com/HyVoid/Revenue-Management-Decision-Engine)** — ¿Ha cambiado suficiente la demanda real para justificar un ajuste de precio?
- **[multi-entity-expense-allocation](https://github.com/HyVoid/multi-entity-expense-allocation)** — ¿Se reparten de forma justa las facturas compartidas de proveedores entre entidades y activos operativos?
- **[assisted-living-cost-allocation-excel](https://github.com/HyVoid/assisted-living-cost-allocation-excel)** — ¿Cuánto margen del edificio es real y cuánto queda distorsionado por la asignación de costes corporativos?

### Logística, comercio transfronterizo y operaciones de servicios
- **[Multi-Currency-Trade-Financial-Analyzer](https://github.com/HyVoid/Multi-Currency-Trade-Financial-Analyzer)** — ¿Qué flujos de comercio transfronterizo siguen siendo rentables tras las variaciones de divisa?
- **[freight-forwarder-job-costing-excel](https://github.com/HyVoid/freight-forwarder-job-costing-excel)** — ¿Qué reservas de flete generan realmente beneficios entre divisas mixtas, comisiones y costes de contenedor?
- **[cross-entity-logistics-console](https://github.com/HyVoid/cross-entity-logistics-console)** — ¿Qué contenedores y clientes son rentables a lo largo de las operaciones de aduanas y flota?
- **[Flora-Pastry-Coffee-Shop-Operating-Control-System](https://github.com/HyVoid/Flora-Pastry-Coffee-Shop-Operating-Control-System)** — ¿Es realmente rentable una cafetería o panadería tras los costes de recetas, mano de obra y gastos operativos diarios?
- **[travel-agency-accounting-excel-template](https://github.com/HyVoid/travel-agency-accounting-excel-template)** — ¿Qué reservas de tours generan beneficio neto y flujo de efectivo positivo entre divisas?

---

## Preguntas, comentarios y novedades del producto

Este repositorio da soporte al **Kit de conciliación de préstamos familiares y flujos de fondos**. Usa los canales siguientes para mantener separados los problemas técnicos reproducibles de las dudas de uso y las ideas de flujo de trabajo:

- **Dudas y encaje en tu flujo de trabajo:** [Pregunta sobre la dirección de transacciones, la base de cómputo de días o los programas de tasas en el Q&A de la comunidad](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/questions)
- **Ideas y mejoras:** [Sugiere nuevas funciones de conciliación o plantillas](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/ideas)
- **Novedades del producto:** [Sigue las notas de mantenimiento y los nuevos lanzamientos](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/product-updates)
- **Informar de un error técnico:** [Abre un informe de error](https://github.com/HyVoid/family-loan-tracker-excel/issues/new?template=bug-report.yml) con tu versión de Excel, la hoja afectada y pasos de ejemplo sintéticos.

### Privacidad y ejemplos seguros

Por tu privacidad, **nunca publiques nombres reales de familiares, datos bancarios, números de cuenta, exportaciones CSV, contratos de préstamo, direcciones ni datos financieros identificables** en Issues o Discussions públicos de GitHub. Usa siempre fechas ficticias e importes de ejemplo sintéticos.

Para la demostración gratuita del navegador, no introduzcas registros financieros personales sensibles a menos que hayas verificado de forma independiente su comportamiento actual de privacidad y manejo de datos—para registros privados reales, usa el **libro `.xlsx` sin conexión** guardado localmente en tu propio dispositivo.

## Licencia

Este proyecto se publica bajo la **Licencia Apache 2.0**.

Consulta el archivo `LICENSE` del repositorio para ver los términos y condiciones completos.
