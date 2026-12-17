# Hi, I'm Sidar Ürey 👋

Computer Engineering student at **İstanbul Bilgi University**, based in İstanbul, Türkiye.
I'm interested in Python, TypeScript, software testing and databases.


## Skills

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat&logo=tailwindcss&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat&logo=pytest&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=flat&logo=vitest&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat&logo=playwright&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)

- **Languages:** Python, TypeScript, Java, SQL
- **Web:** React, Vite, Tailwind CSS, PWA
- **Testing:** pytest, Hypothesis (property-based testing), mutmut (mutation testing), Vitest, Playwright
- **Databases:** PostgreSQL (PL/pgSQL procedures, triggers, functions, views), ER modelling, normalization, transactions and concurrency, query tuning with EXPLAIN, roles and row-level security
- **Tooling:** Git, GitHub Actions (CI)

## Featured projects

### [Clashless](https://clashless.vercel.app): course schedule planner for Bilgi students
A web app that helps İstanbul Bilgi University students build the best weekly schedule before registration.
**Try it:** [clashless.vercel.app](https://clashless.vercel.app) · **Code:** [sidarurey/Clashless](https://github.com/sidarurey/Clashless) (unofficial, runs on sample data for now)
- Suggests the right courses (retakes, curriculum, elective packages), shows prerequisites and course difficulty
- Generates conflict-free section combinations and ranks them by your preferences (free days, latest class, daily load)
- Exports to the advisor as text or PNG, and to your calendar as `.ics`; works offline as a PWA
- React 18, strict TypeScript, Vite, Tailwind CSS, zustand, zod, Web Worker
- Tested with Vitest and Testing Library, plus Playwright end-to-end tests on desktop and phone with axe accessibility checks; CI on GitHub Actions

### [Faturacı](https://github.com/sidarurey/faturaci): offline income, expense and VAT reports from Turkish e-invoices
Reads e-Fatura / e-Arşiv XML files (UBL-TR) and turns them into monthly income, expense, profit and VAT reports, fully offline.
- VAT breakdown by rate (withholding included), quarterly summaries for provisional tax periods, rule-based expense categories
- Checks for duplicate invoices (same ETTN), invoices whose totals don't add up, invalid tax IDs, and foreign-currency invoices without a rate
- Handles real-world files: GİB envelopes with several invoices, nested zip archives, BOM-prefixed XML
- Outputs a single-file HTML report with charts, an Excel workbook for your accountant, and CSV; drag-and-drop UI for non-technical users
- Python 3.10+, no dependencies

### [Robin Hood vs linear probing](https://github.com/sidarurey/robin-hood-hashing) (open source)
Two open-addressing hash maps in Java, built to measure what Robin Hood hashing actually buys you.
- Robin Hood insertion with early-exit lookups and backward-shift deletion; linear probing with tombstone rebuilds
- Differential tests against `java.util.HashMap` (60 seeded runs × 20,000 random operations) plus invariant checks; CI on Java 17 and 21
- Benchmark: at 90 % load the worst successful probe drops from 901 to 51 slots and an average miss from 50 to 6 slots

### [Furniture ERP database](https://github.com/sidarurey/furniture-erp-database)
A PostgreSQL database for a furniture manufacturer with three warehouses. Final version v1.0, with an 11-page report.
- Requirements, business rules, ER diagram; normalization to 3NF/BCNF with SQL checks for lossless joins and dependencies
- A year of generated sample data, 20 business queries, views (including an updatable view `WITH CHECK OPTION`)
- Stored procedures, triggers and functions that enforce the business rules, with a breaking test for each rule
- Roles with least-privilege grants and row-level security
- Concurrency experiments (lost update, deadlock, write skew) across isolation levels, and index tuning with `EXPLAIN ANALYZE` on 300,000 rows
- Extras: monthly partitioning, a materialized view with window-function analytics, a `pg_dump`/`pg_restore` round trip, and a small C client using parameterized queries

### [CSV Guard: strict CSV parser with LLM-seeded fuzzing](https://github.com/sidarurey/csv-parser-fuzzing)
A strict CSV parser in Python, tested with property-based fuzzing (Hypothesis) where an LLM supplies the seed inputs.
- 148 tests
- Mutation analysis with mutmut: 94.3 % mutation score, every non-equivalent mutant killed
- CI on Python 3.10 – 3.14 with GitHub Actions
- 10-page project report

## Contact

- LinkedIn: [Sidar Ürey](https://www.linkedin.com/in/sidarurey/)
- Email: [sidarurey@gmail.com](mailto:sidarurey@gmail.com)
