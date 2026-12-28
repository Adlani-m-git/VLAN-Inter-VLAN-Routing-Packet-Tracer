<img width="436" height="364" alt="03-Inter-Vlan-Ping" src="https://github.com/user-attachments/assets/ee05bd60-9d98-4502-80e7-8bb612cda082" /><img width="557" height="326" alt="01-Network-topology" src="https://github.com/user-attachments/assets/2a34368f-ae8c-4678-a69d-9eca4854e9f0" /># LAB: VLANs and Inter-VLAN Routing

**Tools:** Cisco Packet Tracer  
**Topic:** Network Segmentation and Inter-VLAN Routing  
**Method:** Router-on-a-Stick (IEEE 802.1Q)

---

## 1. Project Overview

This lab demonstrates how to divide a single Local Area Network (LAN) into two separate Virtual Local Area Networks (VLANs) and enable communication between them using Inter-VLAN Routing.

The network is implemented using one Cisco router, one Cisco 2960 switch, and two PCs.

The Router-on-a-Stick technique is used to allow a single physical router interface to handle traffic from multiple VLANs through logical subinterfaces.

## 2. Objectives

- Understand network segmentation using VLANs.
- Create and configure VLANs on a Cisco switch.
- Assign switch ports to specific VLANs.
- Configure a trunk link using IEEE 802.1Q.
- Configure Router-on-a-Stick on the router.
- Enable communication between different VLANs.
- Verify connectivity using ICMP ping.

## 3. Network Topology

The topology consists of:

- R1: Cisco Router.
- SW1: Cisco 2960 Switch.
- PC1: Sales department.
- PC2: IT department.

![Network Topology](screenshots/01-Network-topology.png…]()
.png)

## 4. IP Addressing Plan

| Device | Interface | IP Address | Role |
|---|---|---|---|
| R1 | G0/0/0.10 | 10.0.10.1/24 | VLAN 10 Gateway |
| R1 | G0/0/0.20 | 10.0.20.1/24 | VLAN 20 Gateway |
| PC1 | Fa0 | 10.0.10.10/24 | VLAN 10 - SALES |
| PC2 | Fa0 | 10.0.20.10/24 | VLAN 20 - IT |

### VLAN Configuration

| VLAN ID | Name | Network |
|---|---|---|
| 10 | SALES | 10.0.10.0/24 |
| 20 | IT | 10.0.20.0/24 |
| 99 | NATIVE | Native VLAN |

### Switch Port Assignment

| Switch Interface | Mode | Assignment |
|---|---|---|
| Fa0/1 | Trunk | R1 |
| Fa0/2 | Access | VLAN 10 |
| Fa0/3 | Access | VLAN 20 |

## 5. Configuration

### 5.1 Switch Configuration (SW1)

Create the VLANs:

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

Configure the access ports:

```cisco
interface fa0/2
 switchport mode access
 switchport access vlan 10

interface fa0/3
 switchport mode access
 switchport access vlan 20
```

Configure the trunk port:

```cisco
interface fa0/1
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 10,20,99

end
```

### 5.2 Router Configuration (R1)

Enable the physical interface:

```cisco
enable
configure terminal

interface g0/0/0
 no shutdown
```

Configure the subinterface for VLAN 10:

```cisco
interface g0/0/0.10
 encapsulation dot1Q 10
 ip address 10.0.10.1 255.255.255.0
```

Configure the subinterface for VLAN 20:

```cisco
interface g0/0/0.20
 encapsulation dot1Q 20
 ip address 10.0.20.1 255.255.255.0

end
```

## 6. PC Configuration

**PC1 — SALES**

- IP Address: `10.0.10.10`
- Subnet Mask: `255.255.255.0`
- Default Gateway: `10.0.10.1`

**PC2 — IT**

- IP Address: `10.0.20.10`
- Subnet Mask: `255.255.255.0`
- Default Gateway: `10.0.20.1`

## 7. Verification and Testing

The following commands can be used to verify the configuration.

**On SW1:**

```cisco
show vlan brief
show interfaces trunk
```

**On R1:**

```cisco
show ip interface brief
```

**Connectivity test:**

From PC1, test communication with PC2:

```bash
ping 10.0.20.10
```

A successful ping demonstrates communication between devices belonging to different VLANs through the router.

![Inter-VLAN Connectivity Test](screenshots/03-Inter-Vlan-Ping.png…]()
.png)

## 8. Project Structure

```text
VLAN-Inter-VLAN-Routing-Packet-Tracer/
│
├── README.md
├── VLAN-Inter-VLAN-Routing.pkt
│
└── screenshots/
    ├── network-topology.png
    ├── vlan-configuration.png
    └── inter-vlan-ping.png
```

## 9. How to Run the Project

1. Install Cisco Packet Tracer.
2. Clone or download this repository.
3. Open the `.pkt` file using Cisco Packet Tracer.
4. Inspect the router and switch configurations.
5. Test communication between PC1 and PC2.

## 10. Author

**Adlani-m-git**

Computer Science Student

---

*This project was developed for educational purposes as part of learning computer networking and VLAN configuration using Cisco Packet Tracer.*
