# DHCP

DHCP (Dynamic Host Configuration Protocol) automatically assigns a device an IP
address (and usually the gateway and DNS server too) when it joins a network.
Without an IP a device cannot communicate, and nobody wants to configure one by
hand on every network.

- Runs over **UDP**
- **Server on port 67**, **client on port 68**
- Uses UDP (not TCP) because the device has **no IP yet**, so it cannot complete
  a TCP handshake; UDP is connectionless and works without an existing address.

## The process: DORA

1. **Discover** – the client **broadcasts** to the whole network: "is there a
   DHCP server?" (broadcast, because it does not know the server yet)
2. **Offer** – the server responds and offers a **free IP address**
3. **Request** – the client replies: "yes, I'll take the offered IP"
4. **Acknowledge** – the server confirms: "ok, that IP is now yours"

Mnemonic: **DORA** = Discover, Offer, Request, Acknowledge.

## Addresses during the process

- **`0.0.0.0`** = the client's **source** address, used because it has **no IP
  yet**.
- **`255.255.255.255`** = the **broadcast (destination)** address, used because
  the client does not know the server's real address yet.

So: source `0.0.0.0` (I have no address), destination `255.255.255.255` (I'm
calling everyone).

## Pentest relevance

The process is trust-based: the client believes the **first** server that
answers.

- **Rogue DHCP server:** an attacker puts their own DHCP server on the network,
  answers faster, and assigns itself as the victim's gateway and DNS. All of the
  victim's traffic then runs through the attacker (man-in-the-middle).
- **DHCP starvation:** an attacker requests masses of IPs until the pool is
  empty and real devices can no longer get an address (a form of DoS).
