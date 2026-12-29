# Week 3 lab: dual WAN failover, NAT and DHCP

**Time:** about 2 hours. **Tool:** Cisco Packet Tracer. **Covers:** week 3 (CDP/LLDP, routing, NAT) and the DHCP piece left from week 2.

**The story:** a remote site router has two ways out, a Starlink link as the main path and a cellular link as the backup. The site LAN gets its addresses from the router by DHCP. Traffic going out Starlink is translated with PAT. If Starlink drops, a floating static route moves traffic to cellular on its own. By the end you can answer the week 3 question: *how does a remote site choose cellular or Starlink?*

---

## 1. Topology

Start from your week 1 file: open `week1-lab.pkt` and **File > Save As** `week3-lab.pkt`. R1 becomes the site router, R2 becomes the far end.

```
   SITE LAN 192.168.10.0/24                                   HQ LAN 192.168.20.0/24

 PC1 (DHCP) ──┐                    WAN1 "Starlink" 100.64.0.0/30
 PC3 (DHCP) ──┤                 G0/1 .2 ─────────────── .1 G0/1
            [SW1]── G0/0 [SITE-RTR]                         [CLOUD] G0/0 ──[SW2]── PC2 192.168.20.10
                     .1         G0/2 .2 ─────────────── .1 G0/2                     ("HQ server")
                                   WAN2 "Cellular" 10.200.0.0/30
```

| Device | Interface | Address | Role |
|---|---|---|---|
| SITE-RTR (was R1) | G0/0 | 192.168.10.1/24 | Site LAN gateway, DHCP server, NAT inside |
| SITE-RTR | G0/1 | 100.64.0.2/30 | WAN1, Starlink (primary), NAT outside |
| SITE-RTR | G0/2 | 10.200.0.2/30 | WAN2, cellular (backup) |
| CLOUD (was R2) | G0/0 | 192.168.20.1/24 | HQ LAN gateway |
| CLOUD | G0/1 | 100.64.0.1/30 | Starlink side |
| CLOUD | G0/2 | 10.200.0.1/30 | Cellular side |
| PC1, PC3 | NIC | from DHCP | Site devices |
| PC2 | NIC | 192.168.20.10/24, gateway 192.168.20.1 | Stands in for an HQ server |

**Why these addresses:** Starlink hands out addresses from 100.64.0.0/10 (carrier-grade NAT space), so the Starlink link uses that range. The cellular link stands in for a private cellular network (a private APN), where the carrier routes the site's own subnet to HQ without NAT. CLOUD plays both carriers plus HQ so the lab stays small.

**Cabling changes from week 1:**
1. Add one copper cross-over cable: SITE-RTR **G0/2** to CLOUD **G0/2**.
2. Optional: drag in a third PC (PC3) and cable it to SW1. It gives you a second DHCP lease to look at.

---

## 2. Check your cabling with CDP (10 min)

Before you configure anything, confirm which port goes where. This is the habit you want on a real install.

On SITE-RTR:
```
enable
show cdp neighbors
```
Expected (your device names and switch port may differ):
```
Device ID    Local Intrfce   Holdtme    Capability   Platform    Port ID
SW1          Gig 0/0         160        S            2960        Fas 0/1
R2           Gig 0/1         160        R            C2900       Gig 0/1
R2           Gig 0/2         160        R            C2900       Gig 0/2
```
If R2 shows up on different local ports, either move the cables to match the table in step 1, or swap the interface numbers in the commands below to match yours.

---

## 3. Configure CLOUD (10 min)

On R2:
```
enable
configure terminal
hostname CLOUD
no ip route 192.168.10.0 255.255.255.0 10.0.0.1
interface g0/0
 description HQ LAN
 ip address 192.168.20.1 255.255.255.0
 no shutdown
interface g0/1
 description Starlink side
 ip address 100.64.0.1 255.255.255.252
 no shutdown
interface g0/2
 description Cellular private APN side
 ip address 10.200.0.1 255.255.255.252
 no shutdown
exit
ip route 192.168.10.0 255.255.255.0 10.200.0.2
end
write memory
```
- The `no ip route` line removes your week 1 route. If you get "%No matching route to delete", check yours with `show run | include ip route` and remove whatever is there.
- Notice CLOUD only knows the site LAN **through cellular**. Across the public internet (Starlink), nobody routes 192.168.x.x, which is exactly why the site needs NAT on that link.

---

## 4. Configure SITE-RTR interfaces (10 min)

On R1:
```
enable
configure terminal
hostname SITE-RTR
no ip route 192.168.20.0 255.255.255.0 10.0.0.2
interface g0/0
 description Site LAN to SW1
 ip address 192.168.10.1 255.255.255.0
 ip nat inside
 no shutdown
interface g0/1
 description WAN1 Starlink primary
 ip address 100.64.0.2 255.255.255.252
 ip nat outside
 no shutdown
interface g0/2
 description WAN2 Cellular backup
 ip address 10.200.0.2 255.255.255.252
 no shutdown
end
```
Check:
```
show ip interface brief
```
Expected:
```
Interface              IP-Address      OK? Method Status                Protocol
GigabitEthernet0/0     192.168.10.1    YES manual up                    up
GigabitEthernet0/1     100.64.0.2      YES manual up                    up
GigabitEthernet0/2     10.200.0.2      YES manual up                    up
```
All three should read up/up. Then `ping 100.64.0.1` and `ping 10.200.0.1` should both get `!!!!!` (the first may show `.!!!!` while ARP resolves).

---

## 5. DHCP for the site LAN (20 min)

On SITE-RTR:
```
configure terminal
ip dhcp excluded-address 192.168.10.1 192.168.10.10
ip dhcp pool SITE-LAN
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1
 dns-server 192.168.20.10
end
```
- `excluded-address` keeps .1 to .10 out of the pool for the router, switches and anything you address by hand.
- `default-router` is the gateway the PCs will get. If it's wrong, PCs get an address but can't leave the LAN.

On PC1 (and PC3): **Desktop > IP Configuration > DHCP**. Within a few seconds you should see:
```
IPv4 Address ........ 192.168.10.11
Subnet Mask ......... 255.255.255.0
Default Gateway ..... 192.168.10.1
DNS Server .......... 192.168.20.10
```
PC3 gets 192.168.10.12.

Verify on SITE-RTR:
```
show ip dhcp binding
show ip dhcp pool
```
Expected binding (your MAC addresses will differ):
```
IP address       Client-ID/              Lease expiration        Type
                 Hardware address
192.168.10.11    0001.6345.A1B2           --                     Automatic
192.168.10.12    0030.F2C4.88D1           --                     Automatic
```
Remember the four DHCP messages from week 2: Discover, Offer, Request, Ack. In **Simulation** mode, filter on DHCP and click "Renew" on a PC to watch all four.

---

## 6. Default route and floating static (15 min)

On SITE-RTR:
```
configure terminal
ip route 0.0.0.0 0.0.0.0 100.64.0.1
ip route 0.0.0.0 0.0.0.0 10.200.0.1 10
end
```
- The first line is the main default route through Starlink. Static routes have an administrative distance (AD) of **1**.
- The second line adds `10` at the end, which sets its AD to **10**. That makes it a **floating static route**: it stays out of the routing table as long as the AD 1 route is there.

Check:
```
show ip route
```
Expected:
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
Only **one** default route shows, `[1/0]`. The `[1/0]` means AD 1, metric 0. The cellular route is hiding, not missing. Prove it with:
```
show run | include ip route
```
Both lines are there.

---

## 7. PAT (NAT overload) on the Starlink link (20 min)

On SITE-RTR:
```
configure terminal
access-list 1 permit 192.168.10.0 0.0.0.255
ip nat inside source list 1 interface g0/1 overload
end
write memory
```
- `access-list 1` says which inside addresses may be translated (the whole site LAN; 0.0.0.255 is the wildcard for a /24).
- `interface g0/1 overload` translates them all to G0/1's one address, 100.64.0.2, and tells them apart by port number. That's PAT.
- You already marked G0/0 `ip nat inside` and G0/1 `ip nat outside` in step 4. NAT does nothing without both.

Test from PC1: **Desktop > Command Prompt**:
```
ping 192.168.20.10
```
Expect replies with `TTL=126` (two router hops down from 128). The first may time out.

Right away on SITE-RTR:
```
show ip nat translations
```
Expected:
```
Pro  Inside global      Inside local       Outside local      Outside global
icmp 100.64.0.2:1       192.168.10.11:1    192.168.20.10:1    192.168.20.10:1
icmp 100.64.0.2:2       192.168.10.11:2    192.168.20.10:2    192.168.20.10:2
icmp 100.64.0.2:3       192.168.10.11:3    192.168.20.10:3    192.168.20.10:3
icmp 100.64.0.2:4       192.168.10.11:4    192.168.20.10:4    192.168.20.10:4
```
How to read it:
- **Inside local:** PC1's real address.
- **Inside global:** what the outside world sees, the router's Starlink address.
- **Outside local / global:** the server. They match because nothing translates the far end.

Translations time out after about a minute, so ping again if the table is empty. Also look at:
```
show ip nat statistics
show access-lists
```
The ACL line should show matches, and statistics should list G0/1 as outside and G0/0 as inside.

---

## 8. Fail over to cellular (20 min)

This is the part that matters most in the field. Simulate Starlink going down. On SITE-RTR:
```
configure terminal
interface g0/1
 shutdown
end
show ip route
```
Expected change:
```
Gateway of last resort is 10.200.0.1 to network 0.0.0.0
...
S*   0.0.0.0/0 [10/0] via 10.200.0.1
```
The Starlink connected route vanished, so its default route could no longer be used, and the AD 10 route floated in. Nobody touched the config.

From PC1:
```
ping 192.168.20.10
tracert 192.168.20.10
```
Expected trace:
```
  1   0 ms   0 ms   0 ms   192.168.10.1
  2   0 ms   0 ms   0 ms   10.200.0.1
  3   0 ms   0 ms   0 ms   192.168.20.10
```
Hop 2 is now the cellular side. Back on SITE-RTR:
```
clear ip nat translation *
show ip nat translations
```
Ping again and check: **no new translations.** Traffic leaving G0/2 isn't translated because G0/2 isn't an `ip nat outside` interface. CLOUD sends replies back to 192.168.10.11 using its route through 10.200.0.2, just like a private cellular network would.

Bring Starlink back:
```
configure terminal
interface g0/1
 no shutdown
end
show ip route
```
The default returns to `[1/0] via 100.64.0.1`, and new pings create NAT translations again.

---

## 9. LLDP (5 min)

CDP is Cisco-only. LLDP is the open standard, and it's what you'd use to identify a non-Cisco device such as a radio or modem. On both routers:
```
configure terminal
lldp run
end
```
Wait about 30 seconds, then on SITE-RTR:
```
show lldp neighbors
```
You should see CLOUD on Gig0/1 and Gig0/2. If your Packet Tracer version rejects `lldp run`, skip this step and note it in your README.

Save the file: **File > Save** (week3-lab.pkt), and `write memory` on both routers if you haven't.

---

## 10. Say it out loud (5 min)

Answer this without notes, then paste your answer into the README:

> How does a remote site choose between Starlink and cellular?

A good answer: *Both default routes are configured. The router installs the one with the lowest administrative distance, so the Starlink route (AD 1) wins. The cellular route has AD 10, so it floats and only enters the routing table when the Starlink route disappears. Traffic out Starlink gets PAT to the router's one public address. Traffic out the private cellular network doesn't need NAT, because the carrier routes the site subnet to HQ.*

---

## Troubleshooting

| What you see | Likely cause | Check |
|---|---|---|
| PC shows 169.254.x.x | PC not set to DHCP, pool missing, or G0/0 shut down | `show ip dhcp pool`, `show ip interface brief`, PC's IP Configuration |
| PC has an address but can't ping its gateway | Wrong `network` line in the pool, or the PC is on the wrong switch | `show run \| section dhcp` |
| PC pings 192.168.10.1 but not the server, and no NAT translations | `ip nat inside` / `ip nat outside` missing or swapped, or wrong ACL wildcard | `show ip nat statistics`, `show access-lists` (0 matches means the ACL isn't catching traffic) |
| Translations appear but pings still fail | CLOUD's G0/1 is down or misaddressed | On CLOUD: `show ip interface brief` |
| After `shutdown`, no route to the server | Floating route missing or typed without the AD | `show run \| include ip route` |
| Fail-over route is there but pings fail | CLOUD has no route back to 192.168.10.0/24 through 10.200.0.2 | On CLOUD: `show ip route 192.168.10.0` |
| `%Dynamic mapping in use, cannot change` | You edited the NAT line while translations exist | `clear ip nat translation *`, then retry |
| Cellular default route shows all the time | AD on the cellular route is 1 (same as Starlink), so the router load-shares | Remove it and add it back with `10` at the end |
| First ping of every test fails | Normal, ARP is resolving | Ping again |

---

## Stretch goals (if you have time)

**A. Track Starlink, not just the cable.** A real Starlink outage often leaves the Ethernet link up (the dish is powered but has no satellite), so the connected route never disappears and the floating static never kicks in. IP SLA fixes that by pinging the next hop and pulling the route when pings stop. If your Packet Tracer version accepts these commands:
```
configure terminal
ip sla 1
 icmp-echo 100.64.0.1 source-interface g0/1
 frequency 5
exit
ip sla schedule 1 life forever start-time now
track 1 ip sla 1 reachability
no ip route 0.0.0.0 0.0.0.0 100.64.0.1
ip route 0.0.0.0 0.0.0.0 100.64.0.1 track 1
end
```
Test it by going to CLOUD and running `interface g0/1` then `no ip address` (the link stays up but stops answering). After a few seconds, `show track 1` on SITE-RTR reads Down and `show ip route` shows the cellular default. Put the address back on CLOUD to recover.

**B. Lease time.** Add `lease 0 8` under `ip dhcp pool SITE-LAN` for an 8-hour lease, then compare `show ip dhcp binding`.

---

## Tie-in for the router installs

- On an IR1101, run `show ip interface brief` first. Its port names differ from the 2911's, and the cellular modem shows up as its own Cellular interface.
- `show ip route` and `show ip nat translations` are the two commands that tell you which uplink a site is really using and whether its traffic is getting out.
- When you test a failover on site, watch the default route's `[AD/metric]` change and run a trace, just like step 8.
