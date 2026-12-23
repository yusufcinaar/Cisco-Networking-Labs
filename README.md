# Building a Company Network in Cisco Packet Tracer

I'm building a small company network one lesson at a time. Each Packet Tracer file captures a stage of the project, from connecting the first PCs to giving two departments access to a simulated internet.

[Open the latest network · Lab 4](./LAB-4-NAT.pkt)

## Progress log

### [01 · Connecting the first PCs](./LAB-1-DHCP.pkt)

I started with two LANs and configured the router to assign IP addresses using DHCP. Once the PCs could reach each other, I wanted to see how I could separate Accounting and IT on a single switch.

### [02 · Separating Accounting and IT](./LAB-2-InterVLAN.pkt)

I redesigned the office network around VLAN 10 for Accounting and VLAN 20 for IT. I used static IPs to test isolation, then connected both VLANs through a single router port using an 802.1Q trunk.

### [03 · Controlling access to internal services](./LAB-3-ACL.pkt)

I added an internal web server in VLAN 30. I used an extended ACL to let Accounting reach it over HTTPS while blocking HTTP. I also tested that IT could ping Accounting, but Accounting couldn’t initiate a ping to IT.

### [04 · Getting the office online](./LAB-4-NAT.pkt)

I added an ISP router and an external web server. With NAT overload, both departments shared one public IP address. I then set up DNS and opened the simulated website by name from an Accounting PC.

## Next · Centralized DHCP

I'll bring DHCP back into the new design. I plan to put one DHCP server in VLAN 30 and use `ip helper-address` on the router so Accounting and IT can each receive addresses from their own pool.
