# ERROR 1146 (42S02): Table '...' doesn't exist

> The server cannot find a table with exactly this name in the database the query uses. Most often it is the wrong database, a typo or different upper and lower case, or a table that was never created because a migration or import did not finish.

Example:

```
ERROR 1146 (42S02): Table 'appdb.orders' doesn't exist
PHP Fatal error: Uncaught mysqli_sql_exception: Table 'appdb.wp_options' doesn't exist
```

## Common causes

- The connection uses a different database than expected, or none at all, so the unqualified table name points to the wrong place.
- The name does not match exactly. On Linux table names are case-sensitive by default (`lower_case_table_names=0`), and apps with a table prefix (for example `wp_`) fail when the prefix differs.
- The table was never created: a migration failed halfway, the import stopped at an error, or the app runs against a database from another environment.
- The dump was restored into another database, or only partly.
- Data files (`.ibd` or `.frm`) were copied by hand instead of using a dump. The server's data dictionary does not know such tables, and the message may read `doesn't exist in engine` (error 1932).

## How to check

Which databases exist?:

```bash
mysql -e "SHOW DATABASES"
```

Where does a table with this name exist? (all schemas):

```bash
mysql -e "SELECT table_schema, table_name FROM information_schema.tables WHERE table_name LIKE '%orders%'"
```

Case sensitivity of table names (0 = case-sensitive, typical on Linux):

```bash
mysql -e "SHOW VARIABLES LIKE 'lower_case_table_names'"
```

Errors at startup or import in the server log:

```bash
journalctl -u mariadb -u mysql --since '1 day ago' --no-pager | grep -iE 'table|corrupt|InnoDB' | tail -n 20
```

## Fix

1. Select the right database with `USE appdb;` or qualify the name as `appdb.orders`, and check which database name the app configuration uses.
2. Match the name exactly, including case and prefix. `SHOW TABLES LIKE 'ord%';` lists the candidates.
3. If the table was never created, run the migration or import the schema again and make sure the import finishes without error: `mysql appdb < dump.sql`.
4. Do not use copied `.ibd` files as a backup. Restore from a dump or a physical backup tool (mariabackup, Percona XtraBackup). A single orphaned file can only be brought back with the transportable tablespace procedure (`ALTER TABLE ... DISCARD TABLESPACE` and `IMPORT TABLESPACE`) on a table created with the identical definition.
5. For `doesn't exist in engine` restore the table from a backup. Attempt any recovery only on a copy of the data directory.
6. Do not try to fix case problems by changing `lower_case_table_names` on a running system. On MySQL 8.0 it can only be set when the data directory is initialized. Fix the name in the code instead.

## FAQ

**The table is there in the file listing, why does MySQL not see it?**

For InnoDB, a file in the data directory is not enough. The table must also be registered in the server's data dictionary. Tables that were copied as files are not, which is why a dump or a proper backup tool is the way to move them.

**It worked on my Mac or Windows machine, but not on the server.**

Those systems treat table names case-insensitively by default, Linux does not. A query for `Orders` finds `orders` there, but not on a Linux server. Use the exact lowercase name everywhere.

---
More detail, related guides and tools: **[daniele-michelin.com/en/errors/mysql-error-1146-table-doesnt-exist/](https://daniele-michelin.com/en/errors/mysql-error-1146-table-doesnt-exist/)**
