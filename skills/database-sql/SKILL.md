---
name: database-sql
description: Design and review database schemas, SQL, JPA entities and migrations. Use for queries, repositories, transactions or schema changes.
---

# Database and SQL

- Parameterised queries only. Allow-list any dynamic column or sort name.
- Enforce rules in the schema: `NOT NULL`, unique, foreign key, check.
- Change schema through migrations (Flyway or Liquibase). Never edit an applied one.
- Index foreign keys and real filter columns; confirm with `EXPLAIN`.
- Avoid N+1: fetch joins, entity graphs or projections. Page large results.
- Keep transactions short, with no remote calls inside. `@Transactional` is skipped on self-invocation,
  and by default does not roll back on checked exceptions.
- Use optimistic locking (`@Version`) for concurrent updates.
- Money uses `numeric`, timestamps use a time-zone aware type.
- Destructive migrations need a backup and a rollback plan. Ask before running one.
