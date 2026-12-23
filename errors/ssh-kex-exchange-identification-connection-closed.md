# kex_exchange_identification: Connection closed by remote host

> The TCP connection is established, but the server hangs up before client and server have exchanged their SSH identification strings. The cause is almost always on the server side.

Example:

```
kex_exchange_identification: Connection closed by remote host
```

## Common causes

- Too many simultaneous unauthenticated connections: the `MaxStartups` limit (default `10:30:100`) is reached and sshd drops new connections.
- A protection service such as fail2ban, or a firewall rule, blocks the source IP only after the TCP handshake.
- TCP wrapper rules in `/etc/hosts.deny` forbid the connection (only on builds with support).
- sshd has crashed, is restarting or has a configuration error.
- A proxy, load balancer or NAT device between client and server ends the connection.

## How to check

Check the server log for dropped connections:

```bash
journalctl -u ssh -n 50 --no-pager | grep -iE 'MaxStartups|refused|drop'
```

Effective MaxStartups setting (on the server, as root):

```bash
sshd -T | grep -i maxstartups
```

Check fail2ban bans:

```bash
fail2ban-client status sshd
```

Client view with verbose output:

```bash
ssh -vvv user@server.example.com
```

## Fix

1. Read the logs on the server: lines mentioning "MaxStartups" show that connections are dropped because of the limit.
2. Under brute-force load, use `fail2ban`, restrict access by firewall or VPN and allow key login only, instead of just raising the limit.
3. If legitimate traffic exceeds the limit, raise `MaxStartups` in `/etc/ssh/sshd_config`, check with `sshd -t`, then reload the service.
4. Unban your own IP in fail2ban: `fail2ban-client set sshd unbanip IP`; and check `/etc/hosts.deny`.
5. If sshd crashed, fix the cause using `systemctl status ssh` and the journal.

## FAQ

**Is my key or password wrong?**

No. The message comes before any authentication. Wrong credentials lead to "Permission denied", not to this abort.

**Why does it only happen sometimes?**

A limit such as `MaxStartups` only bites during load peaks, for example scans or parallel scripts. The same connection then works again shortly after.

---
More detail, related guides and tools: **[daniele-michelin.com/en/errors/ssh-kex-exchange-identification-connection-closed/](https://daniele-michelin.com/en/errors/ssh-kex-exchange-identification-connection-closed/)**
