# ERR_CONNECTION_TIMED_OUT: “took too long to respond”

> The connection attempt (TCP handshake) got no answer. Packets are dropped on the way or the target is unreachable, for example because of a firewall DROP, a wrong IP, a network problem or a server that is down.

Example:

```
This site can’t be reached
cloud.example.com took too long to respond.
ERR_CONNECTION_TIMED_OUT
```

## Common causes

- A firewall silently drops packets with DROP: server firewall, cloud security group or router.
- The server is switched off, overloaded, or the network path to it is broken.
- The DNS record points to a wrong or no-longer-used IP address.
- The port is filtered along the way, for example by a corporate network, hotel Wi-Fi or ISP.
- Routing or MTU problems, a hung VPN tunnel or a faulty proxy on the visitor's side.

## How to check

Test the connection with a time limit:

```bash
curl -v --connect-timeout 10 https://cloud.beispiel.de/
```

Is the port open or filtered from outside?:

```bash
nc -zv -w 5 cloud.beispiel.de 443
```

Where does the path break?:

```bash
mtr -rwc 10 cloud.beispiel.de
```

On the server: do packets arrive at all?:

```bash
sudo tcpdump -ni any port 443 and host 198.51.100.7
```

## Fix

1. Check that the IP in DNS is correct (`dig +short cloud.beispiel.de`) and that the server is running and reachable.
2. Open the port on every firewall layer: `ufw allow 443/tcp`, the provider's security group, router rules.
3. Under heavy load, check resources (`uptime`, `free -h`) and restart overloaded services.
4. Check the router's port forward and the fixed IP of the target device.
5. As a visitor: try another network or mobile data, turn off VPN and proxy, restart the device and the router.

## FAQ

**How is it different from ERR_CONNECTION_REFUSED?**

With “timed out” nothing answers, usually because packets are dropped. With “refused” the target answers at once and rejects the connection, which points to a service that is not running or to REJECT.

**Is this a 504 Gateway Timeout?**

No. ERR_CONNECTION_TIMED_OUT happens during connection setup, before any HTTP request. A 504 comes from a server or proxy that was reachable.

---
More detail, related guides and tools: **[daniele-michelin.com/en/errors/err-connection-timed-out-server-took-too-long/](https://daniele-michelin.com/en/errors/err-connection-timed-out-server-took-too-long/)**
