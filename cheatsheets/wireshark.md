# Wireshark

Wireshark does what tcpdump does, but **graphically**. Each packet appears in a
list; click one and it is broken down into its **OSI layers** (MAC = layer 2, IP
= layer 3, TCP/UDP = layer 4, payload on top) – encapsulation you can click
through.

Typical workflow: capture on a server with **tcpdump** (`-w capture.pcap`),
download the file, open it in Wireshark, and search it with **display filters**
(below).

## TCP

A TCP connection starts with the **3-way handshake**: `SYN` → `SYN-ACK` → `ACK`.
Filter the flags with `tcp.flags.syn == 1`, `tcp.flags.ack == 1`.

```
tcp.flags.syn==1 and tcp.flags.ack==1 and tcp.window_size > 1024
```

This finds **real SYN-ACK responses** from legitimate connections. In a **SYN
flood** (a DoS attack) the flood packets often have a very small window size,
while real connections have a larger negotiated one – so this is a **heuristic to
tell real connections from flood packets**.

**Important:** `tcp.window_size` is a **flow-control** value – how many bytes the
receiver can buffer before needing an acknowledgement. It does **not** indicate
whether a handshake succeeded.

## ARP

ARP (Address Resolution Protocol) resolves an **IP address → MAC address** on the
**local network** (MAC gets you across the local net).

| Filter | Matches |
|--------|---------|
| `arp.opcode == 1` | Request ("who has this IP?") |
| `arp.opcode == 2` | Reply ("I do, here is my MAC") |
| `arp.duplicate-address-detected` | Possible ARP poisoning |

**ARP poisoning / spoofing:** an attacker sends fake ARP replies claiming the
gateway's IP belongs to the attacker's MAC. Victims then send all their traffic
through the attacker = man-in-the-middle. The same IP suddenly showing two
different MACs is the giveaway.

## HTTP

- `http.request.method == "POST"` – filter for POST requests (logins, forms)
- `frame contains "login"` – search the **contents** of all packets for a string
  (very useful against plaintext protocols like FTP, Telnet, POP3)

## DHCP

Filter by message type (maps to DORA):

| Filter | Step |
|--------|------|
| `dhcp.option.dhcp == 3` | Request |
| `dhcp.option.dhcp == 5` | ACK |
| `dhcp.option.dhcp == 6` | NAK (rejected) |

DHCP options:
- `12` = hostname
- `50` = requested IP address
- `51` = IP lease time
- `61` = client's MAC address

`dhcp.option.hostname contains "keyword"` finds devices by name.

## NBNS

NBNS (NetBIOS Name Service) is an older Windows protocol that resolves **local
hostnames → IP** – comparable to DNS, but for NetBIOS names on a local Windows
network. Runs over UDP port 137.

- `nbns.name contains "keyword"` – find hosts by name

**Pentest relevance:** NBNS (and LLMNR) are vulnerable to **poisoning**. If a
Windows host can't resolve a name via DNS, it broadcasts "does anyone know this
name?". An attacker using **Responder** answers "I do!", the victim then connects
to the attacker and sends its authentication, leaking the **NetNTLMv2 hash**.

### What the NetNTLMv2 hash is for
Windows does not send the password itself; it sends a cryptographic value derived
from the password (a "fingerprint"). An attacker who captures it can either:
1. **Crack it offline** (Hashcat / John the Ripper) by trying passwords until one
   produces the same value → recovers the plaintext password.
2. **NTLM relay** it in real time to another server to authenticate as the victim
   without ever knowing the password.

## Kerberos

Kerberos is the default authentication service in Windows **Active Directory**
domains. Instead of sending the password to every service, a client gets
**tickets** from the **KDC** (Key Distribution Center) and uses those to
authenticate.

| Filter | Field / meaning |
|--------|-----------------|
| `kerberos.CNameString contains "keyword"` | CNameString = **username** |
| `kerberos.CNameString and !(kerberos.CNameString contains "$")` | Only **user** accounts – computer accounts end in `$` |
| `kerberos.pvno == 5` | pvno = protocol version (5 = Kerberos v5) |
| `kerberos.realm contains ".org"` | realm = domain name (usually uppercase) |
| `kerberos.SNameString == "krbtgt"` | SNameString = service name; `krbtgt` issues tickets |

**Pentest relevance (concepts for later):**
- **Kerberoasting** – request service tickets and crack them offline for service
  account passwords.
- **AS-REP roasting** – targets accounts with pre-authentication disabled.
- **Golden Ticket** – whoever has the `krbtgt` key can issue any ticket and
  control the whole domain. That is why `krbtgt` is so sensitive.
