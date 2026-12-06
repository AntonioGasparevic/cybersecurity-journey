# DNS

DNS (Domain Name System) is the **phone book of the internet**: it translates a
**name → IP address**. You type `tryhackme.com`, DNS returns the IP behind it.
(The reverse direction, IP → name, exists too and is called *reverse DNS*, but
the main job is name → IP.)

- Sits on **layer 7** (application)
- Uses **UDP on port 53**, and **TCP on port 53 as a fallback** (for large
  responses or zone transfers)

## Record types

| Record | What it does |
|--------|--------------|
| `A` | Name → IPv4 address |
| `AAAA` | Name → IPv6 address |
| `CNAME` | Makes a name an **alias** of another name (e.g. `www.example.com` is an alias for `example.com`; the alias points to the main name) |
| `MX` | Specifies the mail server responsible for the domain's mail |

## Tools

- `nslookup domain-name.com` – shows the IP for a name
- `dig domain-name.com <TYPE>` – more powerful; query specific record types, e.g.
  `dig example.com MX`

## Pentest relevance

DNS enumeration is one of the first phases of an attack.

- **Subdomain discovery:** companies often have `admin.`, `dev.`, `vpn.`
  subdomains – each is a possible attack surface, found systematically.
- **Zone transfer (AXFR):** a DNS server should only hand its full record list to
  other authorised DNS servers. If misconfigured, it hands it to **anyone**,
  dumping all hosts of the domain at once. A classic misconfiguration finding.
