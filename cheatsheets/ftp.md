# FTP

FTP (File Transfer Protocol) is a protocol for transferring files. It can send
between different systems, uses **binary** and **ASCII** modes, and can be faster
than HTTP under some conditions.

- Default **port 21** (control channel)

## Commands

| Command | What it does |
|---------|--------------|
| `USER` | Send username |
| `PASS` | Send password |
| `RETR` | Retrieve (download) a file |
| `STOR` | Store (upload) a file to the FTP server |

Connect from terminal: `ftp <ip-address>`

## Security

- **Insecure:** like Telnet, FTP sends everything in **plaintext**, including
  username and password. Secure alternatives: **SFTP** and **FTPS** (encrypted).
- **Anonymous login:** many servers allow logging in as user `anonymous` with no
  real password. A very common pentest finding. Nmap's `ftp-anon` script checks
  for exactly this.
