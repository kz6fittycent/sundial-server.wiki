# How It Works

- The child's computer opens a TLS WebSocket to the server's `/link` and keeps it open. It sends its status about every 15 seconds and after each change.
- After pairing, it signs in with a random token. The server keeps only the token's SHA-256.
- With a self-signed certificate, the pairing code carries the start of the certificate's fingerprint (80 bits), and the computer connects to no other certificate.
- The computer accepts only parent overrides and limits, and logs them as "via server".

| File (in `/var/lib/sundial-server`) | Contents |
|---|---|
| `hosts.json` | Computers, their last status and waiting changes |
| `admins` | Parent logins (argon2 hashes) |
| `tls/` | Certificate and key |
| `control.sock` | Command line connection (root only) |

The status includes window and page titles, the same as on the child's computer.

## Versions

`x.y.z`, with the patch number going up to 9 before the minor number goes up. Sundial and Sundial Server update separately; if their protocol versions differ, the computer says to update both.
