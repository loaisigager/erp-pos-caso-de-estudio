# ERP and point of sale with AI: case study

[Versión en español](README.md)

A custom system used every day by a butcher shop and meat distributor in Nicaragua: **invoicing with local taxes, FIFO-lot inventory with a valued kardex, business analytics, and an AI layer that answers questions in plain Spanish with read-only SQL.**

> **The code is private**, because it runs a live business. This repository documents how it is built, with videos and screenshots of the real system. If you'd like to see the code or a live walkthrough, get in touch.

![ERP tour](media/erp_recorrido.gif)

## Videos

### 1. Tour: dashboard, analytics, point of sale, inventory and kardex · 46 s

https://github.com/user-attachments/assets/d3564feb-c1d2-4220-a01a-839d665c7d1a

[Video file](https://loaisigager.github.io/erp-pos-caso-de-estudio/media/videos/erp_recorrido_en.mp4) · [Versión en español](https://loaisigager.github.io/erp-pos-caso-de-estudio/media/videos/erp_recorrido_es.mp4)

### 2. AI inside the ERP: SQL chat, pivot table, copilot and executive summary · 1 min 55 s

https://github.com/user-attachments/assets/4b33fade-ecec-4561-ab2a-a3d01e632b17

[Video file](https://loaisigager.github.io/erp-pos-caso-de-estudio/media/videos/erp_ia_en.mp4) · [Versión en español](https://loaisigager.github.io/erp-pos-caso-de-estudio/media/videos/erp_ia_es.mp4)

### 3. The database: data model, design decisions and a query · 44 s

https://github.com/user-attachments/assets/a6dd3522-59df-4cd3-9903-1422b5f58b65

[Video file](https://loaisigager.github.io/erp-pos-caso-de-estudio/media/videos/base_de_datos_en.mp4) · [Versión en español](https://loaisigager.github.io/erp-pos-caso-de-estudio/media/videos/base_de_datos_es.mp4)

### 4. A sale from start to finish, checked in psql: FIFO lots and kardex · 1 min 37 s

https://github.com/user-attachments/assets/71326946-10bf-42db-84cd-d354cc571934

[Video file](https://loaisigager.github.io/erp-pos-caso-de-estudio/media/videos/facturacion_en.mp4) · [Versión en español](https://loaisigager.github.io/erp-pos-caso-de-estudio/media/videos/facturacion_es.mp4)

### 5. Receiving goods with freight, checked in psql: per-line cost, lots and kardex · 1 min 48 s

https://github.com/user-attachments/assets/435f1a3a-a5b6-47cf-9fae-0692ff333d16

[Video file](https://loaisigager.github.io/erp-pos-caso-de-estudio/media/videos/ingreso_compra_en.mp4) · [Versión en español](https://loaisigager.github.io/erp-pos-caso-de-estudio/media/videos/ingreso_compra_es.mp4)

The videos and screenshots show the business's real data. Customer names are hidden. The sale and purchase in the last two videos were made on a **copy** of the database, never on the live one; the psql console shows the queries' real output. The app's interface is in Spanish.

## In numbers

| | |
|---|---|
| Application code (`app/`) | ≈43,000 lines of PHP |
| Automated tests (Pest) | ≈1,500 |
| Commits in 2026 | ≈340 |
| Database | PostgreSQL, 37 tables and views (3 materialized) |
| Static analysis | PHPStan / Larastan, level 5 |

**Stack:** PHP 8.4 · Laravel 13 · Livewire 4 · Alpine.js · Tailwind CSS · PostgreSQL 17 · Laravel Reverb (WebSocket) · Laravel queues · Pest · reproducible environment with Nix (devenv).

## What it does

- **Point of sale:** invoicing with VAT, excise tax (ISC) and income-tax withholding; cash or credit; discounts with a reason; printable receipt.
- **Purchasing:** receiving goods by supplier and warehouse, with freight and other costs allocated to each line's unit cost.
- **Inventory:**
  - FIFO lots;
  - stock by supplier and warehouse;
  - transfers and physical counts;
  - low-stock alerts;
  - Excel import;
  - unit conversion (pound, pack, unit).
- **Valued kardex:** every entry, exit and adjustment with its running balance in units and money.
- **Sales are voided, never deleted:** it records who, when and why, and goods go back to stock or are written off.
- **Analytics:** BI dashboard, a report explorer with pivot tables and charts, and Excel export.
- **AI:**
  - a chat that turns Spanish questions into SQL;
  - a BI copilot that answers with the period's figures;
  - a period analysis that writes an executive report.

## Architecture

Business logic lives in layers (a light DDD). Livewire components only orchestrate.

```mermaid
flowchart LR
    UI["Livewire + Alpine<br/>(screens)"] --> APP["Application<br/>use-case services"]
    APP --> DOM["Domain<br/>Inventory · Invoice · Analytics<br/>rules, value objects, events"]
    APP --> INF["Infrastructure<br/>Eloquent repositories"]
    INF --> PG[("PostgreSQL")]
    DOM -. events .-> Q["Job queue"]
    Q --> MV["Materialized views<br/>for analytics"]
    MV -. WebSocket (Reverb) .-> UI
```

### From receiving goods to the sale

```mermaid
flowchart LR
    C["Purchase receipt<br/>(supplier, invoice, freight)"] --> L["New lot<br/>final unit cost"]
    L --> K1["Kardex: entry<br/>+ balance"]
    V["Sale at the point of sale"] --> F["FIFO allocation<br/>oldest lot first"]
    F --> K2["Kardex: exit<br/>+ balance"]
    F --> D["detalle_venta<br/>with the lot used"]
    A["Void"] --> R["Back to stock<br/>or written off"]
    R --> K3["Kardex: adjustment"]
```

### SQL chat: how it is protected

```mermaid
flowchart LR
    P["Question in Spanish"] --> G["SQL-writing agent<br/>(allowed schema in the prompt)"]
    G --> V{"Validator<br/>SELECT / WITH only<br/>allowed tables"}
    V -- rejected --> X["Never runs"]
    V -- valid --> RO[("Read-only<br/>PostgreSQL role")]
    RO --> S["Result cleanup<br/>sensitive columns removed"]
    S --> R["Agent that writes<br/>the answer"]
```

What the chat can read is defined in three places that must agree: the allowed-tables list, the columns hidden from the model, and the read-only role's `GRANT`s in PostgreSQL. If any of the three says no, the query doesn't run.

The AI provider is chosen with a strategy pattern (Groq, Gemini, OpenRouter, Ollama for local models, and others) without touching the rest of the code.

## Technical decisions

1. **FIFO lots with weighted average cost.** Each sale takes from the oldest lot first and records which lot it used, so the cost of goods sold is the real one, not an invented average.
2. **A kardex with a balance on every movement.** Storing the balance (units and value) next to every entry and exit makes the inventory auditable at any date. A reconcile command compares the kardex with the lots and shows the differences before fixing anything.
3. **Nothing gets deleted.** A voided sale stays marked and is hidden by default through a global scope, in the analytics views too. Code that needs voided sales has to ask for them explicitly.
4. **AI never runs when a screen loads.** The period analysis goes to a job queue and is cached; the panel updates itself when the result is ready. Opening a screen never costs time or tokens.
5. **Code metrics per layer, with the framework netted out.** PHPMetrics counts Laravel as the app's own coupling. A script separates that noise so warnings point to real problems, not to normal framework use.

## Quality

- ≈1,500 Pest tests (SQLite in tests, PostgreSQL in production).
- **Mutation testing** (`pest --mutate`) on the inventory domain, to confirm the tests actually catch bugs.
- PHPStan with Larastan, level 5.
- A code-health report per folder that crosses complexity with test coverage and tells what to look at first.

## Screenshots

| | |
|---|---|
| ![Dashboard](media/capturas/panel.png) Dashboard | ![Analytics](media/capturas/analitica.png) BI Analytics |
| ![Point of sale](media/capturas/punto_de_venta.png) Point of sale | ![Inventory](media/capturas/inventario.png) Inventory by lot |
| ![Kardex](media/capturas/kardex.png) Valued kardex | ![SQL chat](media/capturas/chat_sql.png) AI SQL chat |
| ![Copilot](media/capturas/copiloto.png) BI copilot | ![Executive report](media/capturas/informe_ejecutivo.png) Executive report |
| ![Data model](media/capturas/modelo_de_datos.png) Data model | ![SQL query](media/capturas/consulta_sql.png) SQL query |

## What I learned

- **AI can catch bad data too.** In the screenshots, the report flags a 96% margin as "implausible for the industry": purchase costs are missing. Checking what the model says against business rules matters as much as the answer itself.
- **The data model rules everything.** Lots and the kardex cost more up front, but they made real per-sale cost, clean voids and analytics possible.
- **Layered security for generated SQL.** The validator, the read-only role and the table allowlist back each other up: if one fails, the others still protect the data.

---

**German Ernesto Loáisiga Medina** · Web development, databases, AI and automation · Managua, Nicaragua · [github.com/loaisigager](https://github.com/loaisigager)
