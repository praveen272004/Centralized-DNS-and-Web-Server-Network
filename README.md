# Centralized DNS and Web Server Network

A Cisco Packet Tracer project that simulates a centralized DNS and web server infrastructure connecting multiple branch networks through a common routing architecture. The project demonstrates domain name resolution, HTTP web hosting, static routing, and end-to-end communication using Cisco networking devices.

---

## Network Topology

![Centralized DNS and Web Server Network](Topology_Design.png)

---

## Project Overview

This project demonstrates a centralized network services architecture where multiple branch networks communicate through a common routing infrastructure. A dedicated DNS server provides hostname resolution, while multiple HTTP web servers host websites that are accessible using domain names. The topology simulates a practical network environment for learning server deployment, routing, and network service integration.

---

## Features

- Centralized DNS Server
- HTTP Web Server Hosting
- Multi-Branch Network Connectivity
- Static Routing
- Domain Name Resolution
- Website Accessibility
- End-to-End Communication
- Client-to-Server Communication
- Cisco IOS Configuration
- Network Service Verification

---

## Network Architecture

### Branch Networks

- Chennai
- Bangalore
- Hyderabad
- Pune

### Routing Infrastructure

- Central Router
- Point-to-Point Router Links
- Static Routing Between Networks

### Network Services

- DNS Server
- Azure Web Server
- CCNA Web Server
- HTTP Services

---

## Server Configuration

| Server | Purpose |
|---------|---------|
| DNS Server | Resolves domain names to IP addresses |
| Azure Web Server | Hosts the Azure website |
| CCNA Web Server | Hosts the CCNA website |

---

## Technologies Used

- Cisco Packet Tracer
- Cisco IOS CLI
- Cisco 2811 Routers
- Cisco 2960 Switches
- IPv4 Addressing
- Static Routing
- DNS
- HTTP
- Client-Server Architecture

---

## Project Files

| File | Description |
|------|-------------|
| `Project_server_and_services.pkt` | Cisco Packet Tracer project |
| `Topology_Design.png` | Network topology |
| `Output_1.png` | Azure website verification |
| `Output_2.png` | CCNA website verification |
| `README.md` | Project documentation |

---

## Verification

The project successfully demonstrates:

- ✅ End-to-End Network Connectivity
- ✅ Static Routing Verification
- ✅ DNS Name Resolution
- ✅ Azure Website Accessibility
- ✅ CCNA Website Accessibility
- ✅ Client-to-Server Communication
- ✅ Domain-Based Website Access
- ✅ Successful HTTP Communication

---

## Output

### Azure Website Verification

The DNS server successfully resolves the Azure domain name, allowing clients to access the hosted web application.

![Azure Website](Output_1.png)

---

### CCNA Website Verification

The DNS server resolves the CCNA domain name and provides successful access to the hosted website across the network.

![CCNA Website](Output_2.png)

---

## Real-World Applications

This architecture is commonly used in:

- Corporate Office Networks
- Educational Institutions
- Banking Networks
- Government Organizations
- Campus Networks
- Data Center Environments
- Multi-Branch Organizations

---

## Learning Outcomes

- Network Design
- Static Routing Configuration
- DNS Server Configuration
- HTTP Server Configuration
- Domain Name Resolution
- Client-Server Communication
- Cisco IOS CLI
- Network Service Deployment
- Network Troubleshooting

---

## Prerequisites

- Cisco Packet Tracer 8.x or later

### Basic Knowledge

- Computer Networks
- IPv4 Addressing
- Static Routing
- Cisco IOS CLI
- DNS
- HTTP
- Client-Server Networking

---

## How to Run

1. Clone the repository.

```bash
git clone https://github.com/praveen272004/Centralized-DNS-and-Web-Server-Network.git
```

2. Open **Project_server_and_services.pkt** using Cisco Packet Tracer.

3. Run the project in **Realtime** or **Simulation** mode.

4. Verify:

   - End-to-End Connectivity
   - Static Routing
   - DNS Name Resolution
   - Azure Website Accessibility
   - CCNA Website Accessibility
   - HTTP Communication

---

## Case Study

An organization with branch networks in **Chennai, Bangalore, Hyderabad, and Pune** requires centralized network services to simplify website hosting and domain name management. Instead of deploying separate servers at every location, a centralized DNS server maintains domain records while dedicated HTTP servers host organizational websites. Users across all branch networks can access services using domain names rather than IP addresses, improving usability, simplifying administration, and providing a scalable network service architecture.

---

## Author

**Praveen M**

---

⭐ If you found this project useful, consider giving it a **Star** on GitHub!
