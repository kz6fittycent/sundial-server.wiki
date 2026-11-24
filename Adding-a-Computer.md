# Adding a Computer

1. Open the **Computers** tab and press **Add a computer**.
2. On the child's computer, run the command shown. **Copy command** copies it, with your server's address:
   ```sh
   sudo sundial pair ADDRESS CODE
   ```
3. The page says when the computer is connected.

<img src="images/add-computer.png" width="560" alt="The one-time pairing code">

The code works once, for 15 minutes, and a new code replaces the old one. After 5 wrong tries, make a new one.

If the server is on port 8461, the address needs no port. Otherwise add it, as in `192.168.1.5:9000`.

## Pairing again

Run `sudo sundial unpair`, then pair with a new code. A computer that says which one it is (a newer Sundial) keeps its entry, its history and any waiting changes. An older one gets a second entry: remove the one that is offline.

## Removing

In the **Computers** tab, press **Remove...**. It shows whether the computer is online and asks first. Then run `sudo sundial unpair` on the child's computer. Its limits stay in force.

<img src="images/computers.png" width="560" alt="The Computers tab">
