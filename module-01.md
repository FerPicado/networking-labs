# Module 1 – Network basics

## What I learned
- The OSI model (7 layers) and the TCP/IP model (4 layers)
- Encapsulation: each layer adds its own header to the data

## Commands I ran

### ip a
What it does: Shows my network interfaces and their addresses.
What I saw:
- `lo` (loopback) with IP 127.0.0.1
- `eth0` with my IP (192.168.160.x/24) and my MAC address (00:0c:29:xx:xx:xx)

### ip route
What it does: Shows the routing table (where my traffic goes depending on the destination).
What I saw: `default via 192.168.160.2` → my default gateway, the VMware virtual router.

### cat /etc/resolv.conf
What it does: Shows which DNS server my machine uses.
What I saw: `nameserver 192.168.160.2` → the same VMware virtual router.

### nslookup google.com
What it does: Asks the DNS server for the IP address of a domain name.
What I saw: google.com resolves to an IPv4 address and an IPv6 address.

### ping -c 4 <ip>
What it does: Sends packets to check if a host is reachable.
What I saw: 4 packets sent, 4 received, 0% packet loss, about 39 ms round-trip time (latency).
`-c 4` means "send 4 packets".

## Key concepts
- Loopback (127.0.0.1): The address a machine uses to talk to itself. Traffic never leaves the machine. Its MAC is 00:00:00:00:00:00 because there is no real network card.
- IP vs MAC (layer 3 vs layer 2): The IP is the final destination and does not change during the trip. The MAC is only for the next hop in the local network, and it changes at every hop.
- Default gateway: The exit door of my network. When my machine doesn't know where a destination is, it sends the packet to the gateway.
- DNS (port 53): The system that translates domain names into IP addresses (google.com → IP). DNS works at layer 7 (application), and port 53 belongs to layer 4 (transport).

## Interesting findings
- My MAC starts with 00:0c:29 → this prefix belongs to VMware, so anyone who sees my MAC can tell I'm using a virtual machine.
- Gateway and DNS server are the same IP → the VMware virtual router does both jobs: it gets me out to the internet and answers DNS questions. Home routers usually do the same.
