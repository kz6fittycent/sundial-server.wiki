# Remote Access

On the home network, nothing here is needed.

Setup shows these steps too.

## Now

The server uses a self-signed certificate. To reach it from outside:

1. Give the server a fixed address on your network (a DHCP reservation in the router).
2. In the router, forward an outside TCP port to the server's port **8461**.
3. Use your public address or name with that port, both in the browser and when adding computers.

```
 Internet ──▶ router, outside port 8461 ──▶ server, port 8461
```

The child's computer needs no open port. If it was paired with the server's home address, pair it again with the outside one so it can connect from elsewhere.

## Dynamic DNS

Most home connections' addresses change. A dynamic DNS service gives you a name that follows the change. Many routers have it built in; otherwise follow your provider's instructions.

## Planned: Let's Encrypt

Certificates from Let's Encrypt will use the TLS-ALPN-01 check, so one rule will be enough: outside port **443** to the server's port **8461**. Port 80 won't be needed.
