Route Redistribution Lab: OSPF and RIP
By Syed Ahmed Ali Gillani | Cisco Packet Tracer | Project file: redistribution packet tracer.pkz
Project Summary
This lab connects six Cisco 2911 routers in a line (Router0 to Router5) and runs two different routing protocols across them. OSPF runs on the left side (Router0 to Router3) and RIP runs on the right side (Router3 to Router5). Router3 sits on the boundary and redistributes routes in both directions, so the routes of each half are visible in the other half. Router5 also has a static default route pointing to Router4. The setup was checked with show ip ospf neighbor, show ip route and ping.
Objective
• Build a chain of routers where two routing protocols have to share routes.
• Configure redistribution between OSPF and RIP on a single boundary router.
• Verify OSPF adjacencies, routing tables and basic connectivity.
• Show how redistributed routes look in each protocol (O E2 in OSPF, seeded hop counts in RIP).
Topology
Router0 - Router1 - Router2 - Router3 - Router4 - Router5. Each router also has a LAN: router, switch, one PC.
Router-to-router links:
• Router0 Gi0/0 (1.1.1.1) to Router1 Gi0/0 (1.1.1.2), network 1.1.1.0/24
• Router1 Gi0/1 (2.2.2.1) to Router2 Gi0/0 (2.2.2.2), network 2.2.2.0/24
• Router2 Gi0/1 (3.3.3.1) to Router3 Gi0/0 (3.3.3.2), network 3.3.3.0/24
• Router3 Gi0/1 (4.4.4.1) to Router4 Gi0/0 (4.4.4.2), network 4.4.4.0/24
• Router4 Gi0/1 (5.5.5.1) to Router5 Gi0/0 (5.5.5.2), network 5.5.5.0/24
LANs (all /24):
• Router0 Gi0/1, gateway 192.168.100.1, PC0 192.168.100.2
• Router1 Gi0/2, gateway 192.168.200.1, PC1 192.168.200.2
• Router2 Gi0/2, gateway 192.168.201.1, PC2 192.168.201.2
• Router3 Gi0/2, gateway 192.168.202.1, PC3 192.168.202.2
• Router4 Gi0/2, gateway 192.168.203.1, PC4 192.168.203.2
• Router5 Gi0/1, gateway 192.168.204.1, PC5 192.168.204.2
Routing Design
OSPF domain (Router0 to Router3)
• Router IDs: Router0 = 10.0.0.1, Router1 = 10.0.0.2, Router2 = 10.0.0.3, Router3 = 10.0.0.4.
• The design is multi-area. Router1 and Router2 each hold both intra-area (O) and inter-area (O IA) routes, so they act as area border routers.
RIP domain (Router3 to Router5)
• Router3 (its 4.4.4.0 side), Router4 and Router5 exchange routes with RIP.
• Router5 advertises its LAN, 192.168.204.0/24, into RIP.
Redistribution (Router3)
• OSPF into RIP: Router4 sees every OSPF-side network with a hop count of 2 and Router5 sees them at 3, which means the routes enter RIP with a seed metric of 1.
• RIP into OSPF: 4.4.4.0/24, 5.5.5.0/24 and 192.168.203.0/24 appear on Router0, Router1 and Router2 as O E2 routes with the default external metric of 20.
Default route (Router5)
• ip route 0.0.0.0 0.0.0.0 5.5.5.1 gives Router5 a gateway of last resort through Router4.
Verification Results
OSPF neighbors (show ip ospf neighbor), all in FULL state:
• Router0: 10.0.0.2 (FULL/BDR) on Gi0/0
• Router1: 10.0.0.1 (FULL/DR) on Gi0/0 and 10.0.0.3 (FULL/BDR) on Gi0/1
• Router2: 10.0.0.2 (FULL/DR) on Gi0/0 and 10.0.0.4 (FULL/BDR) on Gi0/1
• Router3: 10.0.0.3 (FULL/DR) on Gi0/0
Routing tables (show ip route):
• Router0 to Router2 learn the other OSPF networks as O or O IA routes, and the RIP-side networks (4.4.4.0, 5.5.5.0, 192.168.203.0) as O E2 routes.
• Router3 holds OSPF routes toward Router2 and RIP routes toward Router4 (5.5.5.0/24 and 192.168.203.0/24 at [120/1]). It is the redistribution point.
• Router4 learns every OSPF-side network by RIP through 4.4.4.1 at [120/2].
• Router5 learns all other networks by RIP through 5.5.5.1, plus the static default route (S*).
Ping tests: ping screenshots are included for the PCs. Replies from the gateway show TTL 255 and replies from a router one hop away show TTL 254, which confirms the first-hop and next-hop links are up.
How to Open and Test
1.  Install Cisco Packet Tracer.
2.  Open redistribution packet tracer.pkz.
3.  Click a router, open the CLI tab, press Enter and type enable.
4.  Run show ip ospf neighbor, show ip route and ping to check the results above.
Reading the Routing Table Codes
• C and L: directly connected network and the router's own address.
• O: OSPF route inside the same area.
• O IA: OSPF route from another area.
• O E2: external route redistributed into OSPF (cost stays at 20 across the domain).
• R: RIP route, shown as [120/hop count].
• S*: static default route.
Files Included
• redistribution packet tracer.pkz: the Packet Tracer project
• redistribution topolgy ss.png: topology screenshot
• Router0 to Router5 route and configuration screenshots
• neibour adjancy result screenshots for Router0, Router1, Router2 and Router3
• PC ping result screenshots
