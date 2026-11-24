# Getting Started

Run the server on a computer that stays on. The snap is in the candidate channel for now:

```sh
sudo snap install sundial-server --channel candidate
```

It starts by itself. Open `https://<server>:8461/` **from your home network**. The browser warns once, because the certificate is self-signed.

## Setup

The first visit opens setup. It's open only until the first login exists, and only to visitors on the home network.

1. **Parents.** Make your login (at least 8 characters). The next page says which login is yours; add the other parent there.
   <img src="images/setup-welcome.png" width="480" alt="Setup: make a login for yourself">
   <img src="images/setup-parents.png" width="480" alt="Setup: your login, and adding another parent">
2. **Away from home.** Router steps for using it from anywhere; see [[Remote Access]]. You can skip this.
3. **Computers.** A pairing code; see [[Adding a Computer]].

To sign in later, use the same address. You stay signed in for 30 days, through updates and restarts. Next: [[Parents and Two-Factor]].
