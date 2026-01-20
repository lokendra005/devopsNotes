# Docker Networking, Subnetting, and Network Fundamentals

## 1. IP Address Fundamentals

An IP address is a **unique network identifier** assigned to a device on a network following the IP protocol.
An IPv4 address consists of:

* 32 bits
* Expressed in dotted decimal notation
* Each octet ranges from 0–255
* Example: `192.168.10.24`

Conceptual note:

> IP address → unique network identifier assigned to a device on a network that follows IP protocol.

---

## 2. Network Interface Card (NIC)

NIC (Network Interface Card):

* Hardware component connecting machine to network.
* Converts digital data ↔ electrical signals.
* Adds MAC address to frames.
* Transmits/receives frames using CSMA/CD protocol.
* Available in:

  * Wired (RJ45)
  * Wireless (Wi-Fi)

All network traffic—from browsers, containers, VMs—ultimately flows through the NIC.

---

## 3. Ethernet Cable

Physical cable connecting machines/switches.

Categories:

* Cat5e → 1 Gbps
* Cat6 → 10 Gbps (55m)
* Cat6a → 10 Gbps (100m)
* Cat7/8 → Datacenter speeds

Transmits electrical signals (bits).

---

## 4. Network Switch

A Layer-2 device that:

* Connects multiple devices in a LAN
* Forwards frames using MAC addresses
* Maintains MAC address table
* Reduces unnecessary frame broadcasting

Switch operation:

1. Device transmits a frame.
2. Switch reads destination MAC.
3. Consults MAC table.
4. Forwards frame to specific port only.

---

## 5. ARP Protocol

ARP = Address Resolution Protocol.

Purpose:
IP addresses identify devices logically,
but NICs operate using MAC addresses.

Operation:

1. Device A broadcasts → "Who has 192.168.1.20?"
2. Device B responds → "I am 192.168.1.20, MAC = 11:22:33..."
3. Device A stores this in ARP cache.

---

## 6. Gateway

A gateway is the router used to reach networks **outside your subnet**.

Example:
Your system: `192.168.1.10/24`
Destination: `8.8.8.8`
Since 8.8.8.8 is outside /24, traffic routes to gateway → `192.168.1.1`.

---

## 7. NAT (SNAT & DNAT)

### SNAT (Source NAT)

Used for **outbound** internet connections.
Private IP → router substitutes with public IP.

### DNAT (Destination NAT)

Used for inbound traffic (port forwarding).
Example:
External request → public IP:80
Router translates to → `192.168.1.50:80`

---

## 8. Subnetting

Subnetting = Dividing one large network into smaller networks.

Example network:
`192.168.10.0/24`
Total IPs = 256
Calculation:
32 - 24 = 8
2^8 = 256

The `/24` represents the **subnet mask**.

---

## 9. Subnet Reference Table

```
------------------------------------------------------------
network | 1 | 2 | 4 | 8 | 16 | 32 | 64 | 128 | 256 |
------------------------------------------------------------
hosts   |256|128|64|32|16|8|4|2|1|
------------------------------------------------------------
subnet  |/24|/25|/26|/27|/28|/29|/30|/31|/32|
------------------------------------------------------------
```

---

## 10. Creating Three Networks (Engineering, HR, Reception)

Requirement: 3 networks.
Nearest option is **4 networks**, so we subnet /24 into **four /26 networks**.

Each /26 network contains:

32 - 26 = 6
2^6 = 64 IPs.

---

## Engineering Team Network

Range:
`192.168.10.0 - 192.168.10.63`

Network ID: `192.168.10.0`
Broadcast ID: `192.168.10.63`

Notation:
`192.168.10.0/26`

---

## HR Team Network

Range:
`192.168.10.64 - 192.168.10.127`

Network ID: `192.168.10.64`
Broadcast ID: `192.168.10.127`

Notation:
`192.168.10.64/26`

---

## Reception Network (Next Subnet)

Range:
`192.168.10.128 - 192.168.10.191`
Subnet = `/26`

---

## 11. IPv4 Addressing Notes

* IPv4 = 4 numbers separated by `.`
* Each number ranges from 0–255

Examples:
`66.249.70.102/32` → only one device allowed.

`/32` → all 32 bits for network
No bits for hosts.

`/31` → 2 IPs
`/30` → 4 IPs
`/23` → 512 IPs (32 - 23 = 9; 2^9 = 512)

Note:

> 192.168.10.0/23 → size = 512
> Range → 192.168.10.0 to 192.168.11.255

Always select ranges starting from an even block.

Example:
`192.168.0.1/23` → INVALID
Correct:
`192.168.0.0/23`
or
`192.168.2.0/23`

---

## 12. Docker Networking Architecture

Docker utilizes:

* Network namespaces
* veth pairs
* Linux bridges
* iptables
* NAT
* Overlay networks

---

## 12.1 Network Namespace

Each container receives:

* Its own `eth0`
* Its own routing table
* Its own ARP table
* Its own firewall rules

This makes containers appear as separate machines.

---

## 12.2 veth Pairs

A veth pair functions as a virtual Ethernet cable.

One end → container (`eth0`)
Other end → Docker bridge (`vethXYZ`)

---

## 12.3 docker0 Bridge

When Docker installs, it creates a default bridge:

```bash
docker0 → 172.17.0.1/16
```

This bridge:

* Enables container-to-container communication
* Provides private IP addresses
* NATs traffic so containers can access the internet

---

## 13. Docker Network Types

| Type    | Use Case                              |
| ------- | ------------------------------------- |
| bridge  | default container communication       |
| host    | container shares host network stack   |
| none    | no networking                         |
| overlay | multi-host networking (swarm)         |
| macvlan | containers appear as real LAN devices |

---

## 14. Bridge Network (Default)

Create custom bridge:

```bash
docker network create mynet
```

Run containers:

```bash
docker run -d --network mynet --name app1 nginx
docker run -d --network mynet --name app2 busybox
```

Containers can communicate by **name**:

```bash
ping app1
```

---

## 15. Host Network

```bash
docker run --network host nginx
```

Container bypasses namespace isolation and uses host network directly.

---

## 16. None Network

```bash
docker run --network none alpine
```

Container has no network interface.

---

## 17. Overlay Network

Used when containers on separate hosts must communicate:

```bash
docker network create -d overlay myoverlay
```

---

## 18. Container Internet Access (NAT)

Docker uses iptables:

```bash
POSTROUTING MASQUERADE rule
```

Enables:

`container → docker0 → host eth0 → internet`

---

## 19. Port Mapping (-p)

```bash
docker run -p 8080:80 nginx
```

Meaning:

* Host 8080 → Container 80
* Implements DNAT at host level

---

## 20. Network Inspection

```bash
docker network ls
docker network inspect bridge
docker inspect <container>
```

---

## 21. Practical Example: Application + Database

```bash
docker network create backend
docker run -d --network backend --name db mysql
docker run -d --network backend --name app myapp
```

Application connects using hostname `db:3306`.

---
