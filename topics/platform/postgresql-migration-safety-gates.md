# PostgreSQL migration safety gates: lint, replay and lock rehearsal

## What it is / use when

Run three distinct gates for every new or changed versioned PostgreSQL migration: static SQL checks, replay against a populated previous-release schema, and an isolated concurrency rehearsal. Use for Flyway/Liquibase/raw SQL changes, including agent-generated migrations. An empty database startup test cannot reveal incompatibility with old rows, rolling application versions or existing lock holders.

## Implementation

### 1. Static gate on changed migration files

Install a vetted, pinned Squawk CLI release (2.75.0 is documented in its 2026-12-06 changelog). Verify the actual binary/version and pin its digest or dependency lock; example invocation after provisioning:

~~~bash
squawk --include ban-new-write-restriction \
  src/main/resources/db/migration/V042__account_fk.sql
~~~

Collect changed/new SQL paths from the trusted base-to-head diff using NUL-safe path handling; reject edits/deletions to migrations already deployed. Check only newly proposed files for new violations; baseline legacy violations separately. Keep policy, exclusions and CI outside the agent's write authority. Require a reviewed reason, owner and expiry for waivers. Do not ignore a finding merely to turn CI green.

The opt-in write-restriction rule is useful even for apparently online DDL: a NOT VALID check or foreign key can reject new writes immediately. A static linter cannot infer all existing dependencies, data distributions or the migration runner's transaction behavior.

### 2. Split lock acquisition from validation

Example on ordinary PostgreSQL tables, assuming application compatibility and existing orphan handling have been reviewed:

~~~sql
-- V042: separate committed migration
SET LOCAL lock_timeout = '1s';
SET LOCAL statement_timeout = '5s';
ALTER TABLE payment
  ADD CONSTRAINT payment_account_fk
  FOREIGN KEY (account_id) REFERENCES account(id) NOT VALID;
~~~

~~~sql
-- V043: later transaction, after remediating existing orphan rows
SET LOCAL lock_timeout = '1s';
SET LOCAL statement_timeout = '10min';
ALTER TABLE payment VALIDATE CONSTRAINT payment_account_fk;
~~~

The example assumes each script is wrapped in its own transaction by the runner. Do not group these migrations in one transaction. Validation uses a less restrictive lock than the initial addition; it still consumes database resources and can conflict with other DDL. Review indexing of referencing columns and concurrent writers. Timeouts are illustrative, not production recommendations. Adjust to the observed SLO and workload.

For an ordinary large-table index, use CREATE INDEX CONCURRENTLY outside a transaction block (Flyway: per-script executeInTransaction=false; check actual runner/version). Set session-level timeouts on a dedicated migration connection; reset/dispose it afterwards. A canceled build can leave an invalid index. Inspect pg_index.indisvalid and pg_get_indexdef before deciding on recovery. IF NOT EXISTS is not a validity or definition check. Repair invalid indexes deliberately before retrying; concurrent unique builds have additional enforcement caveats. Partitioned tables need separate version-specific planning.

### 3. Replay the upgrade, not just the fresh schema

Use a disposable PostgreSQL instance matching the deployed major version, required extensions, relevant settings and roles. Apply the last released migration set; seed synthetic representative rows including duplicates, nulls, skew and older data shapes. Use sanitized fixtures only. Apply the exact candidate migrations through the real migration runner with no production credentials.

Test old application against old schema, old application against expanded schema, then new application against expanded schema. Test contract/cleanup migrations only after older consumers are retired. Compare expected rows, constraints, index definitions and validity, privileges and migration-history/checksum state. Test rerun or interruption recovery where appropriate; do not assume every migration can roll back.

### 4. Rehearse contention on an isolated database

Use an independent test session to hold a conflicting lock; e.g., begin a transaction that updates a disposable payment row and leaves the transaction open. In another session run the candidate DDL using the real runner. During the attempt, run a third writer on an unrelated row of the same table. Assert the lock wait ends near the configured bound (allow scheduling tolerance); roll back the lock-holder, inspect actual state, then run a safe retry. For the successful path exercise sustained representative concurrent reads/writes, measuring tail latency and errors during DDL. Capture pg_locks, pg_stat_activity, pg_blocking_pids(pid) and server logs; for concurrent indexes use pg_stat_progress_create_index.

~~~text
candidate SHA + migration checksums + DB major
 -> lint / approved exceptions
 -> replay from release snapshot / compatibility checks
 -> contention test / observed postconditions
 -> reviewed deployment plan / scoped migration identity
~~~

Set lock_timeout on the database connection, not just CI wall time. It bounds each lock acquisition, not total migration time; statement_timeout bounds each statement. Long transactions can hold already-acquired locks. Bound retry count and wall-clock budget, use jitter, and only retry a transient lock failure after checking migration history and partial effects. A timeout does not imply an unchanged database. Never give the coding agent production DDL credentials.

## Evidence and limits

Squawk documents both lock and statement timeout rules and the optional write-compatibility rule. PostgreSQL documentation defines the index failure and recovery behavior. Neither establishes that a linter-approved migration has zero downtime. The three-gate recipe is our proposed composition, not a measured production outcome. Small fixtures cannot predict production scan duration, WAL pressure or replication lag; rehearse at representative scale and use reviewed rollout/monitoring for risky changes.

## Experiment

Take five historical Flyway migrations plus deliberately unsafe variants (blocking index creation, immediate FK validation, new write restriction, invalid index residue and mutated applied checksum). Compare fresh-schema tests alone with the three gates. Record detection by gate, write p95/p99, lock wait, failure recovery, schema equality, CI duration and false blocks. Run in shadow mode before making the gate required.

## Sources

- Squawk changelog: https://github.com/sbdchd/squawk/blob/master/CHANGELOG.md
- CLI: https://squawkhq.com/docs/cli
- Safe migrations: https://squawkhq.com/docs/safe_migrations
- Foreign keys: https://squawkhq.com/docs/adding-foreign-key-constraint
- New write restrictions: https://squawkhq.com/docs/ban-new-write-restriction
- PostgreSQL 18 CREATE INDEX: https://www.postgresql.org/docs/18/sql-createindex.html
- Prior intake candidate: https://encore.dev/articles/test-database-migrations (updated 2026-12-12)

## Related

- [Protected goal-level acceptance contracts](../testing/protected-goal-acceptance-contracts.md)
- [Repository policy and trajectory compliance gates](../ai/repository-policy-compliance-gates.md)
- [Durable agent tool effects and fencing](../ai/durable-agent-tool-effects-and-fencing.md)
