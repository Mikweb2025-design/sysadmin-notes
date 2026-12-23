# ERR_CONNECTION_REFUSED: “This site can’t be reached”

> The target host was reached but actively refused the connection on the requested port (a TCP reset). Usually no service is running there, it listens on a different address, or a filter rejects the connection.

Example:

```
This site can’t be reached
cloud.example.com refused to connect.
ERR_CONNECTION_REFUSED
```

## Common causes

- The web server (nginx, Apache) or the application is stopped or has crashed.
- The service listens only on `127.0.0.1` instead of the public address, or on a different port than expected.
- A firewall rejects the port with REJECT (with DROP you would get a timeout instead).
- Wrong port in the URL, a missing port forward on the router, or the wrong target IP in DNS.
- Local development: `localhost` resolves to `::1` (IPv6) but the server listens on IPv4 only.

## How to check

Test the connection and see the exact error:

```bash
curl -v https://cloud.beispiel.de/
```

Is anything listening on port 80/443 on the server?:

```bash
ss -ltnp | grep -E ':(80|443) '
```

Check the port from outside:

```bash
nc -zv cloud.beispiel.de 443
```

Review firewall rules:

```bash
sudo ufw status verbose; sudo iptables -L -n | head -n 40
```

## Fix

1. Start the service and find the cause in the journal: `systemctl restart nginx`, then `journalctl -u nginx -n 50 --no-pager`.
2. Fix the bind address: `listen 80;` or `listen 443 ssl;` in nginx; for applications use `0.0.0.0` instead of `127.0.0.1` if it must be reachable from outside.
3. Open the port in the firewall, for example `ufw allow 443/tcp`, and with cloud providers check the security group as well.
4. Check the router port forward and the A/AAAA records in DNS: do they point to the right IP?
5. When testing local servers, use `127.0.0.1` instead of `localhost`, or bind the service to IPv6 too.
6. As a visitor: try another network or mobile data, and turn off VPN and proxy.

## FAQ

**How is it different from ERR_CONNECTION_TIMED_OUT?**

With “refused” the target answers immediately and says no. With “timed out” nothing answers at all, usually because a filter silently drops packets or the host is unreachable.

**Is the problem on my side or on the server?**

If the site works from another network or device, the cause is your device or network (proxy, VPN, hosts file). If it fails everywhere, it is the server or its firewall.

---
More detail, related guides and tools: **[daniele-michelin.com/en/errors/err-connection-refused-site-cant-be-reached/](https://daniele-michelin.com/en/errors/err-connection-refused-site-cant-be-reached/)**
