# Lab 02: VLANs, 802.1Q Trunking & Router-on-a-Stick

Two VLANs are spread across two access switches. 802.1Q trunks carry them between the switches and up to a single router, which routes between the VLANs over tagged subinterfaces. Built in Cisco Packet Tracer.

## Topology

```
              R1 (2911)
              | G0/0  (802.1Q trunk)
              | G0/1
   PC1 ---- SW1 (2960) ---- PC2
  VLAN10     | G0/2         VLAN20
             | G0/1  (802.1Q trunk)
   PC3 ---- SW2 (2960) ---- PC4
  VLAN10                    VLAN20
```

| Link | Side A | Side B | Mode |
|---|---|---|---|
| R1–SW1 | R1 G0/0 | SW1 G0/1 | Trunk (subinterfaces on R1) |
| SW1–SW2 | SW1 G0/2 | SW2 G0/1 | Trunk, native VLAN 99 |
| PC1 | Fa0 | SW1 Fa0/1 | Access VLAN 10 |
| PC2 | Fa0 | SW1 Fa0/2 | Access VLAN 20 |
| PC3 | Fa0 | SW2 Fa0/1 | Access VLAN 10 |
| PC4 | Fa0 | SW2 Fa0/2 | Access VLAN 20 |

## VLANs & Addressing

| VLAN | Name | Subnet | Gateway (R1) |
|---|---|---|---|
| 10 | SALES | 192.168.10.0/24 | 192.168.10.1 (G0/0.10) |
| 20 | ENG | 192.168.20.0/24 | 192.168.20.1 (G0/0.20) |
| 99 | NATIVE | (no hosts; unused native VLAN for trunks) | — |

| Host | IP | Gateway |
|---|---|---|
| PC1 | 192.168.10.11/24 | 192.168.10.1 |
| PC3 | 192.168.10.13/24 | 192.168.10.1 |
| PC2 | 192.168.20.12/24 | 192.168.20.1 |
| PC4 | 192.168.20.14/24 | 192.168.20.1 |

The full device configs are in [`configs/`](configs/).

## Verification

**R1: subinterfaces up**
```
R1#show ip int brief
GigabitEthernet0/0     unassigned      YES unset  up      up
GigabitEthernet0/0.10  192.168.10.1    YES manual up      up
GigabitEthernet0/0.20  192.168.20.1    YES manual up      up
```

**SW1: trunk to SW2**
```
SW1#show interfaces trunk
Port        Mode   Encapsulation  Status     Native vlan
Gig0/2      on     802.1q         trunking   99

Port        Vlans allowed on trunk
Gig0/2      10,20,99
```

**Same-VLAN, across the switch-to-switch trunk (PC1 → PC3)**
```
Reply from 192.168.10.13: bytes=32 time<1ms TTL=128
Packets: Sent = 4, Received = 4, Lost = 0 (0% loss)
```

**Inter-VLAN, routed by R1 (PC1 → PC4)**
```
Request timed out.
Reply from 192.168.20.14: bytes=32 time<1ms TTL=127
Packets: Sent = 4, Received = 3, Lost = 1 (25% loss)
```

**What this shows:**
- **TTL 128 vs 127.** Traffic within the same VLAN is switched at Layer 2, so the TTL stays at 128. Traffic between VLANs takes one routed hop through R1, so the TTL drops to 127. That confirms router-on-a-stick is doing the routing between VLANs.
- **The first inter-VLAN ping timed out** while ARP resolved. PC1 had to ARP for its gateway, and R1 had to ARP for PC4. After that, every ping got a reply.

## Troubleshooting: Native VLAN Mismatch

Right after SW1 was configured, but before SW2 was, SW1 logged:

```
%CDP-4-NATIVE_VLAN_MISMATCH: Native VLAN mismatch discovered on GigabitEthernet0/2 (99), with Switch GigabitEthernet0/1 (1).
%SPANTREE-2-RECV_PVID_ERR: Received BPDU with inconsistent peer vlan id 1 on GigabitEthernet0/2 VLAN99.
%SPANTREE-2-BLOCK_PVID_LOCAL: Blocking GigabitEthernet0/2 on VLAN0099. Inconsistent local vlan.
```

- **Cause:** SW1's end of the trunk used native VLAN 99, while SW2's end was still on the default native VLAN 1.
- **Impact:** CDP flagged the mismatch, and Spanning Tree put VLAN 99 into a blocking state on that port to prevent VLAN leakage and loops.
- **Fix:** I set `switchport trunk native vlan 99` on SW2 Gi0/1. The trunk then came up clean with native VLAN 99 on both ends.
- **Lesson:** the native VLAN has to match on both ends of an 802.1Q trunk. Moving it off VLAN 1 is a standard hardening step, and it has to be done on both sides.

## Skills Demonstrated

- VLAN creation and access-port assignment
- 802.1Q trunking with a non-default native VLAN and a pruned allowed-VLAN list
- Inter-VLAN routing with router-on-a-stick (dot1Q subinterfaces)
- Layer 2 / Layer 3 verification (`show vlan brief`, `show interfaces trunk`, `show ip int brief`, ping with TTL analysis)
- Diagnosing a native VLAN mismatch from CDP and STP log messages
