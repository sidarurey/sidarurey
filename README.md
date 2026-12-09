# Hi, I'm Sidar Ürey 👋

Computer Engineering student at **İstanbul Bilgi University**, based in İstanbul, Türkiye.
I'm interested in Python, TypeScript, software testing and databases.

## Skills

- **Languages:** Python, TypeScript, SQL
- **Web:** React, Vite, Tailwind CSS, PWA
- **Testing:** pytest, Hypothesis (property-based testing), mutmut (mutation testing), Vitest, Playwright
- **Databases:** PostgreSQL (PL/pgSQL procedures, triggers, functions, views), ER modelling, normalization, transactions and concurrency, query tuning with EXPLAIN, roles and row-level security
- **Tooling:** Git, GitHub Actions (CI)

## Featured projects

### [Clashless](https://clashless.vercel.app): course schedule planner for Bilgi students
A web app that helps İstanbul Bilgi University students build the best weekly schedule before registration.
**Try it:** [clashless.vercel.app](https://clashless.vercel.app) (unofficial, runs on sample data for now)
- Suggests the right courses (retakes, curriculum, elective packages), shows prerequisites and course difficulty
- Generates conflict-free section combinations and ranks them by your preferences (free days, latest class, daily load)
- Exports to the advisor as text or PNG, and to your calendar as `.ics`; works offline as a PWA
- React 18, strict TypeScript, Vite, Tailwind CSS, zustand, zod, Web Worker
- Tested with Vitest and Testing Library, plus Playwright end-to-end tests on desktop and phone with axe accessibility checks; CI on GitHub Actions

### Furniture ERP database (CMPE 351)
A PostgreSQL database for a furniture manufacturer with three warehouses.
- Requirements, business rules, ER diagram; normalization to 3NF/BCNF with SQL checks for lossless joins and dependencies
- A year of generated sample data, 20 business queries, views (including an updatable view `WITH CHECK OPTION`)
- Stored procedures, triggers and functions that enforce the business rules, with a breaking test for each rule
- Roles with least-privilege grants and row-level security
- Concurrency experiments (lost update, deadlock, write skew) across isolation levels, and index tuning with `EXPLAIN ANALYZE` on 300,000 rows
- Extras: monthly partitioning, a materialized view with window-function analytics, a `pg_dump`/`pg_restore` round trip, and a small C client using parameterized queries

### Strict CSV parser with LLM-seeded fuzzing (CMPE 411)
A strict CSV parser in Python, tested with property-based fuzzing (Hypothesis) where an LLM supplies the seed inputs.
- 148 tests
- Mutation analysis with mutmut: 94.3 % mutation score, every non-equivalent mutant killed
- CI on Python 3.10 – 3.14 with GitHub Actions
- 10-page project report

> The source code of these projects is in private repositories; the two course projects stay private as the courses require.

## Contact

- LinkedIn: [Sidar Ürey](https://www.linkedin.com/in/sidar-%C3%BCrey-7663013a3/)
- Email: [sidarurey@gmail.com](mailto:sidarurey@gmail.com)
