# ICMP

ICMP (Internet Control Message Protocol) is a **layer 3** (network layer)
protocol. It carries no user data, only **control and status messages**, e.g.
"host unreachable". Two common tools use it:

## ping

```
ping <ip-address> -c <count>
```

Sends ICMP "echo request" packets and measures whether (and how fast) a reply
comes back. `-c 4` sends exactly 4 packets. Used to check whether a host is
alive.

## traceroute

```
traceroute <site/ip-address>
```

Shows the **path** to the target – every hop (router) along the way. Useful to
see which hops your traffic passes through.

## Link to Nmap

Nmap's `-sn` scan (host discovery) uses ICMP in the same way as `ping` to check
which hosts are alive.
