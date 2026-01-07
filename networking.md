# Networking (THM Notes)

## Quick mental model
- **IP** = host address
- **Port** = service entry point
- **Protocol** = rules (TCP/UDP)
- **DNS** = name → IP
- **HTTP/S** = web traffic
- **ICMP** = reachability (ping)

## TCP vs UDP
- **TCP**: reliable, handshake → good for web/ssh  
  - Why: ordered delivery, retransmits
- **UDP**: fast, no handshake → good for DNS/VoIP  
  - Why: low overhead

## Common ports
- `22` SSH (remote shell)
- `53` DNS (name lookup)
- `80/443` HTTP/HTTPS (web)
- `139/445` SMB (Windows file sharing)
- `3389` RDP (Windows remote desktop)

## Identify your host
```bash
ip a
```
- Why: view interfaces + IPs.

```bash
ip r
```
- Why: view routes/default gateway.

## Connectivity checks
```bash
ping -c 4 10.10.10.10
```
- Why: basic reachability + latency via ICMP.

```bash
traceroute 10.10.10.10
```
- Why: see path/hops; where it dies.

```bash
mtr 10.10.10.10
```
- Why: continuous traceroute + packet loss.

## DNS
```bash
nslookup example.com
```
- Why: quick A/AAAA lookup.

```bash
dig example.com +short
```
- Why: clean output for scripting.

```bash
dig @10.10.10.53 example.com
```
- Why: query a specific DNS server.

## Socket testing / banner checks
```bash
nc -nv 10.10.10.10 80
```
- Why: check if port is open; sometimes grabs banners.

```bash
nc -nlvp 4444
```
- Why: start a listener (often for reverse shells).

```bash
curl -I http://10.10.10.10
```
- Why: fetch headers; quick service fingerprint.

## Packet capture
```bash
sudo tcpdump -i tun0 -nn
```
- Why: watch traffic; `-nn` avoids DNS/port name resolution.

```bash
sudo tcpdump -i eth0 -nn port 53
```
- Why: filter to interesting traffic (DNS here).

## HTTP proxying (Burp-style)
```bash
export http_proxy=http://127.0.0.1:8080
export https_proxy=http://127.0.0.1:8080
```
- Why: send tool traffic through an intercepting proxy.

## Quick subnet notes
- `/24` = 256 IPs (x.x.x.0–255)  
- `/16` = 65,536 IPs  
- Why: helps scope scans + pivots.