# FATAL: role "..." does not exist

> PostgreSQL has no role (user) with exactly this name in the cluster you connected to. Very often the name was not typed at all: `psql` without `-U` takes the name of the operating system user, and on a fresh install only the role `postgres` exists.

Example:

```
psql: error: connection to server on socket "/var/run/postgresql/.s.PGSQL.5432" failed: FATAL:  role "deploy" does not exist
```

## Common causes

- `psql` or the app connects without a user name, so the OS user name is used (for example `deploy` or `www-data`), and no role with that name was created.
- Typo or wrong case. Role names are case-sensitive when they were created in quotes (`"App"` is not `app`).
- Wrong cluster or server. Debian and Ubuntu can run several clusters on different ports (5432, 5433), and the role exists in another one, or in another container.
- In Docker, `POSTGRES_USER` only takes effect when the data directory is initialized for the first time. With an existing volume the old roles stay.
- After a restore from `pg_dump` the roles are missing, because a dump of one database does not contain roles.

## How to check

Existing roles in the cluster:

```bash
sudo -u postgres psql -c '\du'
```

Roles and whether they may log in:

```bash
sudo -u postgres psql -Atc "SELECT rolname, rolcanlogin FROM pg_roles ORDER BY 1"
```

Which OS user and which PGUSER does the client use?:

```bash
id -un; echo "PGUSER=$PGUSER"
```

Which clusters and ports run on this host? (Debian/Ubuntu):

```bash
pg_lsclusters
```

## Fix

1. Connect as the administrator and look at the existing roles: `sudo -u postgres psql`, then `\du`.
2. Create the missing role: `CREATE ROLE deploy LOGIN PASSWORD 'strong-password';`, or from the shell `sudo -u postgres createuser --pwprompt deploy`.
3. Give the role a database to work in: `CREATE DATABASE appdb OWNER deploy;`. Without `-d` `psql` also tries a database with the same name as the user, which leads to `FATAL: database "deploy" does not exist` next.
4. Name the user explicitly in the connection: `psql -U app -d appdb -h localhost`, or set `PGUSER`, or put the user in the connection string of the app.
5. Check which cluster you reach: `pg_lsclusters` shows ports, and `-p 5433` selects another one. In Docker verify the user with `docker exec` and `\du`.
6. After a restore, bring the roles along: `pg_dumpall --roles-only` on the source and import the result on the target before restoring the data.

## FAQ

**Why does it work with sudo -u postgres psql?**

That command runs `psql` as the OS user postgres, so the role `postgres` is used, and it exists on every cluster. The error appears as soon as another OS user starts `psql` without `-U`.

**Is a role the same as a user?**

Since PostgreSQL 8.1 users and groups are both roles. A role with the `LOGIN` attribute is a user. `CREATE USER` is just `CREATE ROLE ... LOGIN`, so the error message always says role.

---
More detail, related guides and tools: **[daniele-michelin.com/en/errors/postgresql-fatal-role-does-not-exist/](https://daniele-michelin.com/en/errors/postgresql-fatal-role-does-not-exist/)**
