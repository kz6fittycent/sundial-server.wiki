# Getting Started

A snap and a setup wizard are planned. For now, build from source (see the README) and run the server on a computer that stays on:

```sh
sudo sundial-server run
```

Add a login for each parent (at least 8 characters), then open `https://<server>:8461/`:

```sh
sudo sundial-server passwd mom
```

Your browser warns once, because the certificate is self-signed.

<img src="images/sign-in.png" width="360" alt="Parent sign-in form">

To remove a login: `sudo sundial-server passwd mom --delete`. These logins are separate from the ones on the child's computer.
