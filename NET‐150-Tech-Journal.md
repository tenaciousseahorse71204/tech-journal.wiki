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