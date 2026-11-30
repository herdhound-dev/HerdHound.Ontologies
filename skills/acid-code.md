---
name: acid-code
description: Patterns for writing ACID-compliant code across SQL databases, MongoDB/Redis/DynamoDB, Kafka and plain files. Use when writing or reviewing code that writes data, opens transactions, changes database or broker settings, writes migrations, or when a HerdHound ACID rule blocks or warns about an edit.
---

# ACID-compliant code

One business operation is one **unit of work**. Everything it writes, in every store, commits together or not at all.

## Atomicity: all or nothing
- Use a **scoped transaction** so every path commits or rolls back:
  - Python: `with engine.begin() as conn:` / `with transaction.atomic():`
  - C#: `using var tx = await db.Database.BeginTransactionAsync(); ... await tx.CommitAsync();`
  - Java/Spring: `@Transactional`
  - TS: `prisma.$transaction(async tx => ...)`, `knex.transaction(async trx => ...)`
  - Go: `tx, err := db.BeginTx(ctx, nil)` → `defer tx.Rollback()` → `return tx.Commit()`
  - Mongo: `session.withTransaction(...)`
- Never swallow a database error: roll back and rethrow, or return it. No `catch {}`, `except: pass`, or `_ = tx.Commit()`.
- Database plus message broker: use a **transactional outbox**. Never "commit, then publish".
- Files: write a temp file in the same directory, fsync it, then rename it over the target (`os.replace`, `File.Replace`, `Files.move(ATOMIC_MOVE)`, `fs.rename`).

## Consistency: the database enforces invariants
- Express invariants as `NOT NULL`, `UNIQUE`, `CHECK` and `FOREIGN KEY` constraints.
- Never turn checks off (`FOREIGN_KEY_CHECKS=0`, `PRAGMA foreign_keys=OFF`, `DISABLE TRIGGER`, `session_replication_role=replica`). For bulk loads, insert in dependency order or use `DEFERRABLE` constraints.
- Schema and data changes go through **versioned migrations** with a down step. A `NOT VALID` constraint gets validated in a follow-up migration.

## Isolation: no dirty reads, no lost updates
- Use at least `READ COMMITTED`. Never `READ UNCOMMITTED` or `NOLOCK`. Check-then-act logic needs `SERIALIZABLE` with retry, or a lock.
- Don't load a value, change it in code and save it back. Use one of:
  - an atomic statement: `UPDATE t SET n = n - $1 WHERE id = $2 AND n >= $1`, Django `F()`, Mongo `$inc`, Redis `INCRBY`
  - a pessimistic lock: `SELECT ... FOR UPDATE`, `select_for_update()`, `PESSIMISTIC_WRITE`
  - optimistic concurrency: a version column, EF `[ConcurrencyCheck]`, JPA `@Version`, retry on conflict

## Durability: acknowledged means on disk
- Keep durable defaults: `synchronous_commit=on`, `fsync=on`, `innodb_flush_log_at_trx_commit=1`, `sync_binlog=1`, SQLite WAL + `synchronous=FULL`, no `UNLOGGED` tables.
- Mongo: `w: "majority", j: true`. Redis holding real data: `appendonly yes`.
- Kafka producers: `acks=all`, `enable.idempotence=true`. Consumers: commit offsets manually after processing, and make handlers idempotent.

## What HerdHound enforces
- **Blocked:** weakening isolation, durability, delivery or constraint checks, in code, config or a DB CLI.
- **Asks the user:** dropping or weakening constraints in migrations, Redis persistence off, and ad-hoc DML/DDL via `psql`, `mysql`, `sqlcmd`, `sqlite3`, `mongosh` or `redis-cli`.
- **Warns:**
  - manual transactions without commit and rollback
  - autocommit on
  - swallowed DB errors
  - read-modify-write
  - in-place overwrites of state files

If you are blocked and believe the trade-off is right, stop and explain it to the user. Do not look for another spelling. `herdhound harness explain <Concept>` shows the details.
