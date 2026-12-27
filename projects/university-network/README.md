# University Network (CCNA project, Cisco Packet Tracer)

A small two-campus network for a university: staff and students are separated, both campuses reach one web server, and both have Wi-Fi managed by a wireless controller.

**Tool:** Cisco Packet Tracer 9.0.1. **Network file:** [university-network.pkt](university-network.pkt) (passwords in it are lab-only)

## About this project

This was my first time building a network of this size. It was challenging and I ran into several problems along the way. I used Claude, an AI assistant, for guidance on the plan, configuration and troubleshooting, then built and tested the network in Packet Tracer. The problems, their fixes and the one limitation that remains are documented below.

## Topology

![Full network topology](images/topology.png)

![Routers and both campuses](images/topology-routers.png)

![Switches, access points and Wi-Fi laptops](images/topology-access.png)

Six laptops connect over Wi-Fi: four in the main campus and two in the second campus. `ISP` is an extra router that stands in for the internet.

## Addressing

| Network | Address |
|---|---|
| VLAN 10, Staff and main Wi-Fi | `192.168.10.0/24` (IPv6 `2001:DB8:10::/64`) |
| VLAN 20, Students | `192.168.20.0/24` |
| Second campus | `192.168.30.0/24` |
| Router links | `192.168.100.0/30`, `.4/30`, `.8/30` |
| Router loopbacks | `192.168.255.1-3/32` |
| Web and DNS server | `192.168.10.10` |

## What is configured

- Hostnames, enable secret, console password, banner, and SSH-only remote access
- VLAN 10 and 20, trunks, and router-on-a-stick on `R2`
- Two LACP EtherChannels and PortFast on device ports
- DHCP for both campuses
- OSPF area 0 between three routers, with a default route shared by `R1`
- DNS and HTTP, so the site opens at `www.university.com`
- One wireless controller per campus with lightweight access points and WPA2-PSK
- IPv6 with SLAAC on VLAN 10
- Port security on one PC port, and unused switch ports shut down

## Results

**Ping from the second campus to a PC in the main campus** (the first request is lost, the rest get replies)

![Ping between campuses](images/ping-between-branches.png)

**Website opened by name from the second campus**

![Website](images/website-by-name.png)

**Ping from a Wi-Fi laptop to the server**

![Wi-Fi ping](images/wifi-ping-server.png)

## Problems I hit and how I fixed them

| Problem | Cause | Fix |
|---|---|---|
| EtherChannel stayed down | Automatic cabling used different ports, and each switch pair had only one cable | Showed port labels, matched the configuration to the real ports, added the second cable, checked with `show etherchannel summary` |
| A PC got `192.168.1.x` instead of an address from the router | Another device on the VLAN, not yet configured, was answering DHCP | Shut the server and controller ports to confirm it, then gave them static addresses |
| Website did not open by name | A second-campus PC got a wrong address with no DNS server, from the unconfigured controller | Set the controller's static address and renewed the PC's address |
| IPv6 ping timed out | The PC had no IPv6 address yet | Switched IPv6 to Static and back to Automatic |
| A main-campus laptop joined a second-campus access point | Both Wi-Fi networks had the same name and password | Gave the second campus a different password |
| One access point link stayed down | Not identified; power, port and cable checks did not fix it | Replaced the access point |

## Known limitation

The project asks for each laptop to use a different access point. I could not achieve this: several laptops associate with the same one. Turning access points off and on did not give a stable result, and Packet Tracer gave me no direct way to choose the access point for a laptop.
