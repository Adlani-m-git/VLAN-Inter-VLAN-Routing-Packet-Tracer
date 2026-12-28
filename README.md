# LAB 01 — VLANs and Inter-VLAN Routing

**Level:** Beginner  
**Tools:** Cisco Packet Tracer  
**Topic:** Network Segmentation and Inter-VLAN Routing  
**Method:** Router-on-a-Stick (IEEE 802.1Q)  
**Author:** Adlani-m-git

---

## 1. Project Overview

This project demonstrates how to divide a Local Area Network (LAN) into two separate Virtual Local Area Networks (VLANs) and enable communication between them using Inter-VLAN Routing.

The network is implemented using:
- One Cisco router (R1).
- One Cisco 2960 switch (SW1).
- Two PCs (PC1 and PC2).

The Router-on-a-Stick technique allows a single physical router interface to handle traffic from multiple VLANs through logical subinterfaces using IEEE 802.1Q encapsulation.

## 2. Objectives

- Understand network segmentation using VLANs.
- Create and configure VLANs on a Cisco switch.
- Assign switch ports to specific VLANs.
- Configure a trunk link using IEEE 802.1Q.
- Implement Router-on-a-Stick on the router.
- Enable communication between different VLANs.
- Verify network connectivity using ICMP ping.

## 3. Network Topology

The topology consists of two separate departments:

- **VLAN 10 — SALES:** Connected to PC1.
- **VLAN 20 — IT:** Connected to PC2.

Both VLANs are connected to SW1, which communicates with R1 through a trunk link.

![Network Topology](screenshots/01-Network-topology.png)

## 4. IP Addressing Plan

### 4.1 IP Address Configuration

| Device | Interface | IP Address | Role |
|---|---|---|---|
| R1 | G0/0/0.10 | 10.0.10.1/24 | VLAN 10 Gateway |
| R1 | G0/0/0.20 | 10.0.20.1/24 | VLAN 20 Gateway |
| PC1 | Fa0 | 10.0.10.10/24 | SALES |
| PC2 | Fa0 | 10.0.20.10/24 | IT |

### 4.2 VLAN Configuration

| VLAN ID | Name | Network |
|---|---|---|
| 10 | SALES | 10.0.10.0/24 |
| 20 | IT | 10.0.20.0/24 |
| 99 | NATIVE | Native VLAN |

### 4.3 Switch Port Assignment

| Switch Interface | Mode | Connected Device / Assignment |
|---|---|---|
| Fa0/1 | Trunk | R1 — G0/0/0 |
| Fa0/2 | Access | PC1 — VLAN 10 |
| Fa0/3 | Access | PC2 — VLAN 20 |

## 5. Network Configuration

### 5.1 Switch Configuration (SW1)

**Step 1: Create the VLANs**

```cisco
enable
configure terminal

vlan 10
 name SALES

vlan 20
 name IT

vlan 99
 name NATIVE
```

**Step 2: Configure the access ports**

```cisco
interface fa0/2
 switchport mode access
 switchport access vlan 10

interface fa0/3
 switchport mode access
 switchport access vlan 20
```

**Step 3: Configure the trunk port**

```cisco
interface fa0/1
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 10,20,99

end
```

### 5.2 Router Configuration (R1)

**Step 1: Enable the physical interface**

```cisco
enable
configure terminal

interface g0/0/0
 no shutdown
```

**Step 2: Configure the subinterface for VLAN 10**

```cisco
interface g0/0/0.10
 encapsulation dot1Q 10
 ip address 10.0.10.1 255.255.255.0
```

**Step 3: Configure the subinterface for VLAN 20**

```cisco
interface g0/0/0.20
 encapsulation dot1Q 20
 ip address 10.0.20.1 255.255.255.0

end
```

## 6. PC Configuration

Configure the IP settings manually on each PC through Desktop → IP Configuration.

**PC1 — SALES (VLAN 10)**

| Parameter | Value |
|---|---|
| IP Address | 10.0.10.10 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 10.0.10.1 |

**PC2 — IT (VLAN 20)**

| Parameter | Value |
|---|---|
| IP Address | 10.0.20.10 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 10.0.20.1 |

## 7. Verification and Testing

After configuring the router and switch, use the following commands to verify the network.

**On SW1 — Check VLANs:**

```cisco
show vlan brief
```

**On SW1 — Check trunk configuration:**

```cisco
show interfaces trunk
```

**On R1 — Check interface status and IP addresses:**

```cisco
show ip interface brief
```

### Inter-VLAN Connectivity Test

From PC1, open the Command Prompt and test communication with PC2:

```bash
ping 10.0.20.10
```

A successful ping confirms that devices in different VLANs can communicate through the router using Inter-VLAN Routing.

![Inter-VLAN Ping Test](screenshots/03-Inter-Vlan-Ping.png)

### VLAN Configuration Screenshot

![VLAN Configuration](screenshots/02-Vlan-Configuration.png)

## 8. Project Structure

```text
VLAN-Inter-VLAN-Routing-Packet-Tracer/
│
├── README.md
├── lab-VLANs-SALES-IT.pkt
│
└── screenshots/
    ├── 01-Network-topology.png
    ├── 02-Vlan-Configuration.png
    └── 03-Inter-Vlan-Ping.png
```

## 9. How to Run the Project

1. Install Cisco Packet Tracer.
2. Clone or download this repository.
3. Open `lab-VLANs-SALES-IT.pkt` with Cisco Packet Tracer.
4. Inspect the router and switch configurations.
5. Verify the VLAN assignments and trunk configuration.
6. Test connectivity between PC1 and PC2 using the ping command.

## 10. Author

**Adlani-m-git**

Systems Security Student

---

*This project was developed for educational purposes as part of learning computer networking, VLAN configuration, and Inter-VLAN Routing using Cisco Packet Tracer.*
