# Building a Company Network in Cisco Packet Tracer

I'm building a small company network one lesson at a time. Each Packet Tracer file captures a stage of the project, from connecting the first PCs to managing access across offices in Istanbul, Ankara and Izmir.

[Open the latest network · Lab 10](./LAB-10-Guest-VLAN.pkt)

## Progress log

### [01 · Connecting the first PCs](./LAB-1-DHCP.pkt)

I started with two LANs and configured the router to assign IP addresses using DHCP. Once the PCs could reach each other, I wanted to see how I could separate Accounting and IT on a single switch.

### [02 · Separating Accounting and IT](./LAB-2-InterVLAN.pkt)

I redesigned the office network around VLAN 10 for Accounting and VLAN 20 for IT. I used static IPs to test isolation, then connected both VLANs through a single router port using an 802.1Q trunk.

### [03 · Controlling access to internal services](./LAB-3-ACL.pkt)

I added an internal web server in VLAN 30. I used an extended ACL to let Accounting reach it over HTTPS while blocking HTTP. I also tested that IT could ping Accounting, but Accounting couldn’t initiate a ping to IT.

### [04 · Getting the office online](./LAB-4-NAT.pkt)

I added an ISP router and an external web server. With NAT overload, both departments shared one public IP address. I then set up DNS and opened the simulated website by name from an Accounting PC.

### [05 · Centralizing DHCP](./LAB-5-Central-DHCP.pkt)

I set up a DHCP server in VLAN 30 and used `ip helper-address` on the router to relay requests from Accounting and IT. All four PCs received addresses from the correct pools. I also verified that Accounting could still reach the internal web server over HTTPS while HTTP stayed blocked.

### [06 · Connecting the Ankara branch](./LAB-6-Static-Routing.pkt)

I connected Ankara to Istanbul with static routes. Both branch PCs received IP addresses from Istanbul through DHCP relay. I tested the internal website from Ankara, then added a default route and extended NAT overload at headquarters. I opened the simulated external website by name and verified the address translation on the Istanbul router.

### [07 · Learning routes with OSPF](./LAB-7-OSPF.pkt)

I set up OSPF in area 0 between Istanbul and Ankara and made the LAN interfaces passive. Once the routers reached FULL, I removed the static routes to each site's LANs and watched the route codes change from `S` to `O`. I kept the default routes static, tested pings in both directions and opened the simulated external website by name from Ankara.

### [08 · Testing failover and recovery via Izmir](./LAB-8-Redundancy.pkt)

I added a backup path through Izmir. When I shut down the direct link, Ankara could reach the internal web server but lost internet access. I advertised Istanbul's default route through OSPF and configured its serial interface for inside NAT. From Ankara, `tracert` showed five hops to the simulated internet server via Izmir and four again after I restored the direct link.

### [09 · Connecting users in Izmir](./LAB-9-Izmir-LAN.pkt)

I added two PCs to the Izmir LAN (`192.168.50.0/24`), advertised it through OSPF and relayed DHCP requests to Istanbul. After I added the subnet to Istanbul’s NAT access list, I could open the simulated website by name.

From Izmir, `tracert` showed five hops via Ankara. When I shut down the Ankara link, traffic switched to the direct serial link to Istanbul in four hops. When I restored the link, OSPF preferred the lower-cost route via Ankara again.

### [10 · Isolating guest traffic in Izmir](./LAB-10-Guest-VLAN.pkt)

I put the guest PC on VLAN 60 (`192.168.60.0/24`) and relayed DHCP requests to Istanbul. An inbound ACL on the Izmir router blocked access to the internal web server and a router link. After I added the guest subnet to Istanbul’s NAT list, the guest PC could open the simulated public website by name.

The guest PC also got a new lease with the ACL in place. Only the broadcast rule recorded DHCP traffic, so I haven’t verified unicast renewal yet.

## Next · Guest Wi-Fi in Izmir

I plan to connect a wireless access point to VLAN 60 and repeat the same access tests from a laptop.
