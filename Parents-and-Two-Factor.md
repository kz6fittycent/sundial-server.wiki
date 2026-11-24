# Parents and Two-Factor

On the main page, open **Parents → Logins and passwords**.

<img src="images/parents.png" width="480" alt="The Parents page">

- **Add or remove a parent.** A removed parent is signed out everywhere. You can't remove yourself; another parent has to.
- **Change my password.** Your other devices are signed out.

These logins are separate from the ones on the child's computer.

## Two-factor sign-in

Optional, and separate for each parent. Signing in then also needs a code from an authenticator app.

1. Open **Two-factor sign-in** and enter your password.
2. Scan the QR code, then enter the code the app shows.
3. Keep the 8 recovery codes somewhere safe. Each works once, in place of a code.

<img src="images/two-factor.png" width="480" alt="Setting up two-factor sign-in">

## From the command line

On the server, for a forgotten password or a lost phone:

```sh
sudo sundial-server passwd NAME
sudo sundial-server passwd NAME --delete
sudo sundial-server two-factor-off NAME
```

Deleting the last login opens setup again.
