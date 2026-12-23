# ERR_EMPTY_RESPONSE: “didn’t send any data”

> The connection was opened and the request sent, but the server closed it without a single byte of response. Usually the backend crashed during the request, or a rule drops the connection on purpose.

Example:

```
This page isn’t working
cloud.example.com didn’t send any data.
ERR_EMPTY_RESPONSE
```

## Common causes

- The backend (PHP-FPM, Node.js, Gunicorn) crashes during the request, for example via segfault or OOM kill.
- nginx closes the connection deliberately with `return 444;`, for instance in a block rule or default server.
- A WAF, a fail2ban-style rule or a reverse proxy drops the connection without answering.
- HTTP and HTTPS are mixed up, or the port belongs to a different service.
- On the visitor's side: a proxy, VPN or antivirus that aborts the connection.

## How to check

Fetch the response with headers:

```bash
curl -vi https://cloud.beispiel.de/
```

Is 444 written to the access log?:

```bash
grep ' 444 ' /var/log/nginx/access.log | tail -n 20
```

Did a process die?:

```bash
journalctl -u php8.3-fpm -n 50 --no-pager; dmesg -T | grep -iE 'segfault|out of memory' | tail
```

Read the nginx error log:

```bash
tail -n 50 /var/log/nginx/error.log
```

## Fix

1. Fix the crash cause from the journal: remove the faulty plugin or module, raise the memory limit, restart the service.
2. Check whether `return 444;` is in the affected `server` config and adjust the rule: `nginx -T | grep -n 444`.
3. Go through WAF and proxy rules and exempt the request if it is blocked by mistake.
4. Make sure the right service listens on that port and the protocol matches the URL (http or https).
5. As a visitor: try another connection and device, and disable VPN, proxy and extensions.

## FAQ

**How is it different from a 502 Bad Gateway?**

With a 502 nginx itself answers with an error page because the backend failed. With ERR_EMPTY_RESPONSE there is no HTTP response at all; the connection is simply closed.

**Why do I see it only on one particular page?**

Probably that exact script path crashes, or a rule matches only that URL. Request the page with curl and look for the timestamp in the error log.

---
More detail, related guides and tools: **[daniele-michelin.com/en/errors/err-empty-response-server-sent-no-data/](https://daniele-michelin.com/en/errors/err-empty-response-server-sent-no-data/)**
