# ERROR 1213 (40001): Deadlock found when trying to get lock; try restarting transaction

> Two or more transactions each hold a lock that the other one needs, so none can continue. InnoDB detects the cycle, rolls back one transaction (the victim) and returns 1213 to it. The other transaction goes on. The error is normal under load and is meant to be retried.

Example:

```
ERROR 1213 (40001): Deadlock found when trying to get lock; try restarting transaction
SQLSTATE[40001]: Serialization failure: 1213 Deadlock found when trying to get lock; try restarting transaction
```

## Common causes

- Two transactions update the same rows or tables in opposite order, for example one locks row A then B, the other B then A.
- Long transactions hold locks for a long time, because the app does other work or waits for input between statements.
- Missing indexes on the `WHERE` or `JOIN` columns of an `UPDATE` or `DELETE`, so InnoDB locks many more rows than needed.
- `SELECT ... FOR UPDATE` on ranges in `REPEATABLE READ` takes gap locks, and concurrent inserts into the same gap block each other.
- Foreign keys and triggers lock additional rows in other tables, so a simple statement touches more than it seems.

## How to check

Report of the latest deadlock from InnoDB:

```bash
mysql -e "SHOW ENGINE INNODB STATUS\G" | sed -n '/LATEST DETECTED DEADLOCK/,/WE ROLL BACK/p'
```

Are all deadlocks written to the error log?:

```bash
mysql -e "SHOW VARIABLES LIKE 'innodb_print_all_deadlocks'"
```

Current isolation level:

```bash
mysql -e "SHOW VARIABLES LIKE '%isolation%'"
```

Open transactions and locked rows:

```bash
mysql -e "SELECT trx_id, trx_state, trx_started, trx_rows_locked, trx_query FROM information_schema.innodb_trx"
```

## Fix

1. Treat 1213 (SQLSTATE 40001) as retryable: repeat the whole transaction, not just the failed statement, a few times with a short random pause. Frameworks often have a setting for it.
2. Access tables and rows in the same order in every code path, for example always update by ascending id.
3. Keep transactions short. Do no network calls or other slow work between `BEGIN` and `COMMIT`, and commit as early as possible.
4. Add indexes on the columns used by `UPDATE`, `DELETE` and locking reads, so that fewer rows get locked.
5. To see every deadlock and not only the latest one, set `innodb_print_all_deadlocks = ON`. It can be changed at runtime with `SET GLOBAL`. The details then go to the error log.
6. `READ COMMITTED` reduces gap locking and can lower the number of deadlocks. With binary logging it requires `binlog_format=ROW`, so test it before changing the isolation level.

## FAQ

**Is a deadlock a bug in MySQL?**

No. It is a normal result of concurrent transactions and InnoDB resolves it on purpose by rolling back one of them. It cannot be avoided completely, it can only be made rare, so the application has to be able to retry.

**What is the difference to error 1205, lock wait timeout?**

A deadlock is a cycle that InnoDB detects at once and resolves. With 1205 a transaction merely waited longer than `innodb_lock_wait_timeout` (50 seconds by default) for a lock that another transaction holds. That is a long-lock problem, not a cycle.

---
More detail, related guides and tools: **[daniele-michelin.com/en/errors/mysql-error-1213-deadlock-found/](https://daniele-michelin.com/en/errors/mysql-error-1213-deadlock-found/)**
