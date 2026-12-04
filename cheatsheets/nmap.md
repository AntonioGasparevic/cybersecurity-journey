# Nmap

Nmap is a tool pre-installed on Linux that scans a network for live hosts, open
ports and the services behind them. It is usually the first step when exploring
a target (enumeration).

## Scan types

| Flag | Name | What it does |
|------|------|--------------|
| `-sS` | Stealth SYN | Crafts the SYN packet itself (raw socket) and sends it, but does **not** complete the TCP handshake (SYN only). Requires **root**, because crafting raw packets is only allowed for root. |
| `-sT` | TCP Connect | Completes the full TCP handshake. It tells the operating system "I want a connection" (`connect()`), which **any user** can do – so **no root** needed. |
| `-sU` | UDP | Sends UDP packets (connectionless, no handshake). If an ICMP error comes back, the port is closed; if nothing comes back, it is open or filtered. Slow and unreliable. |
| `-sn` | Host discovery | Only checks whether a **host is alive** (ping), does **not scan ports**. Answers "who is even there?". |

## Ports

- `-p 8080,50051` – only selected ports (no spaces between the numbers)
- `-p-` – all 65535 ports
- `--top-ports 100` – the 100 most common ports

## Detection

- `-sV` – service version: finds out which software and version runs on a port
- `-O` – OS detection (capital O!): guesses the target's operating system
- `-A` – all at once: version, OS, default scripts and traceroute

## NSE (Nmap Scripting Engine)

NSE scripts are written in **Lua** and automate checks. They live in
`/usr/share/nmap/scripts/` and belong to categories (`default`, `safe`, `vuln`,
`auth`, `discovery` …).

- `-sC` – shorthand for `--script=default`, loads all default scripts
- `--script=<name or category>` – targeted selection, e.g. `--script=vuln` or `--script=http-title`
- `--script-updatedb` – rebuilds the script database after a new script is added (previously from svn.nmap.org, now outdated → official Nmap GitHub)

Useful scripts:

| Script | What it does |
|--------|--------------|
| `http-title` | Grabs the title of a web page on an HTTP port (quick overview) |
| `ftp-anon` | Checks whether an FTP server allows anonymous login (a common misconfiguration) |
| `ssh-hostkey` | Shows a server's host keys. Note: the host key is the server's **public** key (it identifies the server to you) – it gives no access. |
| `smb-os-discovery` | Reads OS and hostname via SMB |
| `http-enum` | Searches a web server for known directories and files |
| `--script=vuln` | Runs all scripts in the vuln category (known vulnerabilities) |

## Timing

`-T0` to `-T5`: six levels. The higher, the faster and more aggressive.
Too aggressive = the target notices something is wrong and you get detected
faster.

## Output

- `-oN file.txt` – normal, human-readable (same as on screen)
- `-oG file.txt` – grepable, one host per line, easy to filter with `grep`
- `-oX file.xml` – XML, for other tools
- `-oA basename` – all three formats at once (`.nmap`, `.gnmap`, `.xml`)

## Evading firewalls / IDS

- `--data-length 25` – appends random bytes to the packets to fool the firewall.
  Only works against simple signature-based firewalls, because it only changes
  size/content – not the behaviour (many half-open connections, many ports,
  always the same source IP). Behaviour-based systems still detect the scan.
