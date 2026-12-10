# How It Works

- The child's computer opens a TLS WebSocket to the server's `/link` and keeps it open. It sends its status about every 15 seconds and after each change.
- After pairing, it signs in with a random token. The server keeps only the token's SHA-256.
- With a self-signed certificate, the pairing code carries the start of the certificate's fingerprint (80 bits), and the computer connects to no other certificate.
- The computer accepts only parent overrides and limits, and logs them as "via server".

Files are in `/var/lib/sundial-server` (the `.deb`, the `.rpm`, or built from source; `--dir` changes it) or `/var/snap/sundial-server/common/data` (the snap). Purging the `.deb` deletes them.

| File | Contents |
|---|---|
| `hosts.json` | Computers, their last status and waiting changes |
| `admins` | Parent logins (argon2 hashes) |
| `two-factor.json` | Two-factor keys, and hashes of the recovery codes |
| `sessions.json` | Sign-ins, as hashes that can't be used to sign in |
| `server.toml` | Optional settings, below |
| `tls/` | Certificate and key |
| `control.sock` | Command line connection (root only) |

The status includes window and page titles, the same as on the child's computer.

## Settings

`server.toml` is optional. Restart the server after changing it (`sudo systemctl restart sundial-server`, or `sudo snap restart sundial-server` for the snap).

| Setting | Default | Meaning |
|---|---|---|
| `listen` | `0.0.0.0:8461` | Address and port |
| `trusted_proxy` | none | Address of your own reverse proxy, if you run one. It needs a publicly trusted certificate and must send `X-Forwarded-For`, which is believed only from this address. |

## Sign-in

- Passwords are stored as argon2 hashes. 5 wrong tries from one address lock it out for 15 minutes, and 10 wrong two-factor codes lock that login's codes for 15 minutes.
- Two-factor codes are the usual 30-second ones (RFC 6238), and each works once.
- A sign-in ends after 30 days, on sign-out, when the password changes, or when the login is removed.
- The computer sends a hash made from its machine id, so pairing it again replaces its entry.

## Versions

`x.y.z`. Releases count in threes: 0.1.0, 0.1.1, 0.1.2, then 0.2.0. Sundial and Sundial Server update separately; if their protocol versions differ, the computer says to update both.
