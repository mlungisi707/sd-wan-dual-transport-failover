<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=230&section=header&text=SD-WAN%20Dual%20Transport%20Failover&fontSize=50&fontColor=ffffff&fontAlignY=38&desc=Hub-and-branch%20WAN%20with%20GRE%2C%20IKEv2%2FIPsec%20and%20IP%20SLA%20failover&descSize=17&descAlignY=60&animation=fadeIn" width="100%" alt="SD-WAN Dual Transport Failover banner"/>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=3500&pause=900&color=38BDF8&center=true&vCenter=true&width=780&lines=Dual+transport+GRE+tunnels+over+MPLS+and+Internet;IKEv2%2FIPsec+encryption+on+both+tunnels;IP+SLA+failover+and+failback+verified+in+CML" alt="Typing animation"/>

<br/>

![Cisco CML](https://img.shields.io/badge/Platform-Cisco_CML-049fd9?style=for-the-badge&logo=cisco&logoColor=white)
![IOSv](https://img.shields.io/badge/Devices-IOSv-1ba0d7?style=for-the-badge)
![GRE](https://img.shields.io/badge/Tunnels-GRE-0969DA?style=for-the-badge)
![IKEv2](https://img.shields.io/badge/Encryption-IKEv2%2FIPsec-1f6feb?style=for-the-badge)
![IP SLA](https://img.shields.io/badge/Failover-IP_SLA-F97316?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge)

[Overview](#-overview) · [Topology](#-topology) · [Design](#-design-summary) · [Evidence](#-evidence-walkthrough) · [Results](#-test-results) · [Limitations](#-observations-and-limitations) · [Next steps](#-possible-next-steps)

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

## 🗺️ Topology

```mermaid
flowchart LR
  HUB["Hub-1<br/>HQ LAN 192.168.100.0/24"]
  BR["Branch-1<br/>Branch LAN 192.168.200.0/24"]
  MPLS["Prov-MPLS<br/>private WAN"]
  INET["Prov-INET<br/>public Internet"]
  HUB -- "10.10.10.0/24 - Tunnel1 192.168.1.0/24" --- MPLS
  MPLS -- "10.20.20.0/24" --- BR
  HUB -- "172.16.10.0/24 - Tunnel2 192.168.2.0/24" --- INET
  INET -- "172.16.20.0/24" --- BR
```


![Topology](images/01-topology.png)

*Figure 1 – CML topology showing Hub-1, Branch-1, Prov-MPLS, Prov-INET, and the transport and tunnel subnets.*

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

## 🔐 Design summary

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

## 🧪 Evidence walkthrough

### Phase 1 · Underlay addressing and routing

![Hub-1 interfaces and routes](images/02-hub1-interfaces-routes.png)
*Figure 2 – Hub-1 has all interfaces up/up, and static routes to the remote transport subnets and the Branch LAN with no gateway of last resort.*

![Branch-1 interfaces and routes](images/03-branch1-interfaces-routes.png)
*Figure 3 – Branch-1 mirrors Hub-1, with its own routes to the Hub transport subnets and the Hub LAN.*

![Prov-MPLS interfaces and routes](images/04-prov-mpls-interfaces-routes.png)
*Figure 4 – Prov-MPLS has only connected and local routes for the two MPLS subnets.*

![Prov-INET interfaces and routes](images/05-prov-inet-interfaces-routes.png)
*Figure 5 – Prov-INET has only connected and local routes for the two Internet subnets.*

### Phase 2 · Underlay reachability and SSH

![Underlay pings and SSH version](images/06-underlay-ping-ssh-version.png)
*Figure 6 – SSH version 2 is enabled on Hub-1, and sourced pings from Hub-1 to Branch-1 succeed 5 of 5 over both the MPLS and Internet subnets.*

![SSH login across the underlay](images/07-underlay-ssh-login.png)
*Figure 7 – Hub-1 runs `ssh -l admin 10.20.20.10` across the MPLS subnet, reaches the Branch-1 prompt, and the session closes after `exit`. The password prompt is not shown.*

### Phase 3 · GRE tunnels

![Hub-1 GRE tunnels](images/08-hub1-gre-tunnels.png)
*Figure 8 – Both Hub-1 tunnels are up/up with the correct source interface and destination, and both tunnel peers answer 5 of 5 pings.*

![Branch-1 GRE tunnels](images/09-branch1-gre-tunnels.png)
*Figure 9 – Both Branch-1 tunnels are up/up with the mirrored source and destination, and both tunnel peers answer 5 of 5 pings.*

### Phase 4 · IKEv2 and IPsec

![Hub-1 IKEv2 sessions](images/10-hub1-ikev2-sa.png)
*Figure 10 – Hub-1 has two IKEv2 SAs in READY state, one per provider path, using AES-CBC-256, SHA-256, DH group 14 and pre-shared key authentication.*

![Branch-1 IKEv2 sessions](images/11-branch1-ikev2-sa.png)
*Figure 11 – Branch-1 shows the matching two IKEv2 SAs in READY state.*

![IPsec packet counters](images/12-branch1-ipsec-counters.png)
*Figure 12 – Branch-1 counters: Tunnel1 stays at 45 in every counter, while Tunnel2 encapsulated packets rise from 3608 to 3748 during a 100-ping test. The rise is 140 in each direction, which is more than the 100 echo requests, so the window also includes other traffic. The README does not verify what that other traffic was.*

### Phase 5 · IP SLA and normal-state routing

![IP SLA configuration and statistics](images/13-branch1-ipsla-config-stats.png)
*Figure 13 – The IP SLA probe targets Hub-1's tunnel address (192.168.2.1), returns OK, and shows 298 successes and 0 failures at this point.*

![Branch-1 baseline track and routes](images/14-branch1-baseline-track-routes.png)
*Figure 14 – In the normal state, track 10 is Up and the route to the Hub LAN goes through Tunnel2 (192.168.2.1) with distance 1.*

![Branch-1 baseline traceroute](images/15-branch1-baseline-traceroute.png)
*Figure 15 – The traceroute from the Branch LAN to the Hub LAN has a single hop, 192.168.2.1 (Tunnel2).*

![Hub-1 baseline track and routes](images/16-hub1-baseline-track-routes.png)
*Figure 16 – Hub-1 has track 10 Up, and its route to the Branch LAN goes through Tunnel2 (192.168.2.2) with distance 1.*

![Hub-1 baseline traceroute](images/17-hub1-baseline-traceroute.png)
*Figure 17 – The traceroute from the Hub LAN to the Branch LAN has a single hop, 192.168.2.2 (Tunnel2).*

### Phase 6 · Negative test: providers cannot see the private LANs

![Prov-MPLS cannot reach the LANs](images/18-prov-mpls-lan-ping-fails.png)
*Figure 18 – Pings from Prov-MPLS to both private LANs fail 0 of 5, as expected.*

![Prov-INET cannot reach the LANs](images/19-prov-inet-lan-ping-fails.png)
*Figure 19 – Pings from Prov-INET to both private LANs fail 0 of 5, as expected.*

### Phase 7 · Failover test: Internet link goes down

![Prov-INET shutdown](images/20-prov-inet-shutdown.png)
*Figure 20 – Prov-INET Gi0/1, the interface toward Branch-1, is shut down at 15:11:29.735.*

![Branch-1 track and SLA during the outage](images/21-branch1-failover-track-sla.png)
*Figure 21 – Branch-1 logs track 10 going from Up to Down at 15:11:34.110, and the SLA returns Timeout. The cumulative statistics show 430 successes and 27 failures. Tunnel2 still shows up/up, so only the IP SLA detects the outage.*

![Branch-1 routes during the outage](images/22-branch1-failover-routes-traceroute.png)
*Figure 22 – The Branch route to the Hub LAN becomes the backup 192.168.100.0/24 [50/0] via 192.168.1.1. Ping succeeds 5 of 5, and the traceroute shows the MPLS tunnel hop 192.168.1.1.*

![Hub-1 track and routes during the outage](images/23-hub1-failover-track-routes.png)
*Figure 23 – Hub-1's track 10 is Down (Timeout), and its route to the Branch LAN moves to the MPLS tunnel: 192.168.200.0/24 [50/0] via 192.168.1.2.*

![Hub-1 traceroute and ping during the outage](images/24-hub1-failover-traceroute.png)
*Figure 24 – From the Hub LAN, the traceroute shows the MPLS tunnel hop 192.168.1.2, and the ping to the Branch LAN succeeds 5 of 5.*

### Phase 8 · Failback test: provider recovers

![Prov-INET restored](images/25-prov-inet-restore.png)
*Figure 25 – Prov-INET Gi0/1 is brought back up with `no shutdown`, and the interface logs up at 15:23:20.077.*

![Branch-1 failback log and track](images/26-branch1-failback-track-log.png)
*Figure 26 – Branch-1 logs track 10 going from Down to Up at 15:23:19.109, and the track is Up again. The earlier Up to Down entry is at 15:11:34.110.*

![Branch-1 routes after recovery](images/27-branch1-failback-routes-traceroute.png)
*Figure 27 – Branch-1's route to the Hub LAN is back on Tunnel2 (192.168.2.1) with distance 1, and the traceroute shows that hop.*

![Hub-1 track and traceroute after recovery](images/28-hub1-failback-track-traceroute.png)
*Figure 28 – Hub-1 logs track 10 going from Down to Up at 15:23:20.042, its track is Up, and the traceroute shows the Internet tunnel hop 192.168.2.2.*

![Hub-1 routes after recovery](images/29-hub1-failback-routes.png)
*Figure 29 – Hub-1's route to the Branch LAN is back on Tunnel2 (192.168.2.2) with distance 1.*

---

## ✅ Test results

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
| 9 | Failover to MPLS after Prov-INET Gi0/1 shutdown (Branch-1) | Track Down, backup route with distance 50 | ✅ Pass. Track Down 4.4 s after the shutdown (calculated from log timestamps, see Observations) | Fig. 20 to 22 |
| 10 | Interface status alone detects the outage | Tunnel2 reports down | ✅ Pass as an observation. Tunnel2 stayed up/up while the track was Down | Fig. 21 |
| 11 | Traffic continues over MPLS during the outage | Pings succeed in both directions | ✅ Pass, 5 of 5 from Branch-1 and 5 of 5 from Hub-1 | Fig. 22, 24 |
| 12 | Hub-1 failover timing | Time of Hub-1 track Down | ➖ Not captured. No Hub-1 log entry for the Down event is shown | Fig. 23 |
| 13 | Failback to the Internet tunnel after recovery | Track Up, route via Tunnel2 with distance 1 | ✅ Pass, both directions | Fig. 26 to 29 |
| 14 | Failback timing compared across both routers | Consistent order of events | ➖ Not captured on one clock, see Observations | Fig. 25, 26 |

---

## 🛠️ Troubleshooting log

No troubleshooting problems are recorded in the screenshots or the original notes for this lab.

---

## 🔍 Observations and limitations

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

## 🧭 Possible next steps

These are suggestions for future work. None of them were tested in this lab.

- Shut down both providers at the same time to test the case this lab did not cover.
- Synchronise the router clocks with NTP, so failover and failback can be timed across both sites.
- Add an IP SLA probe through Tunnel1, so the health of the MPLS backup is known before a failover.
- Add the full IKEv2 keyring, including the MPLS peer, to the key configuration section.

---

## 🎯 Skills demonstrated

`GRE tunnels` · `IPsec` · `IKEv2` · `IP SLA` · `Track objects` · `Floating static routes` · `Administrative distance` · `Failover testing` · `Failback testing` · `Cisco IOS` · `Cisco CML`

---

## 📂 Repository structure

```text
sd-wan-dual-transport-failover/
├── README.md
└── images/
    ├── 01-topology.png
    ├── 02-hub1-interfaces-routes.png
    ├── 03-branch1-interfaces-routes.png
    ├── 04-prov-mpls-interfaces-routes.png
    ├── 05-prov-inet-interfaces-routes.png
    ├── 06-underlay-ping-ssh-version.png
    ├── 07-underlay-ssh-login.png
    ├── 08-hub1-gre-tunnels.png
    ├── 09-branch1-gre-tunnels.png
    ├── 10-hub1-ikev2-sa.png
    ├── 11-branch1-ikev2-sa.png
    ├── 12-branch1-ipsec-counters.png
    ├── 13-branch1-ipsla-config-stats.png
    ├── 14-branch1-baseline-track-routes.png
    ├── 15-branch1-baseline-traceroute.png
    ├── 16-hub1-baseline-track-routes.png
    ├── 17-hub1-baseline-traceroute.png
    ├── 18-prov-mpls-lan-ping-fails.png
    ├── 19-prov-inet-lan-ping-fails.png
    ├── 20-prov-inet-shutdown.png
    ├── 21-branch1-failover-track-sla.png
    ├── 22-branch1-failover-routes-traceroute.png
    ├── 23-hub1-failover-track-routes.png
    ├── 24-hub1-failover-traceroute.png
    ├── 25-prov-inet-restore.png
    ├── 26-branch1-failback-track-log.png
    ├── 27-branch1-failback-routes-traceroute.png
    ├── 28-hub1-failback-track-traceroute.png
    └── 29-hub1-failback-routes.png
```

---

<div align="center">

<sub>Built and documented by Mlungisi</sub>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2c5364,50:203a43,100:0f2027&height=120&section=footer" width="100%" alt="footer banner"/>

</div>
