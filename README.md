# Hi, I'm Sidar Ürey 👋

Computer Engineering student at **İstanbul Bilgi University**, based in İstanbul, Türkiye.
I'm interested in Python, TypeScript, software testing and databases.

## Skills

- **Languages:** Python, TypeScript, SQL
- **Web:** React, Vite, Tailwind CSS
- **Testing:** pytest, Hypothesis (property-based testing), mutmut (mutation testing), Vitest, Playwright
- **Databases:** PostgreSQL (PL/pgSQL triggers, functions, views), ER modelling, normalization
- **Tooling:** Git, GitHub Actions (CI)

## Featured projects

> Both projects are course work and kept in private repositories, as the courses require.

### Strict CSV parser with LLM-seeded fuzzing (CMPE 411)
A strict CSV parser in Python, tested with property-based fuzzing (Hypothesis) where an LLM supplies the seed inputs.
- 148 tests
- Mutation analysis with mutmut: 94.3 % mutation score, every non-equivalent mutant killed
- CI on Python 3.10 – 3.14 with GitHub Actions
- 10-page project report

### Furniture ERP database (CMPE 351)
A PostgreSQL database for a furniture manufacturer with three warehouses.
- Requirements, business rules and ER diagram; normalization to 3NF/BCNF, with SQL scripts that check lossless joins and dependencies
- Generated sample data covering a full year, with a script that checks its volumes and business rules
- 20 business queries, five views (including an updatable view `WITH CHECK OPTION`)
- Triggers for the stock ledger, order status flow, pricing and auditing, plus guard triggers and table functions

## Contact

- LinkedIn: [Sidar Ürey](https://www.linkedin.com/in/sidar-%C3%BCrey-7663013a3/)
- Email: [sidarurey@gmail.com](mailto:sidarurey@gmail.com)
