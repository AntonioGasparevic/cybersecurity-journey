# tcpdump

tcpdump is a **packet sniffer**: a command-line tool that reads the network
traffic passing through a network interface. Unlike Nmap (which finds live hosts
and open ports), it shows the **actual contents** of the packets on the wire.

- Written in C, uses the **libpcap** library (Unix). On Windows the equivalent is
  **Npcap** (the successor to the older WinPcap).
- Needs **root**: reading the raw traffic of the whole interface requires
  low-level hardware access that the OS only grants to root (same reason Nmap's
  `-sS` needs root). A normal user can only see their own program's traffic.

Because Telnet, FTP and POP3 send everything in plaintext, tcpdump can reveal
credentials and message contents directly in the traffic.

## Options

| Option | What it does |
|--------|--------------|
| `-i <interface>` | Which interface to listen on (`ip a s` lists available interfaces) |
| `-w file.pcap` | Save captured packets to a file (open later in Wireshark) |
| `-r file.pcap` | Read a saved capture file back in |
| `-n` | Disable name resolution → show **IP addresses instead of hostnames** |
| `-nn` | Additionally show **port numbers instead of service names** (e.g. `80` not `http`) |
| `-v` / `-vv` / `-vvv` | More and more detail in the output |

Capturing requires root, e.g. `sudo tcpdump -i eth0`.

## Filters

Filters can be combined with `and`, `or`, `not`.

| Filter | Matches |
|--------|---------|
| `host <ip>` | Traffic to/from that host |
| `src host <ip>` / `dst host <ip>` | Only source / only destination |
| `src port <nr>` / `dst port <nr>` | By port (e.g. `port 53` for DNS) |
| `ip`, `ip6`, `tcp`, `udp`, `icmp` | By protocol |

Examples:
- `tcpdump -i eth0 host 10.10.10.5` – only traffic to/from that host
- `tcpdump -i eth0 tcp and port 80` – only HTTP traffic
- `tcpdump -i eth0 -w capture.pcap` – capture to a file for Wireshark
