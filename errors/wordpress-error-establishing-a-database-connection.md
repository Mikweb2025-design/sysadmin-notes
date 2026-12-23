# WordPress: “Error establishing a database connection”

> WordPress could not connect to the database. Either the credentials in `wp-config.php` are wrong, the database service is not running or is overloaded, or the database is damaged.

Example:

```
[29-Nov-2026 09:14:02 UTC] WordPress database error Can't connect to MySQL server on 'localhost' (111) for query SELECT option_value FROM wp_options WHERE option_name = 'siteurl' LIMIT 1 made by require('wp-blog-header.php'), require_once('wp-load.php'), require_once('wp-config.php'), require_once('wp-settings.php')
```

## Common causes

- Wrong values for `DB_NAME`, `DB_USER`, `DB_PASSWORD` or `DB_HOST` in `wp-config.php`, for example after a migration or password change.
- MariaDB/MySQL is stopped, has crashed or was killed by the OOM killer.
- Too many simultaneous connections (`max_connections`) or a full disk on the database server.
- The database user has no privileges on the database, or the host grant does not match.
- Damaged tables or files, or an update that left the database half-done.

## How to check

Is the database service running?:

```bash
systemctl status mariadb
```

Does login work with the values from wp-config.php?:

```bash
mysql -u DBUSER -p -h localhost DBNAME -e 'SELECT 1;'
```

Which credentials does WordPress use (without password)?:

```bash
grep -E "DB_(NAME|USER|HOST)" /var/www/html/wp-config.php
```

Check the database from WordPress, plus disk space:

```bash
wp db check --path=/var/www/html; df -h /var/lib/mysql
```

## Fix

1. Start the service: `systemctl restart mariadb`, then look for the cause in the journal (`journalctl -u mariadb -n 50 --no-pager`).
2. Compare `DB_NAME`, `DB_USER`, `DB_PASSWORD` and `DB_HOST` in `wp-config.php` with the real values; for a server on another host or port set `DB_HOST` as `host:port`.
3. Check or reset privileges, for example `GRANT ALL ON dbname.* TO 'dbuser'@'localhost';`.
4. Under overload check `max_connections` and RAM; on a full disk free up space.
5. For damaged tables add `define('WP_ALLOW_REPAIR', true);` to `wp-config.php`, open `/wp-admin/maint/repair.php` and remove the line afterwards.
6. If the cause stays unclear, restore a backup.

## FAQ

**Does the error affect only the front end or /wp-admin too?**

Often both. If only /wp-admin shows “One or more database tables are unavailable”, tables are damaged. WordPress's repair tool then helps.

**Is the database lost after this error?**

Normally not. The error only says the connection fails. Still, back up the data first (`mysqldump`) before repairing or changing privileges.

---
More detail, related guides and tools: **[daniele-michelin.com/en/errors/wordpress-error-establishing-a-database-connection/](https://daniele-michelin.com/en/errors/wordpress-error-establishing-a-database-connection/)**
