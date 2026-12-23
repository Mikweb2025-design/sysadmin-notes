# ERROR 1698 (28000): Access denied for user 'root'@'localhost'

> On many Debian and Ubuntu installs the database root account does not log in with a password but through the operating system user (plugin `auth_socket` in MySQL, `unix_socket` in MariaDB). Only the system user root is let in, so `sudo mysql` works and everyone else gets 1698, even with the right password.

Example:

```
ERROR 1698 (28000): Access denied for user 'root'@'localhost'
```

## Common causes

- The account `'root'@'localhost'` uses `auth_socket` or `unix_socket`. The password is never checked, only whether the OS user matches.
- The client runs as a normal OS user without `sudo`, for example `mysql -u root -p` from a login shell.
- A web application, PHP script or phpMyAdmin logs in as root. It runs as `www-data` or similar, so the socket check fails.
- A password was set for root, but the authentication plugin was never changed, so the password has no effect.
- A backup or cron script runs as a non-root user and still uses the root database account.

## How to check

Which plugin does root use?:

```bash
sudo mysql -e "SELECT user, host, plugin FROM mysql.user WHERE user='root'"
```

Does the login work through the socket as OS root?:

```bash
sudo mysql -e "SELECT CURRENT_USER(), VERSION()"
```

Which OS user runs the client?:

```bash
id -un
```

Server version and flavor (MySQL or MariaDB):

```bash
mysql --version
```

## Fix

1. For interactive administration nothing needs to change: `sudo mysql` logs in as database root straight away.
2. For applications do not use root at all. Create a dedicated account: `CREATE USER 'app'@'localhost' IDENTIFIED BY 'strong-password';` and `GRANT ALL PRIVILEGES ON appdb.* TO 'app'@'localhost';`
3. If you need a separate admin account with a password, create one with `GRANT ALL PRIVILEGES ON *.* TO 'admin'@'localhost' WITH GRANT OPTION;` and leave root on the socket. This is safer than giving root a password.
4. If root really must use a password, MySQL: `ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY 'new-password';`. From MySQL 8.4 the plugin `mysql_native_password` is disabled by default, so use `caching_sha2_password` there. MariaDB: `ALTER USER 'root'@'localhost' IDENTIFIED VIA mysql_native_password USING PASSWORD('new-password');`
5. Afterwards test with `mysql -u root -p` without sudo, and update scripts so that they use their own account.

## FAQ

**Is it a problem to leave root on auth_socket?**

No, it is the safer default. There is no root password that could be guessed or leaked, and only the local system root can use the account. Applications should have their own users anyway.

**Why does it work with sudo but not without?**

With `sudo` the operating system user is root, which matches the account. Without it the OS user is someone else, the socket plugin refuses the login and the password is not even looked at.

---
More detail, related guides and tools: **[daniele-michelin.com/en/errors/mysql-error-1698-root-access-denied/](https://daniele-michelin.com/en/errors/mysql-error-1698-root-access-denied/)**
