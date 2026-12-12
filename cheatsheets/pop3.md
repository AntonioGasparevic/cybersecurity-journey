# POP3

POP3 (Post Office Protocol Version 3) fetches emails from a mail server and
stores them **locally on your device**. By default the mails are then **deleted
from the server** – like a real mailbox: once you take the letter out, the box is
empty.

- Runs on **TCP port 110** (unencrypted)

## POP3 vs IMAP

- **POP3** – downloads mails, then **deletes them from the server**. Good for a
  **single device**. Downside: once one device has fetched a mail, the others no
  longer see it.
- **IMAP** – leaves mails **on the server** and **syncs** them across all
  devices. This is why most people use IMAP today (laptop, phone, tablet show the
  same inbox).

Rule of thumb: POP3 = download and clear (one device). IMAP = keep on server, in
sync everywhere.

## Commands

| Command | What it does |
|---------|--------------|
| `USER` | Send username |
| `PASS` | Send password |
| `STAT` | Number of mails and their total size |
| `LIST` | List each mail with its size |
| `RETR <nr>` | Retrieve / show a specific mail |
| `DELE <nr>` | Delete a mail |
| `QUIT` | End the session |

## Security

- **Port 110 is unencrypted** – username, password and mail contents travel in
  **plaintext**. Anyone sniffing the traffic (e.g. with Wireshark) can read it
  all.
- Encrypted variant: **POP3S on port 995**.
- Because POP3 is text-based, you can connect manually to port 110 (like Telnet)
  and type the commands by hand to enumerate a mailbox if you have credentials.
