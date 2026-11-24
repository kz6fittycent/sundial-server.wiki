# Adding a Computer

1. On the parent page, press **Add a computer**.
2. On the child's computer, run the command shown, with your server's address:
   ```sh
   sudo sundial pair ADDRESS CODE
   ```
3. The computer appears on the page within a few seconds.

<img src="images/add-computer.png" width="560" alt="The one-time pairing code">

The code works once, for 15 minutes, and a new code replaces the old one. After 5 wrong tries, make a new one.

If the server is on port 8461, the address needs no port. Otherwise add it, as in `192.168.1.5:9000`.

## Removing

Open **Remove** under Computers on the page, and run `sudo sundial unpair` on the child's computer. Its limits stay in force.

<img src="images/computers.png" width="560" alt="The Computers card">
