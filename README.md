# MPLS Layer 3 VPN Lab: One Backbone, Two Customers, Overlapping IPs

**A service provider network where two customers share the same routers and even the same IP ranges, and still never see each other.**

I built a Cisco MPLS Layer 3 VPN in EVE-NG, acting as the service provider. Two customers, **CIB** and **HSBC**, each have two sites connected through one shared MPLS backbone. VRFs, MPLS and MP-BGP keep their routing completely separate.

> A lab environment, built for learning.

![Topology](images/topology.png)

## At a glance

| | |
|---|---|
| **Customers** | CIB and HSBC, two sites each |
| **Provider network** | PE, P and PE2 routers |
| **Isolation** | VRFs with route distinguishers (RD) and route targets (RT) |
| **Core** | IS-IS and MPLS LDP |
| **VPN routing** | MP-BGP VPNv4 between the PE routers |
| **PE-CE routing** | CIB: OSPF. HSBC: eBGP with AS-override |
| **Overlapping IPs** | Both customers use 10.0.0.0/8 and 12.0.0.0/8 |

## Devices

| Device | Role | Customer |
|---|---|---|
| PE | Provider edge (PE1), connects the first sites | n/a |
| P | Provider core router, forwards MPLS labels | n/a |
| PE2 | Provider edge, connects the remote sites | n/a |
| CE | Customer edge, first site | CIB |
| CE2 | Customer edge, second site | CIB |
| CE11 | Customer edge, first site | HSBC |
| CE12 | Customer edge, second site | HSBC |

Loopbacks: PE `1.1.1.1`, PE2 `2.2.2.2`, P `3.3.3.3`. Customer sites use `10.0.0.1` (first sites) and `12.0.0.1` (second sites) for both customers.

### Links

| Link | Addresses |
|---|---|
| CE to PE | 11.0.0.1 and 11.0.0.2 |
| CE11 to PE | 11.0.1.1 and 11.0.1.2 |
| PE to P | 11.0.2.1 and 11.0.2.2 |
| P to PE2 | 11.0.3.1 and 11.0.3.2 |
| PE2 to CE2 | 11.0.4.1 and 11.0.4.2 |
| PE2 to CE12 | 11.0.5.1 and 11.0.5.2 |

## The problem this solves

A service provider has one network and many customers. Customers often use the same private addresses, and none of them may see another customer's traffic. MPLS L3VPN solves this: the provider keeps a **separate routing table per customer** (a VRF) on its edge routers, and carries the traffic across the core with labels, so the core never needs customer routes.

## How it is built

### 1. Isolation with VRFs, RD and RT

Each PE has two VRFs, **CIB** and **HSBC**, each with its own routing table.

| VRF | RD on PE | RD on PE2 |
|---|---|---|
| CIB | 1:1 | 1:2 |
| HSBC | 2:1 | 2:2 |

| Customer | Export RT | Import RT |
|---|---|---|
| CIB | 3:3 | 3:3 |
| HSBC | 4:4 | 4:4 |

- The **RD** makes overlapping IPv4 prefixes unique when they become VPNv4 routes.
- The **RT** decides which VRFs import which routes. CIB routes only go into CIB VRFs, and HSBC routes only into HSBC VRFs.

### 2. The provider core: IS-IS and MPLS LDP

- **IS-IS** gives reachability between the PEs and the P router, including the loopbacks used for MP-BGP.
- **MPLS with LDP** distributes labels on the core links, so traffic is switched by labels instead of IP lookups.

### 3. Carrying customer routes: MP-BGP VPNv4

PE and PE2 form an MP-BGP session between their loopbacks. In the VPNv4 address family they exchange the customer routes, together with their route targets and VPN labels.

### 4. Two different PE-CE routing protocols

| Customer | PE-CE protocol | What it involves |
|---|---|---|
| CIB | **OSPF** | VRF-aware OSPF between CE and PE, with redistribution between OSPF and BGP so the routes travel through MP-BGP |
| HSBC | **eBGP** | eBGP between CE and PE in the VRF address family, with **AS-override** because both HSBC sites use the same AS number |

This shows that one provider backbone can support customers with different routing needs.

## How traffic flows

Example: CIB site 1 to CIB site 2.

1. **CE** sends the packet to **PE**, into the CIB VRF.
2. **PE** looks up the destination in the CIB VRF and adds two labels: a **VPN label** (identifies the customer VRF at the far end) and a **transport label** (gets the packet to PE2).
3. **P** forwards the packet using only the transport label. As the last router before PE2, it removes that label (penultimate hop popping). P holds no customer routes.
4. **PE2** uses the VPN label to find the CIB VRF and sends the packet to **CE2**.

HSBC traffic follows the same path, but stays inside the HSBC VRF.

## Verification

### Core network

IS-IS neighbors:

![IS-IS neighbors](images/isis-neighbors.png)

MPLS LDP neighbors and the label forwarding table:

![MPLS LDP neighbors](images/mpls-ldp-neighbors.png)

![MPLS forwarding table](images/mpls-forwarding-table.png)

### VRFs

![VRFs and interfaces](images/vrf-interfaces.png)

### VPN route exchange

MP-BGP VPNv4 routes between the PEs:

![VPNv4 routes](images/bgp-vpnv4.png)

### Customer routing

CIB, with OSPF toward the PE:

![CIB OSPF neighbor](images/ospf-neighbor-cib.png)

![CIB VRF routing table](images/route-vrf-cib.png)

HSBC, with eBGP toward the PE:

![HSBC BGP summary](images/bgp-summary-hsbc.png)

![HSBC VRF routing table](images/route-vrf-hsbc.png)

### End-to-end connectivity and isolation

Each customer reaches its own second site, even though both use the same address ranges:

![CIB ping](images/ping-cib.png)

![HSBC ping](images/ping-hsbc.png)

Each VRF holds only its own customer's routes, so the two customers stay separate.

A traceroute from the CIB site shows the path through the provider network with its MPLS labels:

![Traceroute CIB](images/traceroute-cib.png)

### Wireshark: the labels on the wire

Packet captures on the links prove how the traffic is really carried. I captured while pinging between the CIB sites.

**On the PE to P link:** the customer's ICMP packet carries **two MPLS labels**, the outer transport label and the inner VPN label.

![Two MPLS labels](images/wireshark-mpls-two-labels.png)

**On the P to PE2 link:** only **one label** is left, the VPN label. P removed the transport label because it is the last router before PE2 (penultimate hop popping).

![One label after P](images/wireshark-mpls-php.png)

**On the CE to PE link:** plain IP with **no labels**. MPLS exists only inside the provider network.

![Plain IP between CE and PE](images/wireshark-ce-pe-plain-ip.png)

**CIB and HSBC at the same time:** both customers use the same inner IP addresses, but their packets carry **different VPN labels**, which is how the provider keeps them apart.

![Different VPN labels for CIB and HSBC](images/wireshark-vpn-labels-cib-vs-hsbc.png)

## Key concepts I learned

- **RD vs RT:** the RD makes a route unique, the RT controls who imports it.
- **Two labels:** the transport label moves the packet across the core, and the VPN label picks the customer VRF at the exit.
- **Why the core stays simple:** P routers only switch labels and never see customer routes. The Wireshark captures show it: only the labels change along the path.
- **Why MP-BGP peers on loopbacks:** loopbacks stay up as long as any path exists, and IS-IS gives reachability to them.
- **Why AS-override:** without it, a CE would reject routes from the remote site because its own AS number is already in the AS path.

## Author

Ezzaldien Osman, Junior Network Engineer
LinkedIn: [linkedin.com/in/ezzaldeen-osman-mohamed](https://linkedin.com/in/ezzaldeen-osman-mohamed)
