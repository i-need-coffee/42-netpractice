_This project has been created as part of the 42 curriculum by sjolliet_

# Netpractice - 42 Common Core

## Description

**NetPractice** is a 42 networking project designed to introduce the fundamentals of computer networking through practical exercises.

The goal of this project is to understand how devices communicate within a network and how to configure IP addresses, subnet masks, routers, and routing tables to establish correct connections.

Through 10 progressive levels, the project provides interactive networking exercises in which each network must be configured correctly to allow communication between the different devices.

The project focuses on developing a solid understanding of networking fundamentals, including:

- TCP/IP addressing and IPv4
- Subnet masks and CIDR notation
- Default gateways
- Routers and switches
- Routing tables and static routes
- The OSI model and its different layers

## Instructions

### Requirements

- A web browser
- A shell able to execute run.sh (it starts a small local web server for the training interface)
- Access to the project archive (net_practice.1.10)

There is nothing to compile or install.

### Training Interface

1. Download the project archive from the subject page and extract it.
2. From the extracted folder, launch the interface:  
	```sh
	./run.sh
	```
	If the script is not executable, run `chmod +x run.sh` first.
3. Open the address printed in the terminal in your browser.
4. Enter your 42 login to access to the training interface or use the evaluation mode (no login needed).
5. Solve the different levels by filling up the fields and click **Check again** to test your configuration. The log at the bottom explains which goal failed and at which step the packet was lost.
6. When every goal is met, the level is complete and the next one becomes available.

### Export Configurations

Once a level is solved, click **Get my config** to download its configuration as a file.

Do this for each of the 10 levels before moving on, since the file is what proves that you solved the level with your own login.

### Submission Requirements

- The repository must contain **10 exported configuration files, one per level (1 to 10), placed at the root of the repository**.
- This `README.md` must also be at the root.
- Only the content of the Git repository is evaluated, so check with `ls` at the root that all 10 files are present before pushing.

Expected layout:

```
.
├── README.md
├── level1.json
├── level2.json
├── ...
└── level10.json
```

During the defense, the evaluated student solves 3 random levels in the evaluation mode within a limited time, without external tools other than a simple calculator.

## Resources

### Concepts studied

| Concept | What it is | Key points |
|---|---|---|
| **TCP/IP** | Set of communication rules, organised in 4 layers | Application (HTTP, DNS), Transport (TCP, UDP), Internet (IP, ICMP), Link (Ethernet, Wi‑Fi) |
| **LAN** | Local Area Network: devices communicating within a limited range | e.g. a home network (PC ↔ printer) |
| **IP address** | Logical address that identifies and locates a device on a network | IPv4 = 32 bits (`192.168.1.1`), IPv6 = 128 bits |
| **IPv4 structure** | 4 octets split into a network portion and a host portion | The subnet mask decides where the split is |
| **Host** | A device (phone, computer…) on the network | Always gets a usable IP address |
| **Network address** | First IP of a subnet; identifies the subnet itself | e.g. `192.168.1.0`, not assignable to a host |
| **Broadcast address** | Last IP of a subnet; reaches all devices on it | e.g. `192.168.1.255`, not assignable to a host |
| **Subnet** | Logical subdivision of an IP network | Limits broadcast traffic, organises devices, eases routing and troubleshooting, supports access rules |
| **Subnet mask** | 32-bit number separating network bits (1s) from host bits (0s) | `255.255.255.0` = `/24` = `11111111.11111111.11111111.00000000` |
| **CIDR notation** | Number of network bits, written after a slash | `192.168.1.0/24` |
| **Subnet range** | Total addresses = `2^(32 - prefix)`, or `256 - mask octet` | `/25` → 128 addresses, 126 usable (minus network and broadcast); ranges `.0–.127` and `.128–.255` |
| **Switch** | Connects devices *within* one network | Forwards data to the intended recipient; OSI layer 2 |
| **Router** | Connects *different* networks (LAN ↔ WAN) | One IP per network it is attached to; uses a routing table; OSI layer 3 |
| **Gateway** | Entry and exit point between two networks | Often the same device as the router, but a different role |
| **Default gateway** | Where a host sends traffic when it has no more specific route | Usually the router's address on the host's subnet, e.g. `192.168.1.1` |
| **Route** | Instruction telling where to send traffic for a destination | Destination (`192.168.2.0/24`, or `default` / `0.0.0.0/0`) + next hop (must be directly reachable) |
| **OSI model** | 7-layer framework describing network communication | Physical, Data Link, Network, Transport, Session, Presentation, Application |

### References
- **Youtube video to learn the concepts introduced in the project**  
https://www.youtube.com/watch?v=HQUw0CfQWAM
- **Article to learn about the network address**  
https://www.geeksforgeeks.org/computer-networks/what-is-a-network-address/
- **Wikipedia page on subnet**  
https://en.wikipedia.org/wiki/Subnet
- **Article on subnet mask**  
https://www.portnox.com/cybersecurity-101/networking/what-is-a-subnet-mask/
- **Article on TCP/IP Model**  
https://www.geeksforgeeks.org/computer-networks/tcp-ip-model/
- **Game to learn about subnets ranges**  
https://subnetipv4.com/
- **IP Subnet Calculator**  
https://www.calculator.net/ip-subnet-calculator.html

### AI Usage
AI tools were used as learning and productivity aids for :
- Understanding why we use subnetting
- Explaining how to calculate subnets ranges
- Asking questions on certain concepts like switches or gateways
- Improving the README file
