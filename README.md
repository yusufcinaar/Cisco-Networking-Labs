# Building a Company Network in Cisco Packet Tracer

I'm building a small company network one lesson at a time. Each Packet Tracer file captures a stage of the project, from connecting the first PCs to testing a backup route between Istanbul and Ankara via Izmir.

[Open the latest network · Lab 8](./LAB-8-Redundancy.pkt)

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

## Next · Connecting users in Izmir

I plan to add a LAN in Izmir, advertise it through OSPF and use the DHCP server in Istanbul to assign IP addresses.
