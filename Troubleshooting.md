# Troubleshooting

## A computer shows as offline

Check that it is awake and on a network, then look at Sundial's log there for `server link`.

## "This is not the server that was paired"

The server's certificate changed, for example after its data was deleted. Run `sudo sundial unpair`, then add the computer again. If you didn't change anything, check that the address really leads to your server.

## "Wrong or expired code"

Make a new code. They last 15 minutes and work once.

## "This computer is no longer paired"

It was removed on the server. Run `sudo sundial unpair`, then add it again.

## "Too many tries"

Wait 15 minutes. To reset a password, run `sudo sundial-server passwd NAME`.
