# TCP / IP

TCP (Transmission Control Protocol) is a communication protocol to ensure data is sent and received accurately between devices.

It's a list of rules/standards which are divided into layers.

## Protocols Layers

| TCP/IP layer | What it does | Examples |
|---|---|---|
| **4. Application** | Provides network services used by applications. | HTTP, HTTPS, SMTP, DNS, DHCP |
| **3. Transport** | Carries data between programs on two devices; ports identify the relevant service. | TCP, UDP |
| **2. Internet** | Addresses and routes packets between networks. | IP, ICMP |
| **1. Link (Network Access)** | Moves data across the local network; includes link and physical transmission details. | Ethernet, Wi‑Fi |

## LAN

A LAN (Local Area Network) and had a network of devices talking to each others within a limited range.

For eg. your home network has multiples devices talking to each others, like the PC to the printer.

## IP

IP (Internet Protocol) is the logical address of a device in the network allocated by a router.

It helps identifie and locate a device on a LAN. It also allows devices to communicate with each others.

Each device has its unique IP address:
- IPv4 (32-bit): eg. *192.168.1.1*
- IPv6 (128 bit): eg. *2001:0db8:85a3:0000:0000:8a2e:0370:7334*

### IPv4
The IPv4 is seperated between 4 octets:

| 192. 168. 1.     | 1.           |
|:----------------:|:------------:|
| Network Portion  | Host Portion |

### Host
A host is a device like a phone or a computer for eg.
It will always be assigned a usable IP address.

### Network IP Addresses
There are always 2 IP addresses reserved in a network:
1. Network Address (first IP of the network - Identifies the subnet itself)  
	**192.168.1.0**
2. Broadcast Address (last IP of the network - Used to send a message to all devices on that subnet)  
	**192.168.1.255**

Usable IP range (in this network):  
192.168.1.**1** - 192.168.1.**254**

Here is an example of a LAN:  

![lan example](./img/LAN.png)

# Subnet

A subnet, or subnetwork, is a logical subdivision of an IP network.

It defines a range of IP addresses of a network and identifies whether a host belongs to a network.

The practice of dividing a network into two or more networks is called subnetting.

It is represented by a CIDR notation (subnet mask), like so:  
192.168.1.0 **/24**

Subnetting divides one large IP network into smaller networks. It’s useful because it:

- **Limits broadcast traffic**: devices in one subnet don’t receive every local broadcast from the others, reducing unnecessary network traffic.

- **Organizes devices**: you can group devices by team, location, or purpose.

- **Makes routing and troubleshooting clearer**: routers can direct traffic between subnets, and network issues are easier to isolate.

- **Supports access controls**: administrators can apply different rules between segments. Subnetting helps create separation, but security still depends on the rules and configuration.

For example, a company might put employee computers, guest Wi‑Fi, and servers in separate subnets rather than treating them as one large network.

## Subnet Mask

A subnet mask is a 32-bit number used in IPv4 networking that helps divide an IP address into two components: the network portion and the host portion.

It determines which part of the IP address identifies the network and which part identifies the device (host) on that network. This concept is key to organizing and securing IP networks.

In decimal:
| 255. 255. 255.   | 0.           |
|:----------------:|:------------:|
| Network Portion  | Host Portion |

Or in binary:
| 11111111. 11111111. 11111111.   | 00000000.           |
|:-------------------------------:|:-------------------:|
| Network Portion                 | Host Portion        |

It is useful to be able to convert to bits and vice-versa in network configuration.

Here is a simple network example:

![subnet example](./img/subnet.png)

Here, we can see that all these devices belong to the same network because they have the same subnet mask.

## Subnet Range

How do we know what the range of a subnet is ?

Take this example here:

![another subnet example](./img/subnet_2.png)

The subnet mask is **/25** (or **255.255.255.128**). To find the subnet size in the last octet, you need to do calculations.

### Find the range using the decimal notation

`256 - 128 = 128`

So each `/25` subnet contains **128 total addresses**.

In a standard IPv4 subnet, one address is reserved as the network address and one as the broadcast address. Subtract those two:

`128 - 2 = 126 usable host addresses`

With this mask, the ranges are `.0–.127` and `.128–.255`.

### Find the range using the CIDR notation

You can also calculate using the /25 CIDR notation:

A `/25` prefix means **25 of the 32 bits** in an IPv4 address are for the network. That leaves **7 bits** for addresses within each subnet:

`32 - 25 = 7`

Each bit can be either `0` or `1`, so the subnet has:

`2^7 = 128 total addresses`

In a standard IPv4 subnet, one address is reserved as the network address and one as the broadcast address:

`128 - 2 = 126 usable host addresses`

So a `/25` has **128 total addresses** and **126 normally usable host addresses**.

# Switch

A switch is a physical device inside a LAN that connects multiple devices and allows simlultaneous communication.

It manages traffic, forwarding data to intended recipient and can be connected to a router.

Most home routers have several Ethernet ports that act as a small built-in switch, and Wi‑Fi connects devices too.

You’d add a separate switch if you need more wired Ethernet ports or want to connect many wired devices on the same local network.

*switch* = connects devices within a network  
*router* = connects networks

# Router

A router is a physical networking device that sits between the LAN and the external network (for eg. the internet).

It operates between the LAN and the WAN (Wide Area Network), connecting the LAN to the WAN.

Routers can have multiple IP addresses for different networks and it uses routing tables to determine the best path for data to travel and forwards data packets between the multiple networks.

For example, a mobile phone wants to connect to the internet, it will send a request to the router and the router then connects it to the internet.

# Gateway

A gateway and a router is often the same device, though functions differently.

The gateway serves as a gate between 2 networks, allowing them to communicate.

It has a single IP address (the router IP adddress) that serves as the entry and exit point for the network.

A router directs data between networks. A gateway connects one network or system to another, sometimes translating between different protocols or formats.

In a typical home network, your router is also the default gateway: devices send internet-bound traffic to it, and it forwards that traffic to your internet provider. So the terms describe different roles, but one device can do both.

## Default gateway

A default gateway is the device a computer sends traffic to when it doesn’t have a more specific route for the destination.

At home, it’s usually your router’s local address—for example, 192.168.1.1—and the router forwards that traffic toward the internet or another network.

# Routes

A route is an instruction that tells a router where to send network traffic to reach a destination.

For example, your router might have:

- **A route for devices on your home network**: keep that traffic local.
- **A default route for other destinations**: send that traffic toward your internet provider.

A route tells a device where to forward a packet when the destination isn’t directly reachable on its own subnet. It has two parts:

- **Destination**: the target network, written as an address and mask (for example, 192.168.2.0/24). default or 0.0.0.0/0 means “use this route for any destination without a more specific route.”
- **Next hop**: the IP address of the next router to send the packet to.

For example, if a client needs to reach a different subnet, its route usually points to the router interface on the client’s own subnet. That next-hop address must be reachable directly from the client.

# OSI Layers

The **OSI model** is a seven-layer framework for describing how network communication works. From lowest to highest:

1. **Physical** — Signals and hardware: cables, radio waves, connectors.
2. **Data Link** — Communication on the local link; uses MAC addresses. Ethernet and Wi-Fi operate here.
3. **Network** — Moves packets between networks using IP addresses and routing.
4. **Transport** — End-to-end delivery between applications; TCP and UDP.
5. **Session** — Starts, manages, and ends communication sessions.
6. **Presentation** — Data formats, encoding, compression, and encryption.
7. **Application** — Network services used by applications, such as HTTP, DNS, and email protocols.

A useful shortcut: **switches mostly operate at Layer 2; routers at Layer 3.** The model is a way to organize concepts—real network protocols don’t always fit neatly into just one layer.
