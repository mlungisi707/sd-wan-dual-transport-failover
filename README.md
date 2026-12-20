<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:C026D3,50:701A75,100:0F172A&height=230&section=header&text=SD-WAN%20Dual%20Transport%20Failover&fontSize=50&fontColor=ffffff&fontAlignY=38&desc=Hub-and-branch%20WAN%20with%20GRE%2C%20IKEv2%2FIPsec%20and%20IP%20SLA%20failover&descSize=17&descAlignY=60&animation=fadeIn" width="100%" alt="SD-WAN Dual Transport Failover banner"/>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=3500&pause=900&color=F0ABFC&center=true&vCenter=true&width=780&lines=Dual+transport+GRE+tunnels+over+MPLS+and+Internet;IKEv2%2FIPsec+encryption+on+both+tunnels;IP+SLA+failover+and+failback+verified+in+CML" alt="Typing animation"/>

<br/>

![Cisco CML](https://img.shields.io/badge/Platform-Cisco_CML-C026D3?style=for-the-badge&logo=cisco&logoColor=white)
![IOSv](https://img.shields.io/badge/Devices-IOSv-86198F?style=for-the-badge)
![GRE](https://img.shields.io/badge/Tunnels-GRE-A21CAF?style=for-the-badge)
![IKEv2](https://img.shields.io/badge/Encryption-IKEv2%2FIPsec-701A75?style=for-the-badge)
![IP SLA](https://img.shields.io/badge/Failover-IP_SLA-FB7185?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-9D174D?style=for-the-badge)

</div>

---

## 📌 Overview

This lab builds a hub-and-branch WAN between Hub-1 (the HQ site) and Branch-1 (the branch site). Each site has two connections: a private MPLS provider (Prov-MPLS) and a public Internet provider (Prov-INET). Each provider carries one GRE tunnel between the two sites. The two providers and the two site routers are Cisco IOSv nodes in Cisco Modeling Labs (CML), and the HQ and branch LANs are simulated with loopback interfaces.

Both tunnels are encrypted with IKEv2 and IPsec. The Internet tunnel (Tunnel2) is the primary path, and the MPLS tunnel (Tunnel1) is the backup. An IP SLA probe sends an ICMP echo through Tunnel2 every 5 seconds, and a track object links the result to the primary static route. When the probe fails, that route is removed and the floating static route through Tunnel1 takes over.

The lab tests normal operation, a failure of the Internet link, and recovery. The most important result is that the tunnel interface stayed up/up during the outage, so only the IP SLA probe detected the failure.

**Highlights**

- GRE tunnels over MPLS and Internet, each encrypted with IKEv2 and IPsec (AES-CBC-256, SHA-256, DH group 14)
- IP SLA probe on Tunnel2, with track 10 controlling the primary route
- Floating static backup through Tunnel1 with administrative distance 50
- Failover and failback observed on both Hub-1 and Branch-1, with log, routing and traceroute evidence
- Both providers verified to hold no routes to the private LANs

---

## 01 · 🧭 Network design

![bar](https://img.shields.io/badge/01-NETWORK%20DESIGN-701A75?style=for-the-badge&labelColor=C026D3)

<p align="center">
  <img src="images/01-topology.png" alt="CML topology" width="95%">
</p>
<p align="center"><em>Figure 01 · CML topology showing Hub-1, Branch-1, Prov-MPLS, Prov-INET, and the transport and tunnel subnets.</em></p>

### Addressing

| Device | Interface | IP address | Connected to |
|---|---|---|---|
| Hub-1 | Gi0/0 | 10.10.10.10/24 | Prov-MPLS Gi0/0 |
| Hub-1 | Gi0/1 | 172.16.10.10/24 | Prov-INET Gi0/0 |
| Hub-1 | Loopback100 | 192.168.100.1/24 | HQ LAN |
| Hub-1 | Tunnel1 | 192.168.1.1/24 | Branch-1 over MPLS |
| Hub-1 | Tunnel2 | 192.168.2.1/24 | Branch-1 over Internet |
| Branch-1 | Gi0/0 | 172.16.20.10/24 | Prov-INET Gi0/1 |
| Branch-1 | Gi0/1 | 10.20.20.10/24 | Prov-MPLS Gi0/1 |
| Branch-1 | Loopback200 | 192.168.200.1/24 | Branch LAN |
| Branch-1 | Tunnel1 | 192.168.1.2/24 | Hub-1 over MPLS |
| Branch-1 | Tunnel2 | 192.168.2.2/24 | Hub-1 over Internet |
| Prov-MPLS | Gi0/0, Gi0/1 | 10.10.10.1/24, 10.20.20.1/24 | Hub-1, Branch-1 |
| Prov-INET | Gi0/0, Gi0/1 | 172.16.10.1/24, 172.16.20.1/24 | Hub-1, Branch-1 |

### Lab environment

| Component | Platform |
|---|---|
| Simulator | Cisco Modeling Labs (CML), workbench "High Availability SD-WAN Lab" |
| Routers | 4 × Cisco IOSv (Hub-1, Branch-1, Prov-MPLS, Prov-INET) |
| Site LANs | Loopback interfaces, not real hosts |
| IOS version | Not captured in the screenshots |

---

## 02 · 🔐 Design summary

![bar](https://img.shields.io/badge/02-TUNNELS%20%C2%B7%20IPSEC%20%C2%B7%20IP%20SLA-701A75?style=for-the-badge&labelColor=C026D3)

| Area | Choice |
|---|---|
| Overlay | Two GRE tunnels between Hub-1 and Branch-1. Tunnel1 runs over Prov-MPLS (192.168.1.0/24) and Tunnel2 over Prov-INET (192.168.2.0/24) |
| Encryption | IKEv2 with AES-CBC-256, SHA-256, DH group 14 and a pre-shared key. An IPsec profile is attached to each tunnel with `tunnel protection` |
| Routing | Static only. One specific route per remote LAN, and no default routes |
| Primary path | Route to the remote LAN through Tunnel2, distance 1, linked to track 10 |
| Backup path | Route to the remote LAN through Tunnel1, distance 50 (floating static) |
| Health check | IP SLA 1: ICMP echo from 192.168.2.2 to 192.168.2.1, frequency 5 s, timeout 1000 ms, threshold 1000 ms |
| Providers | Prov-MPLS and Prov-INET hold only their connected routes |
| Tunnel MTU | `ip mtu 1400` and `ip tcp adjust-mss 1360` on the tunnel interfaces |

<details>
<summary><b>Key configuration (secrets removed)</b></summary>

Branch-1 is shown. Hub-1 mirrors it with its own addresses. Keys are replaced with placeholders.

```text
interface Tunnel2
 description GRE over Internet to Hub-1
 ip address 192.168.2.2 255.255.255.0
 tunnel source GigabitEthernet0/0
 tunnel destination 172.16.10.10
 tunnel mode gre ip
 ip mtu 1400
 ip tcp adjust-mss 1360
 tunnel protection ipsec profile IPSEC-PROF
```

```text
crypto ikev2 proposal IKE-PROP
 encryption aes-cbc-256
 integrity sha256
 group 14
crypto ikev2 policy IKE-POL
 proposal IKE-PROP
crypto ikev2 keyring KEYS
 peer HUB-INET
  address 172.16.10.10
  pre-shared-key <PSK>
! The Tunnel1 (MPLS) peer entry is omitted from this excerpt.
crypto ikev2 profile IKE-PROF
 match identity remote address 172.16.10.10 255.255.255.255
 authentication remote pre-share
 authentication local pre-share
 keyring local KEYS
crypto ipsec transform-set TS esp-aes 256 esp-sha256-hmac
 mode transport
crypto ipsec profile IPSEC-PROF
 set transform-set TS
 set ikev2-profile IKE-PROF
```

```text
ip sla 1
 icmp-echo 192.168.2.1 source-ip 192.168.2.2
 threshold 1000
 timeout 1000
 frequency 5
ip sla schedule 1 life forever start-time now
track 10 ip sla 1 reachability

ip route 192.168.100.0 255.255.255.0 192.168.2.1 track 10
ip route 192.168.100.0 255.255.255.0 192.168.1.1 50
```

</details>

> **Note:** all passwords, keys and secrets in this repository are throwaway values for an isolated lab.

---

## 03 · 🧱 Underlay addressing and routes

![bar](https://img.shields.io/badge/03-UNDERLAY%20ADDRESSING%20AND%20ROUTES-701A75?style=for-the-badge&labelColor=C026D3)

### Site routers

<p align="center">
  <img src="images/02-hub1-interfaces-routes.png" alt="Hub-1 interfaces and routes" width="95%">
</p>
<p align="center"><em>Figure 02 · Hub-1 has all interfaces up/up, and static routes to the remote transport subnets and the Branch LAN with no gateway of last resort.</em></p>

<p align="center">
  <img src="images/03-branch1-interfaces-routes.png" alt="Branch-1 interfaces and routes" width="95%">
</p>
<p align="center"><em>Figure 03 · Branch-1 mirrors Hub-1, with its own routes to the Hub transport subnets and the Hub LAN.</em></p>

### Provider routers

<p align="center">
  <img src="images/04-prov-mpls-interfaces-routes.png" alt="Prov-MPLS interfaces and routes" width="95%">
</p>
<p align="center"><em>Figure 04 · Prov-MPLS has only connected and local routes for the two MPLS subnets.</em></p>

<p align="center">
  <img src="images/05-prov-inet-interfaces-routes.png" alt="Prov-INET interfaces and routes" width="95%">
</p>
<p align="center"><em>Figure 05 · Prov-INET has only connected and local routes for the two Internet subnets.</em></p>

---

## 04 · 📡 Underlay reachability and SSH

![bar](https://img.shields.io/badge/04-UNDERLAY%20PINGS%20AND%20SSH-701A75?style=for-the-badge&labelColor=C026D3)

<p align="center">
  <img src="images/06-underlay-ping-ssh-version.png" alt="Underlay pings and SSH version" width="95%">
</p>
<p align="center"><em>Figure 06 · SSH version 2 is enabled on Hub-1, and sourced pings from Hub-1 to Branch-1 succeed 5 of 5 over both the MPLS and Internet subnets.</em></p>

<p align="center">
  <img src="images/07-underlay-ssh-login.png" alt="SSH login across the underlay" width="95%">
</p>
<p align="center"><em>Figure 07 · Hub-1 runs <code>ssh -l admin 10.20.20.10</code> across the MPLS subnet, reaches the Branch-1 prompt, and the session closes after <code>exit</code>. The password prompt is not shown.</em></p>

---

## 05 · 🚇 GRE tunnels

![bar](https://img.shields.io/badge/05-GRE%20TUNNELS-701A75?style=for-the-badge&labelColor=C026D3)

<p align="center">
  <img src="images/08-hub1-gre-tunnels.png" alt="Hub-1 GRE tunnels" width="95%">
</p>
<p align="center"><em>Figure 08 · Both Hub-1 tunnels are up/up with the correct source interface and destination, and both tunnel peers answer 5 of 5 pings.</em></p>

<p align="center">
  <img src="images/09-branch1-gre-tunnels.png" alt="Branch-1 GRE tunnels" width="95%">
</p>
<p align="center"><em>Figure 09 · Both Branch-1 tunnels are up/up with the mirrored source and destination, and both tunnel peers answer 5 of 5 pings.</em></p>

---

## 06 · 🔒 IKEv2 and IPsec

![bar](https://img.shields.io/badge/06-IKEV2%20AND%20IPSEC-701A75?style=for-the-badge&labelColor=C026D3)

### Security associations

<p align="center">
  <img src="images/10-hub1-ikev2-sa.png" alt="Hub-1 IKEv2 sessions" width="95%">
</p>
<p align="center"><em>Figure 10 · Hub-1 has two IKEv2 SAs in READY state, one per provider path, using AES-CBC-256, SHA-256, DH group 14 and pre-shared key authentication.</em></p>

<p align="center">
  <img src="images/11-branch1-ikev2-sa.png" alt="Branch-1 IKEv2 sessions" width="95%">
</p>
<p align="center"><em>Figure 11 · Branch-1 shows the matching two IKEv2 SAs in READY state.</em></p>

### Encrypted traffic counters

<p align="center">
  <img src="images/12-branch1-ipsec-counters.png" alt="IPsec packet counters" width="95%">
</p>
<p align="center"><em>Figure 12 · Branch-1 counters: Tunnel1 stays at 45 in every counter, while Tunnel2 encapsulated packets rise from 3608 to 3748 during a 100-ping test. The rise is 140 in each direction, which is more than the 100 echo requests, so the window also includes other traffic. The screenshots do not show what that other traffic was.</em></p>

---

## 07 · ⏱️ IP SLA and normal state

![bar](https://img.shields.io/badge/07-IP%20SLA%20AND%20NORMAL%20STATE-701A75?style=for-the-badge&labelColor=C026D3)

### The probe

<p align="center">
  <img src="images/13-branch1-ipsla-config-stats.png" alt="IP SLA configuration and statistics" width="95%">
</p>
<p align="center"><em>Figure 13 · The IP SLA probe targets Hub-1's tunnel address (192.168.2.1), returns OK, and shows 298 successes and 0 failures at this point.</em></p>

### Branch-1 in the normal state

<p align="center">
  <img src="images/14-branch1-baseline-track-routes.png" alt="Branch-1 baseline track and routes" width="95%">
</p>
<p align="center"><em>Figure 14 · In the normal state, track 10 is Up and the route to the Hub LAN goes through Tunnel2 (192.168.2.1) with distance 1.</em></p>

<p align="center">
  <img src="images/15-branch1-baseline-traceroute.png" alt="Branch-1 baseline traceroute" width="95%">
</p>
<p align="center"><em>Figure 15 · The traceroute from the Branch LAN to the Hub LAN has a single hop, 192.168.2.1 (Tunnel2).</em></p>

### Hub-1 in the normal state

<p align="center">
  <img src="images/16-hub1-baseline-track-routes.png" alt="Hub-1 baseline track and routes" width="95%">
</p>
<p align="center"><em>Figure 16 · Hub-1 has track 10 Up, and its route to the Branch LAN goes through Tunnel2 (192.168.2.2) with distance 1.</em></p>

<p align="center">
  <img src="images/17-hub1-baseline-traceroute.png" alt="Hub-1 baseline traceroute" width="95%">
</p>
<p align="center"><em>Figure 17 · The traceroute from the Hub LAN to the Branch LAN has a single hop, 192.168.2.2 (Tunnel2).</em></p>

---

## 08 · 🙈 Providers cannot see the LANs

![bar](https://img.shields.io/badge/08-PROVIDERS%20CANNOT%20SEE%20THE%20LANS-701A75?style=for-the-badge&labelColor=C026D3)

<p align="center">
  <img src="images/18-prov-mpls-lan-ping-fails.png" alt="Prov-MPLS cannot reach the LANs" width="95%">
</p>
<p align="center"><em>Figure 18 · Pings from Prov-MPLS to both private LANs fail 0 of 5, as expected.</em></p>

<p align="center">
  <img src="images/19-prov-inet-lan-ping-fails.png" alt="Prov-INET cannot reach the LANs" width="95%">
</p>
<p align="center"><em>Figure 19 · Pings from Prov-INET to both private LANs fail 0 of 5, as expected.</em></p>

---

## 09 · 💥 Failover test: Internet link goes down

![bar](https://img.shields.io/badge/09-FAILOVER%20TEST-701A75?style=for-the-badge&labelColor=C026D3)

### The trigger

<p align="center">
  <img src="images/20-prov-inet-shutdown.png" alt="Prov-INET shutdown" width="95%">
</p>
<p align="center"><em>Figure 20 · Prov-INET Gi0/1, the interface toward Branch-1, is shut down at 15:11:29.735.</em></p>

### Branch-1 during the outage

<p align="center">
  <img src="images/21-branch1-failover-track-sla.png" alt="Branch-1 track and SLA during the outage" width="95%">
</p>
<p align="center"><em>Figure 21 · Branch-1 logs track 10 going from Up to Down at 15:11:34.110, and the SLA returns Timeout. The cumulative statistics show 430 successes and 27 failures. Tunnel2 still shows up/up, so only the IP SLA detects the outage.</em></p>

<p align="center">
  <img src="images/22-branch1-failover-routes-traceroute.png" alt="Branch-1 routes during the outage" width="95%">
</p>
<p align="center"><em>Figure 22 · The Branch route to the Hub LAN becomes the backup 192.168.100.0/24 [50/0] via 192.168.1.1. Ping succeeds 5 of 5, and the traceroute shows the MPLS tunnel hop 192.168.1.1.</em></p>

### Hub-1 during the outage

<p align="center">
  <img src="images/23-hub1-failover-track-routes.png" alt="Hub-1 track and routes during the outage" width="95%">
</p>
<p align="center"><em>Figure 23 · Hub-1's track 10 is Down (Timeout), and its route to the Branch LAN moves to the MPLS tunnel: 192.168.200.0/24 [50/0] via 192.168.1.2.</em></p>

<p align="center">
  <img src="images/24-hub1-failover-traceroute.png" alt="Hub-1 traceroute and ping during the outage" width="95%">
</p>
<p align="center"><em>Figure 24 · From the Hub LAN, the traceroute shows the MPLS tunnel hop 192.168.1.2, and the ping to the Branch LAN succeeds 5 of 5.</em></p>

---

## 10 · 🔁 Failback test: provider recovers

![bar](https://img.shields.io/badge/10-FAILBACK%20TEST-701A75?style=for-the-badge&labelColor=C026D3)

### The recovery

<p align="center">
  <img src="images/25-prov-inet-restore.png" alt="Prov-INET restored" width="95%">
</p>
<p align="center"><em>Figure 25 · Prov-INET Gi0/1 is brought back up with <code>no shutdown</code>, and the interface logs up at 15:23:20.077.</em></p>

### Branch-1 after recovery

<p align="center">
  <img src="images/26-branch1-failback-track-log.png" alt="Branch-1 failback log and track" width="95%">
</p>
<p align="center"><em>Figure 26 · Branch-1 logs track 10 going from Down to Up at 15:23:19.109, and the track is Up again. The earlier Up to Down entry is at 15:11:34.110.</em></p>

<p align="center">
  <img src="images/27-branch1-failback-routes-traceroute.png" alt="Branch-1 routes after recovery" width="95%">
</p>
<p align="center"><em>Figure 27 · Branch-1's route to the Hub LAN is back on Tunnel2 (192.168.2.1) with distance 1, and the traceroute shows that hop.</em></p>

### Hub-1 after recovery

<p align="center">
  <img src="images/28-hub1-failback-track-traceroute.png" alt="Hub-1 track and traceroute after recovery" width="95%">
</p>
<p align="center"><em>Figure 28 · Hub-1 logs track 10 going from Down to Up at 15:23:20.042, its track is Up, and the traceroute shows the Internet tunnel hop 192.168.2.2.</em></p>

<p align="center">
  <img src="images/29-hub1-failback-routes.png" alt="Hub-1 routes after recovery" width="95%">
</p>
<p align="center"><em>Figure 29 · Hub-1's route to the Branch LAN is back on Tunnel2 (192.168.2.2) with distance 1.</em></p>

---

## 11 · ✅ Test results

![bar](https://img.shields.io/badge/11-TEST%20RESULTS-701A75?style=for-the-badge&labelColor=C026D3)

| # | Check | Expected | Result | Evidence |
|---|---|---|---|---|
| 1 | Underlay reachability over both transports | Sourced pings succeed | ✅ Pass, 5 of 5 on both | Fig. 6 |
| 2 | SSH version 2 enabled and login across the underlay | SSH v2 shown, login reaches Branch-1 | ✅ Pass | Fig. 6, 7 |
| 3 | GRE tunnels up on both routers | Tunnel1 and Tunnel2 up/up on both | ✅ Pass, 4 of 4 up/up | Fig. 8, 9 |
| 4 | IKEv2 SAs on both tunnels | READY | ✅ Pass | Fig. 10, 11 |
| 5 | Traffic is encrypted on the active tunnel | Tunnel2 counters grow, Tunnel1 stays at 45 | ✅ Pass | Fig. 12 |
| 6 | IP SLA healthy in the normal state | Return code OK, 0 failures | ✅ Pass | Fig. 13 |
| 7 | Primary path is the Internet tunnel, both directions | Track Up, route via Tunnel2 with distance 1, one-hop traceroute | ✅ Pass | Fig. 14 to 17 |
| 8 | Providers cannot reach the private LANs | 0 of 5 pings | ✅ Pass | Fig. 18, 19 |
| 9 | Failover to MPLS after Prov-INET Gi0/1 shutdown (Branch-1) | Track Down, backup route with distance 50 | ✅ Pass. Track Down 4.4 s after the shutdown (calculated from log timestamps, see section 13) | Fig. 20 to 22 |
| 10 | Interface status alone detects the outage | Tunnel2 reports down | ✅ Pass as an observation. Tunnel2 stayed up/up while the track was Down | Fig. 21 |
| 11 | Traffic continues over MPLS during the outage | Pings succeed in both directions | ✅ Pass, 5 of 5 from Branch-1 and 5 of 5 from Hub-1 | Fig. 22, 24 |
| 12 | Hub-1 failover timing | Time of Hub-1 track Down | ➖ Not captured. No Hub-1 log entry for the Down event is shown | Fig. 23 |
| 13 | Failback to the Internet tunnel after recovery | Track Up, route via Tunnel2 with distance 1 | ✅ Pass, both directions | Fig. 26 to 29 |
| 14 | Failback timing compared across both routers | Consistent order of events | ➖ Not captured on one clock, see section 13 | Fig. 25, 26 |

---

## 12 · 🧰 Failure matrix

![bar](https://img.shields.io/badge/12-FAILURE%20MATRIX-701A75?style=for-the-badge&labelColor=C026D3)

No build problems were recorded for this lab, so this matrix covers the failures that were tested on purpose.

| Symptom | What it means | How it was tested | Result | Evidence |
|---|---|---|---|---|
| Tunnel2 shows up/up but the Internet path is dead | Interface status shows only the local tunnel state, not the far end | Shut down Prov-INET Gi0/1 | Tunnel2 stayed up/up, the IP SLA timed out and track 10 went Down | Fig. 21 |
| The primary route must leave the table when the path fails | Track 10 ties the primary static route to the IP SLA result | Same shutdown, checked Branch-1 | Route changed to the backup 192.168.100.0/24 [50/0] via 192.168.1.1. Ping 5 of 5 over the MPLS tunnel hop | Fig. 22 |
| Hub-1 must fail over as well | Hub-1 has its own track and floating route | Same shutdown, checked Hub-1 | Track Down, route to the Branch LAN via 192.168.1.2 [50/0]. Ping 5 of 5 | Fig. 23, 24 |
| Traffic must return to the Internet tunnel after repair | The track comes back Up and the primary route returns | Brought Prov-INET Gi0/1 back up | Track Up on both routers, routes via Tunnel2 with distance 1 | Fig. 25 to 29 |
| Providers must not carry the private LANs | Providers hold only their connected routes | Pinged both LANs from each provider | 0 of 5 on both providers | Fig. 18, 19 |

---

## 13 · 🔍 Observations and limitations

![bar](https://img.shields.io/badge/13-OBSERVATIONS%20AND%20LIMITS-701A75?style=for-the-badge&labelColor=C026D3)

**Finding:** The Tunnel2 interface stayed up/up during the outage, so the interface status alone would have missed the failure. The IP SLA probe tests the real path to 192.168.2.1, so it detected the outage. In an interview, you can say: "Interface status only shows the local port and tunnel state. My IP SLA probe tested the real path to the far end, so it caught the failure that the interface status missed."

- **Scope of the outage test:** Only Prov-INET Gi0/1 was shut down, which is the link toward Branch-1. Because Hub-1 reaches Branch-1 over that same path, both sites lost the Internet route. The lab did not test a failure of Prov-INET Gi0/0 (Hub-1's link) or of the whole provider.
- **Failover timing:** Prov-INET logs the shutdown at 15:11:29.735, and Branch-1 logs track Down at 15:11:34.110. That is 4.4 seconds apart, calculated from the log timestamps. The router clocks are not synchronised, so this value is approximate.
- **Failback timing:** Branch-1 logs track Up at 15:23:19.109, but Prov-INET logs the interface up at 15:23:20.077. The recovery therefore appears on Branch-1 about one second before the restore appears on Prov-INET. This shows that the clocks differ by at least about one second, so failback timing cannot be compared precisely across the routers.
- **Packet counters:** The counters rose by 140 in each direction during the 100-ping test, not exactly 100. The evidence does not identify the other 40 packets.
- **Hub-1 failover timing:** The screenshots show Hub-1's track in the Down state and its routes on the MPLS tunnel, but no Hub-1 log entry with a timestamp for the Down event.
- **Statistics snapshots:** The 298 successes and 0 failures in Figure 13 are a baseline snapshot. The 430 successes and 27 failures in Figure 21 are cumulative totals from a later time. They are not contradictory.
- **Probe limits:** The probe tests reachability only (return code OK or Timeout). It does not measure delay, jitter, or packet loss.
- **Simulation:** The lab uses IOSv in CML with simulated providers and loopback LANs, not real hosts or a real carrier network.
- **Configuration excerpt:** The key configuration shows only the Internet IKEv2 peer. The MPLS peer entry is omitted, as noted in the excerpt.

---

## 14 · 🚀 Possible next steps

![bar](https://img.shields.io/badge/14-NEXT%20STEPS-701A75?style=for-the-badge&labelColor=C026D3)

These are suggestions for future work. None of them were tested in this lab.

- Shut down both providers at the same time to test the case this lab did not cover.
- Synchronise the router clocks with NTP, so failover and failback can be timed across both sites.
- Add an IP SLA probe through Tunnel1, so the health of the MPLS backup is known before a failover.
- Add the full IKEv2 keyring, including the MPLS peer, to the key configuration section.

---

## 15 · 🎯 Skills demonstrated

![bar](https://img.shields.io/badge/15-SKILLS%20DEMONSTRATED-701A75?style=for-the-badge&labelColor=C026D3)

`GRE tunnels` · `IPsec` · `IKEv2` · `IP SLA` · `Track objects` · `Floating static routes` · `Administrative distance` · `Failover testing` · `Failback testing` · `Cisco IOS` · `Cisco CML`

---

## 16 · 📂 Repository structure

![bar](https://img.shields.io/badge/16-REPOSITORY%20STRUCTURE-701A75?style=for-the-badge&labelColor=C026D3)

```text
sd-wan-dual-transport-failover/
├── README.md
└── images/ 29 numbered evidence pictures
```

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,50:701A75,100:C026D3&height=180&section=footer&text=Built%20and%20tested%20by%20Mlungisi&fontSize=28&fontColor=ffffff&fontAlignY=58&desc=Network%20Engineer%20%7C%20Johannesburg%2C%20South%20Africa%20%7C%20SD-WAN%20Dual%20Transport%20Failover%20Lab&descSize=14&descAlignY=78" width="100%" alt="footer banner"/>

</div>
