# ERR_CONNECTION_RESET: “The connection was reset”

> The connection was established but then aborted by a TCP RST packet. The reset comes either from the server (crash, limit, wrong service on the port) or from a device in between such as a firewall, proxy or antivirus.

Example:

```
This site can’t be reached
The connection was reset.
ERR_CONNECTION_RESET
```

## Common causes

- The server process crashes while handling the request, or is being restarted.
- A firewall, IDS/IPS or WAF actively cuts connections, for example because of rate limits or rule matches.
- The port does not speak HTTPS, or HTTP and HTTPS are mixed up.
- Antivirus with HTTPS inspection, a proxy or a VPN client interferes with the connection.
- Network problems such as a wrong MTU, flaky Wi-Fi or a faulty router.

## How to check

See the exchange in detail:

```bash
curl -v https://cloud.beispiel.de/
```

Test the TLS handshake directly:

```bash
openssl s_client -connect cloud.beispiel.de:443 -servername cloud.beispiel.de
```

Check server logs for aborts and crashes:

```bash
tail -n 50 /var/log/nginx/error.log; journalctl -p err -n 50 --no-pager
```

On the server: capture RST packets:

```bash
sudo tcpdump -ni any 'tcp port 443 and (tcp[tcpflags] & tcp-rst != 0)'
```

## Fix

1. First look for crashes in the server log and repair or restart the failing service.
2. Review firewall, IPS and WAF rules and rate limits; whitelist legitimate clients that are blocked by mistake.
3. Make sure the service on that port really speaks TLS: `listen 443 ssl;` in nginx.
4. As a visitor: briefly turn off antivirus HTTPS scanning, VPN and proxy, and test from another network.
5. If you suspect MTU, test with `ping -M do -s 1400 example.com` and adjust the MTU value.
6. Disable browser extensions or use an incognito window.

## FAQ

**How is it different from ERR_EMPTY_RESPONSE?**

With ERR_CONNECTION_RESET the connection is aborted abruptly with an RST. With ERR_EMPTY_RESPONSE the server closes the connection normally without sending a single byte of response.

**Why does it only happen with large uploads or downloads?**

Timeouts, size limits in a proxy or WAF, or MTU problems are common causes there. Check limits such as `client_max_body_size` and the logs of the service in front.

---
More detail, related guides and tools: **[daniele-michelin.com/en/errors/err-connection-reset-connection-was-reset/](https://daniele-michelin.com/en/errors/err-connection-reset-connection-was-reset/)**
