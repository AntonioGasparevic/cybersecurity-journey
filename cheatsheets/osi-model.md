# OSI Model

The OSI model is a conceptual framework that splits network communication into
**7 layers**. Each layer has one clear job and only talks to the layers directly
above and below it. The point is abstraction: your browser does not need to know
whether data travels over Wi-Fi or cable – it drops the data in at the top and
each layer handles its part.

For a pentester this matters because different attacks target different layers:
ARP spoofing is layer 2, IP spoofing is layer 3, SQL injection is layer 7.
Knowing the layer tells you which tools and attacks apply.

## The 7 layers (top to bottom)

| # | Layer | Job | Examples |
|---|-------|-----|----------|
| 7 | Application | Interface to the user / application | HTTP, FTP, DNS |
| 6 | Presentation | Encoding, encryption, compression | SSL/TLS, ASCII, JPEG |
| 5 | Session | Sets up and maintains sessions between hosts | NFS, RPC |
| 4 | Transport | End-to-end delivery, reliability | TCP, UDP |
| 3 | Network | Routing between different networks | IP, ICMP |
| 2 | Data Link | Delivery within the same local network, framing | MAC addresses, switches |
| 1 | Physical | Physical transmission as signals | cable, radio, 0s and 1s |

**Mnemonic (7 → 1):** All People Seem To Need Data Processing.

## Layer 2 vs layer 3 (key distinction)

- **Layer 2 (Data Link):** delivery **within one local network**, device to
  device on the same segment, using **MAC addresses**. **Switches** work here.
- **Layer 3 (Network):** delivery **between different networks**, using **IP
  addresses**. **Routers** work here.

Rule of thumb: MAC gets you across the local network, IP gets you across the
internet.

## Encapsulation

When data is **sent**, it travels from layer 7 down to layer 1. Each layer wraps
its own information around the data (a header; layer 2 also adds a trailer). This
is **encapsulation**. At the **receiver** it runs in reverse, layer 1 up to 7,
each layer unwrapping its part (**decapsulation**).

This is why in Wireshark you can click a packet and see the layers nested inside
each other: MAC (layer 2), inside it the IP (layer 3), inside that TCP (layer 4),
inside that HTTP (layer 7).

## MAC address

A MAC address identifies a **network interface card**, assigned by the
manufacturer. Example: `a4:c3:f0:85:ac:2b`

- First half (`a4:c3:f0`) = **OUI** (Organizationally Unique Identifier) = the
  **vendor/manufacturer**.
- Second half (`85:ac:2b`) = unique identifier of the individual device.

## Telnet

Telnet (Teletype Network) connects remotely to a terminal via
`telnet <ip-address> <port>`. Default port **23**.

- **Insecure:** sends everything, including passwords, in **plaintext**.
  Replaced by **SSH** (encrypted).
- Useful trick: Telnet can connect to **any TCP port** and speak the protocol by
  hand. Connecting to port 80 and typing `GET / HTTP/1.1` makes the web server
  respond as if you were a browser (banner grabbing / manual service inspection).
