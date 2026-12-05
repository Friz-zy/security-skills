# Database Migrations

Use for schema or data changes made by Flyway, Liquibase, Alembic, ORM tools,
or direct migration scripts. Follow the selected database and project's workflow.

## Before Execution

- Identify database endpoint, environment, schema or tenant, current migration
  state, selected revisions, execution identity, and expected data changes.
- Review generated SQL or scripts before applying. Inspect drops, truncation,
  rewrites, constraints, lock duration, transaction boundaries, and large updates.
- Treat migration-tool plugins and application startup/import hooks as executable
  code. A migration inspection command may load more than the displayed SQL.
- Check newly introduced migration tools through `supply-chain-security-check`.
  Test changed behavior in an approved sandbox with synthetic or sanitized data.
- Check compatibility with application versions that may run during rollout.
  Prefer staged expand/backfill/contract changes when needed for compatibility.

## Recovery and Authorization

- For destructive or difficult-to-reverse changes, establish a practical
  recovery method and who can execute it before applying.
- Distinguish a down migration, forward correction, and backup restoration.
  A rollback script does not prove that lost data can be recovered.
- Do not copy production data into a test environment to simplify validation.
- A request to generate or review a migration does not authorize production
  execution. Reuse valid authorization when the exact execution was requested.
- Obtain informed scoped authorization for material destructive or production
  effects not already covered, and retain project/runtime approval gates.
- Keep credentials and connection strings out of scripts, command history,
  reports, and diagnostic output; use the Core credential reference.

## Apply and Verify

- Use the designated deployment or migration channel and narrow target scope.
- Inspect the tool's migration state and transaction behavior before retrying
  an uncertain or interrupted run. Do not assume the previous attempt rolled back.
- Verify schema/data invariants and relevant application behavior, using existing
  project checks and bounded queries appropriate to the change.
- Report applied revisions, partial completion, recovery actions, and remaining
  uncertainty. Preserve evidence without exposing customer data.

## Tool Documentation

Consult the selected migration tool and database's official documentation when
transactional DDL, lock behavior, online migration support, or recovery semantics
are material. Do not assume these properties are shared across engines.
