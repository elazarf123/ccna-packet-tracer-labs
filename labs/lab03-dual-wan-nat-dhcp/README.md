# Lab 03: Dual WAN failover with PAT and DHCP

A remote site router with two uplinks: a satellite link as the primary path and a cellular link as the backup. The router hands out addresses to the site LAN with DHCP, translates traffic leaving the satellite link with PAT, and fails over to cellular on its own using a floating static route.

Built in Cisco Packet Tracer on Cisco 2911 routers and 2960 switches.

## Topology

```
   SITE LAN 192.168.10.0/24                                   HQ LAN 192.168.20.0/24

 PC1 (DHCP) ──┐                  WAN1 satellite 100.64.0.0/30
              │                 G0/1 .2 ─────────────── .1 G0/1
            [SW1]── G0/0 [SITE-RTR]                         [CLOUD] G0/0 ──[SW2]── PC2 192.168.20.10
                     .1         G0/2 .2 ─────────────── .1 G0/2
                                  WAN2 cellular 10.200.0.0/30
```

| Device | Interface | Address | Role |
|---|---|---|---|
| SITE-RTR | G0/0 | 192.168.10.1/24 | LAN gateway, DHCP server, NAT inside |
| SITE-RTR | G0/1 | 100.64.0.2/30 | WAN1 satellite (primary), NAT outside |
| SITE-RTR | G0/2 | 10.200.0.2/30 | WAN2 cellular (backup) |
| CLOUD | G0/0 | 192.168.20.1/24 | HQ LAN gateway |
| CLOUD | G0/1 | 100.64.0.1/30 | Satellite carrier side |
| CLOUD | G0/2 | 10.200.0.1/30 | Cellular carrier side |
| PC1 | NIC | DHCP (.11) | Site device |
| PC2 | NIC | 192.168.20.10/24 | HQ server stand-in |

**Design notes**
- The satellite link uses 100.64.0.0/10 (carrier-grade NAT space), as satellite internet providers commonly do.
- The cellular link models a private cellular network (private APN): the carrier routes the site subnet to HQ, so no NAT is needed there.
- CLOUD stands in for both carriers and HQ to keep the lab small.

## What it shows

- **DHCP server on the router:** excluded range, pool, default gateway and DNS handed to clients.
- **Default route plus floating static:** primary default with AD 1, backup with AD 10.
- **PAT (NAT overload):** the whole LAN shares the router's one WAN address.
- **Automatic failover:** taking the primary link down installs the backup route with no config change.
- **Neighbor discovery:** CDP and LLDP to confirm cabling before configuring.

## Key configuration

SITE-RTR (full configs in [`configs/`](configs/)):
```
ip dhcp excluded-address 192.168.10.1 192.168.10.10
ip dhcp pool SITE-LAN
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1
 dns-server 192.168.20.10
!
interface GigabitEthernet0/0
 ip nat inside
interface GigabitEthernet0/1
 ip nat outside
!
access-list 1 permit 192.168.10.0 0.0.0.255
ip nat inside source list 1 interface GigabitEthernet0/1 overload
!
ip route 0.0.0.0 0.0.0.0 100.64.0.1
ip route 0.0.0.0 0.0.0.0 10.200.0.1 10
```

## Verification

<!-- Replace each block below with your own output from Packet Tracer. -->

**DHCP leases** (`show ip dhcp binding`)
```
IP address       Client-ID/              Lease expiration        Type
                 Hardware address
192.168.10.11    0005.5E85.B348           --                     Automatic
```
PC1 got the first address after the excluded range (.1 to .10).

**Normal state: default route via the satellite link** (`show ip route`)
```
Gateway of last resort is 100.64.0.1 to network 0.0.0.0

     10.0.0.0/8 is variably subnetted, 2 subnets, 2 masks
C       10.200.0.0/30 is directly connected, GigabitEthernet0/2
L       10.200.0.2/32 is directly connected, GigabitEthernet0/2
     100.0.0.0/8 is variably subnetted, 2 subnets, 2 masks
C       100.64.0.0/30 is directly connected, GigabitEthernet0/1
L       100.64.0.2/32 is directly connected, GigabitEthernet0/1
     192.168.10.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.10.0/24 is directly connected, GigabitEthernet0/0
L       192.168.10.1/32 is directly connected, GigabitEthernet0/0
S*   0.0.0.0/0 [1/0] via 100.64.0.1
```

**PAT translations after PC1 pings PC2** (`show ip nat translations`, captured during `ping -t`, first lines of 39)
```
Pro  Inside global     Inside local       Outside local      Outside global
icmp 100.64.0.2:138    192.168.10.11:138  192.168.20.10:138  192.168.20.10:138
icmp 100.64.0.2:139    192.168.10.11:139  192.168.20.10:139  192.168.20.10:139
icmp 100.64.0.2:140    192.168.10.11:140  192.168.20.10:140  192.168.20.10:140
icmp 100.64.0.2:141    192.168.10.11:141  192.168.20.10:141  192.168.20.10:141
...
icmp 100.64.0.2:176    192.168.10.11:176  192.168.20.10:176  192.168.20.10:176
```
Every ping from PC1 (inside local 192.168.10.11) leaves as the router's satellite address (inside global 100.64.0.2), told apart by its ICMP ID. That is PAT.

`show ip nat statistics` after the first pings:
```
Total translations: 0 (0 static, 0 dynamic, 0 extended)
Outside Interfaces: GigabitEthernet0/1
Inside Interfaces: GigabitEthernet0/0
Hits: 10  Misses: 12
Expired translations: 12
```
Twelve translations were built and had already timed out, which confirms PAT on the satellite link.

**After shutting G0/1: backup route installed** (`show ip route`)
```
Gateway of last resort is 10.200.0.1 to network 0.0.0.0

     10.0.0.0/8 is variably subnetted, 2 subnets, 2 masks
C       10.200.0.0/30 is directly connected, GigabitEthernet0/2
L       10.200.0.2/32 is directly connected, GigabitEthernet0/2
     192.168.10.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.10.0/24 is directly connected, GigabitEthernet0/0
L       192.168.10.1/32 is directly connected, GigabitEthernet0/0
S*   0.0.0.0/0 [10/0] via 10.200.0.1
```
The satellite connected route is gone, and the AD 10 floating route has taken over.

**Trace from PC1 during failover** (`tracert 192.168.20.10`)
```
  1   0 ms      0 ms      0 ms      192.168.10.1
  2   *         0 ms      0 ms      10.200.0.1
  3   0 ms      0 ms      0 ms      192.168.20.10
```
Hop 2 is the cellular carrier side. After `no shutdown` on G0/1, the default route returned to `[1/0] via 100.64.0.1`.

## How a remote site chooses its uplink

The router has two default routes configured, and it installs only the one with the lowest administrative distance (AD). The satellite route is a normal static route with AD 1, so it wins and all traffic goes out G0/1. The cellular route was set with AD 10, which makes it a floating static route: it stays out of the routing table while the satellite route is there.

When I shut down G0/1, the satellite connected route disappeared, so its default route could no longer be used, and the AD 10 cellular route moved into the table on its own (`[10/0] via 10.200.0.1`). The trace from PC1 confirmed hop 2 changed to the cellular side. When I brought G0/1 back up, the AD 1 route returned and traffic moved back to the satellite link.

Traffic out the satellite link uses PAT, so the whole LAN shares the router's one WAN address. The cellular link models a private carrier network that routes the site subnet to HQ, so it needs no NAT.

One limit: a floating static route only reacts when the link actually goes down. If the satellite link stays up but stops passing traffic, the router would keep using it. In production, IP SLA tracking pings through the link and pulls the route when the pings fail.

## Troubleshooting notes

- PCs showing 169.254.x.x meant DHCP never answered: check the PC is set to DHCP, the pool exists and G0/0 is up.
- No NAT translations usually means `ip nat inside` and `ip nat outside` are missing or swapped, or the ACL wildcard is wrong. `show access-lists` hit counts show whether traffic matches.
- If failover works but pings fail, the far end has no return route to the site subnet over the backup path.
- A floating static only reacts when the primary route disappears. If the link stays up but the provider stops passing traffic, IP SLA tracking is needed to pull the primary route.

## Files

- `week3-lab.pkt`: Packet Tracer file
- `configs/SITE-RTR.txt`, `configs/CLOUD.txt`: final router configs
- `LAB-STEPS.md`: step-by-step build guide
