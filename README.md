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

**Also:** SQL and PL/pgSQL, property-based testing (Hypothesis), mutation testing (mutmut), query tuning with `EXPLAIN`, transactions and concurrency, row-level security

## Featured projects

### [Clashless](https://github.com/sidarurey/Clashless): course schedule planner
Helps İstanbul Bilgi University students build a conflict-free week before registration. **[Try it live](https://clashless.vercel.app)** (unofficial, runs on sample data for now)
- Suggests courses from the curriculum and prerequisites, then ranks section combinations by the student's preferences
- Works offline as a PWA; exports to text, PNG and `.ics`
- React, strict TypeScript and a Web Worker; unit, end-to-end and accessibility tests in CI

### [OmniLog](https://github.com/metezd/OmniLog): team project, game and TV tracker
A six-person FastAPI, Next.js and PostgreSQL app. I am its most active contributor, with 69 merged pull requests.
- Built the embedding-based recommendations and the automatic spoiler detection for reviews
- Hardened it for production: login limits, session revocation, security headers, rate limiting, and a retest with OWASP ZAP
- Raised the CI coverage gate to 90 % and added load tests on the production stack

### [Faturacı](https://github.com/sidarurey/faturaci): VAT reports from Turkish e-invoices
Turns e-Fatura / e-Arşiv XML files into income, expense and VAT reports. Runs fully offline, in Python with no dependencies.
- Handles refunds, withholding, carried-forward VAT and rejected invoices; flags duplicates and totals that don't add up
- Reads all 41 sample invoices in the official UBL-TR packages
- HTML, Excel and CSV output, with a drag-and-drop interface for non-technical users

### [Robin Hood vs linear probing](https://github.com/sidarurey/robin-hood-hashing): hash maps, measured
Two open-addressing hash maps in Java, built to measure what Robin Hood hashing actually buys you.
- At 90 % load the worst successful probe drops from 901 to 51 slots, and an average miss from 50 to 6
- Differential tests against `java.util.HashMap`: 60 seeded runs of 20,000 random operations

### [Furniture ERP database](https://github.com/sidarurey/furniture-erp-database): PostgreSQL
A 23-table database for a manufacturer with three warehouses. Triggers and procedures enforce the business rules.
- A breaking test for every business rule, least-privilege roles and row-level security; built and tested in CI on PostgreSQL 16 and 17
- Reproduced lost updates, deadlocks and write skew; tuned indexes on 300,000 rows with `EXPLAIN ANALYZE`

### [CSV Guard](https://github.com/sidarurey/csv-parser-fuzzing): fuzz-tested CSV parser
A strict CSV parser in Python, tested with property-based fuzzing seeded by LLM-generated inputs.
- 148 tests and a 94.3 % mutation score, with every non-equivalent mutant killed

### POWER: iOS political career simulation (in development)
A solo game project in Swift and SwiftUI. The simulation engine is a separate Swift package with more than 200 automated tests. The code is private until release.

## Contact

- LinkedIn: [Sidar Ürey](https://www.linkedin.com/in/sidarurey/)
- Email: [sidarurey@gmail.com](mailto:sidarurey@gmail.com)
