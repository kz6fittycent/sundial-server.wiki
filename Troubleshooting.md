# Troubleshooting

## A computer shows as offline

Check that it is awake and on a network, then look at Sundial's log there for `server link`.

## "This is not the server that was paired"

The server's certificate changed, for example after its data was deleted. Run `sudo sundial unpair`, then add the computer again. If you didn't change anything, check that the address really leads to your server.

## "Wrong or expired code"

Make a new code. They last 15 minutes and work once.

## "This computer is no longer paired"

It was removed on the server, or it was paired again and the wrong entry was removed. Run `sudo sundial unpair`, then add it again.

## "Too many tries"

Wait 15 minutes. To reset a password, run `sudo sundial-server passwd NAME`. For a lost phone, use a recovery code or run `sudo sundial-server two-factor-off NAME`.

The lockout counts addresses. If devices at home reach the server through its public name, the router may make them all look like one; a local DNS record for that name avoids it.

## Setup says "Open this page from your home network"

Setup accepts only visitors on the home network. If you use a reverse proxy, set `trusted_proxy` ([[How It Works]]). Or make the first login with `sudo sundial-server passwd NAME`.

## Server log

`sudo journalctl -u sundial-server -n 50` (`.deb` or `.rpm`), or `sudo snap logs sundial-server -n 50` (snap)
