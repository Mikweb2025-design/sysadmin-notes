# ERR_SSL_PROTOCOL_ERROR: “This site can’t provide a secure connection”

> Browser and server could not complete a valid TLS handshake because the reply was not valid TLS. The most common server-side cause: the HTTPS port does not run TLS, for instance `listen 443;` without `ssl`.

Example:

```
This site can’t provide a secure connection
cloud.example.com sent an invalid response.
ERR_SSL_PROTOCOL_ERROR
```

## Common causes

- The server answers plain HTTP on the HTTPS port (443), for example `listen 443;` without `ssl` in nginx.
- No certificate, or no matching virtual host for the name (SNI), so the handshake fails.
- Antivirus, firewall or proxy with HTTPS inspection interferes with the connection.
- Problems with QUIC/HTTP3 or the client's local SSL cache.
- A load balancer or CDN in front connects to an origin over HTTPS that only speaks HTTP (or the other way round).

## How to check

Does the port really speak TLS?:

```bash
openssl s_client -connect cloud.beispiel.de:443 -servername cloud.beispiel.de
```

Fetch headers over HTTPS, with error details:

```bash
curl -vI https://cloud.beispiel.de/
```

How is `listen` set in nginx?:

```bash
nginx -T 2>/dev/null | grep -nE 'listen|ssl_certificate'
```

Which service listens on 443?:

```bash
ss -ltnp | grep ':443 '
```

## Fix

1. In nginx set `listen 443 ssl;` (or `listen 443 ssl http2;`) and add `ssl_certificate` and `ssl_certificate_key`, then `nginx -t && systemctl reload nginx`.
2. Create a matching `server` block with a certificate for every hostname, and define a default server for 443.
3. Check intermediate layers: align the origin protocol (HTTP or HTTPS) of the load balancer or CDN with the server.
4. On the visitor's side: turn off antivirus HTTPS scanning, check the system clock, clear the SSL state in Windows, clear the cache.
5. As a test, disable QUIC in the browser (`chrome://flags`, Experimental QUIC protocol) and reload.

## FAQ

**Does clearing the browser cache help?**

Rarely. The cause is usually the server configuration or something in between. First test with curl or `openssl s_client` whether the server itself answers correctly.

**How does it differ from ERR_SSL_VERSION_OR_CIPHER_MISMATCH?**

There, server and client do speak TLS but share no common version or cipher. With ERR_SSL_PROTOCOL_ERROR the reply is already not valid TLS, or the handshake breaks off.

---
More detail, related guides and tools: **[daniele-michelin.com/en/errors/err-ssl-protocol-error-cant-provide-secure-connection/](https://daniele-michelin.com/en/errors/err-ssl-protocol-error-cant-provide-secure-connection/)**
