Lab 01: Two-Site Static Routing in Packet Tracer
Two LANs joined by a point-to-point router link, with static routing and step-by-step fault isolation.
Topology
![Packet Tracer topology](topology.png)
```
PC1 ── SW1 ── R1 (G0/0)        R1 (G0/1) ════ R2 (G0/1)        R2 (G0/0) ── SW2 ── PC2
       192.168.10.0/24              10.0.0.0/30                     192.168.20.0/24
```
Device	Interface	IP address	Notes
R1	G0/0	192.168.10.1/24	Gateway for LAN 1
R1	G0/1	10.0.0.1/30	Link to R2
R2	G0/0	192.168.20.1/24	Gateway for LAN 2
R2	G0/1	10.0.0.2/30	Link to R1
PC1	Fa0	192.168.10.10/24	GW 192.168.10.1
PC2	Fa0	192.168.20.10/24	GW 192.168.20.1
Hardware: 2x Cisco 2911 routers, 2x Catalyst 2960 switches, 2x PCs.
Cabling: straight-through for PC to switch and switch to router, crossover for router to router.
Objectives
Configure IOS interfaces with IPv4 addressing
Use a /30 for a point-to-point link
Configure static routes so the two LANs can reach each other
Verify with `show` commands, `ping` and `tracert`
Isolate a connectivity fault hop by hop
Configuration
R1
```
hostname R1
interface g0/0
 ip address 192.168.10.1 255.255.255.0
 no shutdown
interface g0/1
 ip address 10.0.0.1 255.255.255.252
 no shutdown
ip route 192.168.20.0 255.255.255.0 10.0.0.2
```
R2
```
hostname R2
interface g0/0
 ip address 192.168.20.1 255.255.255.0
 no shutdown
interface g0/1
 ip address 10.0.0.2 255.255.255.252
 no shutdown
ip route 192.168.10.0 255.255.255.0 10.0.0.1
```
Both configs were saved with `write memory`.
Verification
```
R1#show ip interface brief
Interface              IP-Address      OK? Method Status                Protocol
GigabitEthernet0/0     192.168.10.1    YES manual up                    up
GigabitEthernet0/1     10.0.0.1        YES manual up                    up
```
```
C:\>tracert 192.168.20.10
  1   0 ms   0 ms   0 ms   192.168.10.1
  2   0 ms   0 ms   0 ms   10.0.0.2
  3   0 ms   0 ms   0 ms   192.168.20.10
Trace complete.
```
The ping from PC1 to PC2 returned TTL=126: the reply started at 128 and lost 1 at each of the two routers. The first echo timed out while ARP resolved PC2's MAC address.
Troubleshooting
Symptom: PC1 could not ping PC2 (100% loss) and could not ping its own gateway, 192.168.10.1.
Isolation, one hop at a time:
`show ip interface brief` on R1 showed correct IPs, up/up. The router was not the fault.
The fault had to be between PC1 and R1, so I checked PC1's IP configuration. It had no static address.
After fixing PC1, it reached the gateway (TTL 255). Pings to 10.0.0.2 (TTL 254) and 192.168.20.1 also worked, so both routers and both static routes were good.
The last hop, 192.168.20.10, failed. PC2 had the same missing static IP.
After fixing PC2, the end-to-end ping and trace worked.
Root cause: the PCs' static IP settings were never applied.
Lesson: when a host can't reach its own gateway, check the end device's addressing before touching the routers.
Skills shown
IOS CLI · IPv4 addressing and subnetting (/24, /30) · static routing · interface verification · layered, hop-by-hop troubleshooting · ICMP/TTL and ARP behavior
