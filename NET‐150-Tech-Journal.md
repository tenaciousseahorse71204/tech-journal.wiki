# NET-150 Tech Journal

## About
This tech journal is where I will keep notes from NET-150 lectures and labs. It will include main concepts, useful commands, troubleshooting steps, and anything I need to remember for future networking classes like NET-215.

## Journal Entries

### Week 1 / Lab 1 - Introduction to Networking
- Summary:
  - In this lab, I started setting up my NET-150 tech journal and began documenting useful networking notes.

- Useful commands / steps:
  - `ipconfig /all`
  - `ping [IP address]`
  - Open Wireshark and capture traffic on the Ethernet adapter

- Problems / troubleshooting:
  - I am still getting used to GitHub and using a wiki for documentation.
  - I learned that the tech journal should be updated during or after labs so it can be used as a reference later.

- Notes:
  - The tech journal should work like a quick reference guide or cheat sheet for NET-150.

### Lab 2-2 - Observing LAN Activity

- Summary:
  - In this lab, I used Wireshark to observe ICMP ping traffic on a simple LAN and compare MAC addresses when pinging the default gateway versus an outside website.

- Main concepts:
  - A MAC address is the hardware address used for communication on the local network.
  - ARP is used to match an IP address to a MAC address on the LAN.
  - ICMP is the protocol used by the `ping` command to test connectivity.
  - Wireshark can capture and filter network traffic so specific protocols, like ICMP, are easier to inspect.

- Useful commands / steps:
  - `ipconfig /all`
    - Used to find the default gateway and network adapter information.
  - `ping [default_gateway_ip]`
    - Used to test connection to the default gateway.
  - `ping www.timeslive.co.za`
    - Used to test connection to an outside LAN/IP address.
  - Wireshark display filter:
    - `icmp`
    - Used to only show ping request and ping response packets.

- What I observed:
  - When pinging the default gateway, I was able to capture ICMP request and response packets in Wireshark.
  - I inspected the Ethernet II section of the ICMP packets to find the source and destination MAC addresses.
  - My workstation NIC MAC address was:
    - `PCSSystemtec_31:85:ee`
  - The default gateway/router interface MAC address was:
    - `00:50:56:e0:ca:88`

- Outside LAN ping:
  - For the outside website test, the first IPv4 address from the site was:
    - `23.201.56.110`
  - ICMP Ping Request MAC addresses:
    - Source MAC address: `08:00:27:63:b0:05`
    - Destination MAC address: `52:55:0a:00:02:02`

- Answer / explanation:
  - The MAC addresses were different between the two captures because they were done in different network environments. The first capture was done on the campus/lab network, while the second capture was done later from my Kali VM using VirtualBox networking.
  - Even though the addresses changed, the concept is the same. When pinging an outside website, the source MAC address is my workstation or VM NIC, and the destination MAC address is the local default gateway/router interface.
  - The outside website’s IP address appears as the destination IP, but the website’s MAC address does not appear because MAC addresses only work on the local LAN.

- Problems / troubleshooting:
  - One issue was that the lab was completed in different environments, so the MAC addresses did not match between captures.
  - To understand the difference, I compared the network setup and realized that using VirtualBox/Kali changed the local NIC and gateway information.
  - I also had to use the `icmp` filter in Wireshark to make the ping packets easier to find.

- Notes for the future:
  - Use `ipconfig /all` first to find the default gateway.
  - Start Wireshark before running the ping command.
  - Filter with `icmp` to quickly find ping traffic.
  - Check the Ethernet II section for MAC addresses.
  - Check the Internet Protocol Version 4 section for IP addresses.

### Lab 7-1 - Introduction to Traceroute

- Summary:
  - In this lab, I used Wireshark and the Windows `tracert` command to observe how traceroute finds the path packets take to reach a destination IP address.

- Main concepts:
  - Traceroute is used to show the path packets take from a source computer to a destination IP address.
  - TTL stands for Time to Live, and it controls how many router hops a packet can pass through before being dropped.
  - ICMP Time-to-live exceeded messages are sent back when a router drops a packet because the TTL reached 0.
  - Wireshark can be used to inspect ICMP Echo Requests, Time-to-live exceeded packets, and successful Echo Replies.
  - A normal ping request uses a higher TTL, while traceroute starts with a low TTL and increases it to discover each hop.

- Useful commands / steps:
  - `tracert 132.198.255.246`
    - Used to trace the route from my computer to the destination IP address.
  - `ping 132.198.255.246`
    - Used to capture a normal ping request and compare the TTL.
  - Wireshark display filter:
    - `icmp`
    - Used to only show ICMP traffic, including Echo Requests, Echo Replies, and Time-to-live exceeded packets.

- What I observed:
  - The first ICMP Echo Request had:
    - Source IP: `192.168.1.36`
    - Destination IP: `132.198.255.246`
    - TTL: `1`
  - The first Time-to-live exceeded packet had:
    - Source IP: `192.168.1.252`
    - Destination IP: `192.168.1.36`
  - There were `9` Time-to-live exceeded packets from the first source IP.
  - The unique Time-to-live exceeded source addresses I observed were:
    - `192.168.1.252` with a preceding ping request TTL of `1`
    - `10.0.0.112` with a preceding ping request TTL of `2`
  - The successful ping request replies showed:
    - `192.168.1.36`
    - `132.198.255.246`
  - The TTL for a normal ping request to `132.198.255.246` was:
    - `128`

- Answer / explanation:
  - Traceroute works by sending packets with gradually increasing TTL values. The first packet starts with a TTL of 1, so the first router lowers the TTL to 0, drops the packet, and sends back an ICMP Time-to-live exceeded message. This identifies the first hop in the path. Then traceroute sends more packets with TTL 2, TTL 3, and so on, allowing each router along the path to respond when the TTL expires. By looking at the source IP addresses of the Time-to-live exceeded messages, traceroute can list the routers that packets pass through on the way to the destination. Once the packet reaches the final destination, the destination sends back a successful reply instead of a Time-to-live exceeded message.

- Problems / troubleshooting:
  - I had to make sure Wireshark was capturing on the correct Ethernet interface before running the `tracert` command.
  - I used the `icmp` filter in Wireshark to make the traceroute packets easier to find.
  - I had to compare the Echo Requests, Time-to-live exceeded packets, and successful replies to understand which IP addresses belonged to my computer, the routers, and the final destination.

- Notes for the future:
  - Start Wireshark before running `tracert`.
  - Use the `icmp` display filter to clean up the capture.
  - The first Echo Request in traceroute usually starts with TTL `1`.
  - Time-to-live exceeded packets show the routers along the path.
  - The final successful reply shows that the destination IP was reached.

### Lab 8-1 - Packet Tracer: Static Routing

- Summary:
  - In this lab, I used Cisco Packet Tracer to configure static routes between multiple routers so PCs on different networks could communicate with each other.

- Main concepts:
  - Routers only know about networks that are directly connected to them unless routes are added.
  - Static routes tell a router how to reach a remote network.
  - A static route includes the destination network, subnet mask, and next-hop IP address.
  - Without static routes, pings to devices on other networks can fail because the router does not know where to send the packets.
  - The `show ip route` command is used to view the router’s routing table.

- Useful commands / steps:
  - Enter privileged EXEC mode:
    - `enable`
  - Enter global configuration mode:
    - `config terminal`
  - Add static routes:
    - `ip route [destination network] [subnet mask] [next-hop IP]`
  - View the routing table:
    - `show ip route`
  - Example static route commands used:
    - `ip route 192.168.20.0 255.255.255.0 10.10.10.1`
    - `ip route 192.168.30.0 255.255.255.0 10.10.10.1`
    - `ip route 10.10.20.0 255.255.255.0 10.10.10.1`

- What I observed:
  - PC0 had the following network information:
    - IP Address: `192.168.30.3`
    - Default Gateway: `192.168.30.1`
  - PC0 was able to ping its default gateway.
  - PC0 was able to ping PC1 because it was on the same local network.
  - Before static routes were added, PC0 could not ping PCs on the other networks.
  - After the static routes were configured, the PCs were able to communicate across different networks.
  - The successful pings showed that the routers were forwarding packets correctly between the networks.

- Answer / explanation:
  - The pings to other networks failed at first because the routers only knew about their directly connected networks. They did not automatically know how to reach the remote LANs. After static routes were added, each router had instructions for where to forward packets that were going to other networks. This allowed traffic to cross multiple routers and reach PCs on remote subnets.

- `show ip route` notes:
  - The `show ip route` command shows the router’s routing table.
  - It lists directly connected networks and any manually configured static routes.
  - The routing table also shows the next-hop IP address or outgoing interface the router uses to reach each remote network.
  - On R3, the static routes told the router to send traffic for remote networks through R1 using the next-hop IP address `10.10.10.1`.

- Problems / troubleshooting:
  - At first, pings to other networks failed because the routers did not have routes to those remote networks.
  - I had to add static routes so each router knew where to forward traffic.
  - I used successful ping results to confirm that the static routes were working.
  - I also used `show ip route` to check that the routes were added to the routing table.

- Notes for the future:
  - Static routes are useful for small networks, but they can become hard to manage in larger networks.
  - For a larger internetwork with many subnets, static routes would require a lot of manual configuration.
  - If a route changes, the static route has to be updated manually.
  - Larger networks usually use dynamic routing protocols instead of relying only on static routes.

### Lab 8-2 - Static Routing on Edge Routers

- Summary:
  - In this lab, I used Packet Tracer to set up a small business network with two sites, West and East, and configured static routes so the different subnets could communicate with each other.

- Main concepts:
  - Static routing is used to manually tell routers how to reach remote networks.
  - Routers only know about directly connected networks unless routes are added.
  - A static route uses the destination network, subnet mask, and next-hop IP address.
  - Subnetting is used to divide a larger network into smaller networks for different departments or sites.
  - The next-hop IP is the router interface that traffic should be sent to next.

- Useful commands / steps:
  - `enable`
    - Used to enter privileged EXEC mode.
  - `config terminal`
    - Used to enter global configuration mode.
  - `ip route [network address] [subnet mask] [next-hop IP]`
    - Used to manually add a static route.
  - Static routes used on Router 1 / West Router:
    - `ip route 154.103.19.0 255.255.255.128 192.168.0.2`
    - `ip route 154.103.19.128 255.255.255.192 192.168.0.2`
  - Static routes used on Router 2 / East Router:
    - `ip route 154.103.16.0 255.255.254.0 192.168.0.1`
    - `ip route 154.103.18.0 255.255.255.0 192.168.0.1`

- What I observed:
  - Before static routes were added, SalesWest1 could not successfully ping SalesEast because the routers did not know how to reach the remote networks.
  - After adding the static routes, SalesWest1 was able to ping SalesEast.
  - FinanceEast was also able to ping FinanceWest.
  - This showed that the routers were forwarding packets correctly between the West and East sites.

- Answer / explanation:
  - When SalesWest1 tries to ping SalesEast, the PC sends the traffic to its default gateway. At first, the West router does not know where the SalesEast network is, so the packets cannot reach the destination. After static routes are added, each router knows which next-hop IP to use for the remote networks. This allows traffic to travel between the West and East networks.

- Problems / troubleshooting:
  - One issue was accidentally using a host IP instead of the network ID when configuring a static route.
  - For example, `154.103.18.1` caused an error because it is a usable host/default gateway IP, not the network address.
  - The correct network address was `154.103.18.0`.
  - I also had to make sure the subnet mask matched the correct subnet, such as using `255.255.255.192` for the FinanceEast `/26` network.

- Notes for the future:
  - Static routes should point to network IDs, not individual PCs.
  - Always double-check the subnet mask before entering the route.
  - The next-hop IP should be the router interface on the other side of the link.
  - Static routing works well for small networks, but it can become hard to manage if there are many subnets.

### Lab 10-1 - Configuring RIPv2 on Cisco Routers

- Summary:
  - In this lab, I configured RIPv2 on Cisco routers in Packet Tracer so the routers could automatically learn routes to remote networks instead of using static routes.

- Main concepts:
  - RIP stands for Routing Information Protocol.
  - RIPv2 is a dynamic routing protocol that allows routers to share routing information with each other.
  - RIP uses hop count as its metric.
  - The maximum hop count for RIP is 15. A hop count of 16 means the route is unreachable.
  - Routers using RIP advertise the networks they know to neighboring routers.
  - RIP-learned routes show up in the routing table with the letter `R`.

- Useful commands / steps:
  - `enable`
    - Used to enter privileged EXEC mode.
  - `config terminal`
    - Used to enter global configuration mode.
  - `router rip`
    - Used to start RIP configuration mode.
  - `version 2`
    - Used to enable RIPv2.
  - `network [network address]`
    - Used to tell the router which directly connected networks to advertise.
  - `show ip route`
    - Used to view the router’s routing table and check if RIP routes were learned.

- Example RIP configuration:
  - `router rip`
  - `version 2`
  - `network 192.168.30.0`
  - `network 10.10.20.0`

- What I observed:
  - After configuring RIPv2 on the routers, the routers were able to learn about networks that were not directly connected.
  - In the `show ip route` output, RIP-learned routes were marked with `R`.
  - The routing tables showed both directly connected routes and routes learned through RIP.
  - In Simulation Mode, I filtered for RIP packets and inspected the RIP packet details.
  - The RIPv2 packet details included the network address, subnet mask, next-hop IP address, and metric.

- Answer / explanation:
  - RIPv2 works by having routers advertise their routing information to neighboring routers. Instead of manually entering every route like static routing, RIP allows routers to share the networks they know about. The routers then add learned routes to their routing tables. RIP uses hop count as the metric, so routes with fewer hops are preferred.

- Problems / troubleshooting:
  - I had to make sure RIPv2 was enabled with the `version 2` command.
  - I had to make sure the correct directly connected networks were entered with the `network` command.
  - I used `show ip route` to confirm that the routers were learning routes through RIP.
  - In Simulation Mode, I had to adjust the event filters so only RIP packets were visible.
  - I checked the RIP packet details to make sure the route information was being advertised between routers.

- Notes for the future:
  - Use `router rip` and `version 2` to configure RIPv2.
  - Only advertise networks that are directly connected to the router.
  - Use `show ip route` to check if RIP routes were learned.
  - Routes marked with `R` are RIP routes.
  - RIP is easier than static routing for learning routes automatically, but it is limited because it only supports up to 15 hops.

### Lab 10-1 - Configuring OSPFv2 on Cisco Routers

- Summary:
  - In this lab, I configured OSPFv2 on Cisco routers in Packet Tracer so the routers could dynamically learn routes to remote networks.

- Main concepts:
  - OSPF stands for Open Shortest Path First.
  - OSPFv2 is used for IPv4 routing.
  - OSPF is a dynamic routing protocol, meaning routers can automatically learn routes from each other.
  - OSPF uses cost as its metric to choose the best route.
  - Lower cost routes are preferred over higher cost routes.
  - OSPF neighbors must form before routers can share routing information.

- Useful commands / steps:
  - `enable`
    - Used to enter privileged EXEC mode.
  - `config terminal`
    - Used to enter global configuration mode.
  - `router ospf 1`
    - Used to start OSPF process 1.
  - `network [network address] [wildcard mask] area 0`
    - Used to advertise directly connected networks into OSPF.
  - `show ip ospf neighbor`
    - Used to check OSPF neighbor relationships.
  - `show ip route ospf`
    - Used to view routes learned through OSPF.
  - `show ip ospf 1`
    - Used to view detailed OSPF process information.

- What I observed:
  - After configuring OSPFv2, the routers formed OSPF neighbor relationships.
  - The `show ip ospf neighbor` command showed which routers became neighbors.
  - The `show ip route ospf` command showed routes learned through OSPF.
  - OSPF routes showed costs in the routing table.
  - The lowest-cost route was the preferred route.
  - The `show ip ospf 1` command showed detailed OSPF information for each router.

- Answer / explanation:
  - OSPFv2 lets routers share routing information automatically instead of manually adding static routes. Each router advertises its connected networks into OSPF. Then the routers use OSPF cost to decide the best path to each network. Routes with lower costs are preferred because they are considered better paths.

- Problems / troubleshooting:
  - I accidentally added an extra network while configuring OSPF.
  - To check it, I used `show ip route ospf` and compared the routes to the actual topology.
  - The extra route did not break anything, but I noted it so the routing table made more sense.

- Notes for the future:
  - Use `router ospf 1` to start OSPF configuration.
  - Use the correct network address and wildcard mask when adding OSPF networks.
  - Make sure the routers are in the same OSPF area if they need to form neighbors.
  - Use `show ip ospf neighbor` to check neighbor status.
  - Use `show ip route ospf` to confirm OSPF routes were learned.
  - Use `show ip ospf 1` for detailed OSPF information.

### Lab 10-2 - ARP Packet Tracer Lab

- Summary:
  - In this lab, I used Packet Tracer to build a small LAN with four PCs connected to a switch, then observed MAC addresses, ARP behavior, and the switch MAC address table.

- Main concepts:
  - ARP is used to match an IP address to a MAC address on the local network.
  - A switch learns MAC addresses by looking at the source MAC address of frames coming into each port.
  - PCs on the same network/subnet can communicate through a switch without needing a router.
  - The switch MAC address table shows which MAC address is connected to which switch port.

- Useful commands / steps:
  - `arp -a`
    - Used on a PC to view the ARP table.
  - `ping 10.10.10.103`
    - Used from PC0 to test communication with PC3.
  - `enable`
    - Used on the switch to enter admin/privileged mode.
  - `show mac-address-table`
    - Used on the switch to view learned MAC addresses and their ports.

- What I observed:
  - Before assigning IP addresses, PC0 had a MAC address but did not have an IP address assigned.
  - The switch did not have IP addresses assigned by default.
  - I assigned the PCs IP addresses on the same network:
    - PC0: `10.10.10.100`
    - PC1: `10.10.10.101`
    - PC2: `10.10.10.102`
    - PC3: `10.10.10.103`
  - After connecting the PCs to the switch and pinging between them, the switch learned their MAC addresses.
  - The switch MAC address table showed each PC’s MAC address and the port it was connected to.

- MAC address table:
  - `0001.6461.e15b` → `Fa0/11`
  - `0006.2a30.3b1b` → `Fa0/12`
  - `000c.85a4.812b` → `Fa0/10`
  - `00e0.f72c.0979` → `Fa0/13`

- Answer / explanation:
  - PCs are on the same network when they share the same network address/subnet. In this lab, all PCs used the `10.10.10.0/24` network with the subnet mask `255.255.255.0`, so they could communicate through the switch without needing a router. When PC0 pinged PC3, ARP helped find PC3’s MAC address, and the switch used its MAC address table to forward the frames to the correct port.

- Problems / troubleshooting:
  - One thing I had to check was that each PC was connected to the correct switch port.
  - I also had to make sure all PCs were assigned IP addresses in the same subnet.
  - After running the ping, I checked the switch MAC address table to confirm that the switch learned the connected devices.

- Notes for the future:
  - Use `arp -a` to check ARP entries on a PC.
  - Use `show mac-address-table` to check what MAC addresses the switch has learned.
  - A switch forwards frames based on MAC addresses, not IP addresses.
  - Devices on the same subnet can communicate directly through a switch.

### Lab 10-3 - Simple 2 Network Packet Tracer Lab

- Summary:
  - In this lab, I built a simple Packet Tracer network with two different networks connected by a router. I tested connectivity between the Foster laptop and Skiff server, inspected HTTP traffic in Simulation Mode, and practiced saving the router configuration.

- Main concepts:
  - Routers connect different networks together.
  - Each side of the router is its own network and broadcast domain.
  - Devices on different networks need a router/default gateway to communicate.
  - Packet Tracer Simulation Mode lets you watch packets move through the network step by step.
  - Router configurations need to be saved so they stay after the router is powered off.

- Useful commands / steps:
  - `ping [destination IP]`
    - Used to test connectivity between the Foster laptop and Skiff server.
  - Web Browser on the laptop:
    - Used to enter the server IP address and generate HTTP traffic.
  - Simulation Mode:
    - Used to watch packets move through the network one step at a time.
  - Capture/Forward:
    - Used to move packets hop-by-hop in Simulation Mode.
  - Save NVRAM:
    - Used to save the router configuration.

- What I observed:
  - The Foster network used `192.168.3.0/24`.
  - The Skiff network used `192.168.1.0/24`.
  - The router had interface IPs for both networks:
    - `FastEthernet0/0`: `192.168.1.1/24`
    - `FastEthernet0/1`: `192.168.3.1/24`
  - After the router and devices were configured, the Foster laptop could ping the Skiff server.
  - In Simulation Mode, I was able to inspect packet details and see source/destination IP information in the HTTP traffic.

- Simulation Mode:
  - To use Simulation Mode, I clicked the stopwatch icon in the lower-right corner of Packet Tracer.
  - I used the event filters to choose what packet types I wanted to see.
  - Then I used Capture/Forward to move packets through the network step by step.
  - This made it easier to see how traffic moved from the laptop, through the router, and to the server.

- Saving router configurations:
  - To save the router configuration, I went to the router’s Config tab and used the Save NVRAM option.
  - After saving, I went to the Physical tab, powered the router off, and turned it back on.
  - The router interface IP addresses were still there after powering it back on, which showed that the configuration was saved.

- Packet Tracer tips:
  - Use Simulation Mode when you want to see how packets move through the network.
  - Use Show All/None in the event filters to quickly narrow down packet types.
  - Use Capture/Forward to follow packets one step at a time.
  - Save the router configuration before power cycling the router.
  - Check router interfaces after restarting to make sure the IP addresses were saved.

- Problems / troubleshooting:
  - I had to make sure the router interfaces had the correct IP addresses for each network.
  - I also had to make sure the devices used the correct default gateway so traffic could cross between the Foster and Skiff networks.

### Lab 11-1 - VLANs in Packet Tracer Part 1

- Summary:
  - In this lab, I configured VLANs in Packet Tracer so devices in the same department VLAN could communicate across switches, while devices in different VLANs could not communicate without routing.

- Main concepts:
  - VLANs are used to separate a network into different logical networks.
  - Each VLAN acts like its own Layer 2 broadcast domain.
  - Devices in the same VLAN can communicate with each other, even if they are connected to different switches.
  - Devices in different VLANs cannot communicate unless a Layer 3 device, like a router or multilayer switch, routes traffic between them.
  - Access ports are used for end devices.
  - Trunk ports are used between switches and can carry traffic for multiple VLANs.

- Useful commands / steps:
  - Create VLANs in the switch VLAN Database:
    - VLAN 10: `ENG`
    - VLAN 20: `MKT`
    - VLAN 30: `ACT`
  - Configure access ports:
    - `FastEthernet0/1` → VLAN 10
    - `FastEthernet0/2` → VLAN 20
    - `FastEthernet0/3` → VLAN 30
  - Configure trunk ports:
    - Set the GigabitEthernet ports between switches to trunk mode.
    - Allow VLANs 10, 20, and 30 across the trunk links.

- What I observed:
  - ENG PCs were able to ping other ENG PCs.
  - MKT PCs were able to ping other MKT PCs.
  - ACT PCs were able to ping other ACT PCs.
  - PCs on different VLANs could not ping each other.
  - This showed that VLANs separate traffic logically, even when devices are connected to the same physical switch network.

- Answer / explanation:
  - PCs on different VLANs cannot ping each other because each VLAN is its own separate Layer 2 broadcast domain. A switch can forward traffic within the same VLAN, but it cannot route traffic between different VLANs by itself. To communicate between VLANs, a Layer 3 device like a router or multilayer switch is needed.

- Problems / troubleshooting:
  - I had to make sure each PC was connected to the correct switch port for its VLAN.
  - I also had to make sure the trunk ports between switches allowed VLANs 10, 20, and 30.
  - If a same-VLAN ping failed, I checked the PC IP address, VLAN assignment, and trunk port settings.

- Notes for the future:
  - Access ports connect end devices to one VLAN.
  - Trunk ports connect switches and carry multiple VLANs.
  - VLAN numbers and names should be consistent across switches.
  - Devices in different VLANs need routing to communicate.

### Lab 12-1 - Building a WLAN in Packet Tracer

- Summary:
  - In this lab, I configured a wireless LAN in Packet Tracer using a wireless router, WPA2 security, DHCP, and wireless laptop clients. I also connected the wireless network to a wired router and web server.

- Main concepts:
  - A WLAN allows devices to connect to a network wirelessly through an access point or wireless router.
  - SSID is the name of the wireless network.
  - WPA2-Personal uses a passphrase to authenticate wireless clients and encrypt wireless traffic.
  - DHCP automatically assigns IP addresses to devices that join the network.
  - If SSID broadcast is disabled, clients must manually enter the SSID to connect.
  - Wireless clients can access wired network resources if routing and IP settings are configured correctly.

- Useful steps:
  - On the wireless router, set the Internet connection type to Static IP.
  - Configure the wireless router Internet IP as `192.168.1.2`.
  - Set the wireless router gateway to `192.168.1.1`.
  - Enable DHCP on the wireless router.
  - Configure the SSID for the wireless network.
  - Disable SSID broadcast.
  - Set wireless security to WPA2-Personal.
  - Configure a passphrase.
  - On each laptop, manually create a wireless profile using the SSID and passphrase.
  - Use DHCP so the laptops receive IP addresses automatically.
  - Use the laptop web browser to connect to the web server.

- What I observed:
  - Laptop1 was able to connect to the WLAN after manually entering the SSID and WPA2 passphrase.
  - The laptop received network settings through DHCP.
  - Laptop2 and Laptop3 were also able to connect to the wireless network.
  - After the wired router and web server were configured, the laptops could connect to the web server through the browser.

- Problems / troubleshooting:
  - Since SSID broadcast was disabled, I had to manually enter the wireless network name on the laptops.
  - I had to make sure the WPA2 passphrase matched exactly on the wireless router and laptops.
  - I also had to check that DHCP was enabled so the laptops could automatically receive IP addresses.
  - If a laptop could not reach the web server, I checked the laptop wireless connection, IP settings, default gateway, and router connections.

- Notes for the future:
  - Use WPA2-Personal to secure a basic wireless network.
  - If SSID broadcast is off, clients need the exact SSID entered manually.
  - DHCP makes wireless setup easier because clients receive IP addresses automatically.
  - Always check signal/link quality and IP information after connecting a wireless client.
  - When troubleshooting WLAN issues, check SSID, password, DHCP, gateway, and physical/router connections.
