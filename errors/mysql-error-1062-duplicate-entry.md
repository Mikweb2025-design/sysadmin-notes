# ERROR 1062 (23000): Duplicate entry '...' for key

> The statement would create a second row with a value that must be unique. The key named at the end of the message (`PRIMARY` or the name of a unique index) says which column or column combination collides.

Example:

```
ERROR 1062 (23000): Duplicate entry '42' for key 'orders.PRIMARY'
ERROR 1062 (23000): Duplicate entry 'anna@example.com' for key 'users.email'
```

## Common causes

- A row with the same value already exists in a primary key or `UNIQUE` column, for example the same email address or order number.
- The `AUTO_INCREMENT` counter is behind the highest existing id, typically after rows were inserted with explicit ids or after an import.
- The same insert runs twice: a double click, a retry after a timeout, or two requests that both check first and insert afterwards (race condition).
- The collation treats values as equal that look different. Case-insensitive collations see `Anna` and `anna` as the same value, and many collations ignore trailing spaces.
- `ALTER TABLE ... ADD UNIQUE` fails because the existing data already contains duplicates.

## How to check

Index definitions and AUTO_INCREMENT counter:

```bash
mysql -e "SHOW CREATE TABLE appdb.orders\G"
```

Which row already holds the value?:

```bash
mysql -e "SELECT * FROM appdb.orders WHERE id = 42"
```

Highest id in the table:

```bash
mysql -e "SELECT MAX(id) FROM appdb.orders"
```

Duplicates before adding a unique index:

```bash
mysql -e "SELECT email, COUNT(*) FROM appdb.users GROUP BY email HAVING COUNT(*) > 1"
```

## Fix

1. Decide what should happen with the existing row. If the new data should update it, use `INSERT ... ON DUPLICATE KEY UPDATE`.
2. To skip duplicates, `INSERT IGNORE` works, but it also turns other errors into warnings, so use it only where that is acceptable. `REPLACE` deletes and reinserts the row, which triggers delete side effects and can fail on foreign keys.
3. If the counter is behind, set it above the maximum: `ALTER TABLE orders AUTO_INCREMENT = 1001;` with a value higher than `MAX(id)`. Avoid inserting explicit ids into auto-increment columns.
4. Prevent races by letting the database decide: insert directly and handle error 1062 in the code, instead of `SELECT` first and `INSERT` afterwards.
5. Before adding a unique index, find the duplicates with `GROUP BY ... HAVING COUNT(*) > 1`, merge or delete them and then create the index.
6. If values must differ in case, check the column collation with `SHOW CREATE TABLE` and use a binary or case-sensitive collation. Changing it affects existing data and comparisons, so test first.

## FAQ

**Which column does the key name in the message refer to?**

`PRIMARY` means the primary key. Any other name is the name of a unique index, and `SHOW CREATE TABLE` or `SHOW INDEX FROM tablename` shows which columns belong to it. MySQL 8.0 writes it as `table.index`.

**Is INSERT IGNORE a good way to make the error go away?**

Only if skipping the row is really what you want. It hides the duplicate silently, and it also downgrades other errors such as invalid values to warnings. For updating existing rows `ON DUPLICATE KEY UPDATE` is clearer.

---
More detail, related guides and tools: **[daniele-michelin.com/en/errors/mysql-error-1062-duplicate-entry/](https://daniele-michelin.com/en/errors/mysql-error-1062-duplicate-entry/)**
