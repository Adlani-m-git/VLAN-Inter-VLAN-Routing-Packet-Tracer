# LAB 02: HSRP Gateway Redundancy

**Level:** Intermediate | **Tool:** Cisco Packet Tracer

## Objective
Two routers share one virtual gateway (VIP). If R1 fails, R2 takes over and the PCs keep the same gateway.

## Topology
![Topology](screenshots/01-topology.png)

## IP Plan
| Device | Interface | Address | Role |
|---|---|---|---|
| R1 | G0/0/0 | 10.0.10.2/24 | Active (priority 110) |
| R2 | G0/0/0 | 10.0.10.3/24 | Standby (priority 100) |
| VIP | HSRP group 1 | 10.0.10.1 | Default gateway |
| PC1 | Fa0 | 10.0.10.10/24 | VLAN 10 |
| PC2 | Fa0 | 10.0.10.11/24 | VLAN 10 |

## Configuration

### R1
```
enable
configure terminal
hostname R1
interface g0/0/0
 ip address 10.0.10.2 255.255.255.0
 standby version 2
 standby 1 ip 10.0.10.1
 standby 1 priority 110
 standby 1 preempt
 no shutdown
end
write memory
```

### R2
```
enable
configure terminal
hostname R2
interface g0/0/0
 ip address 10.0.10.3 255.255.255.0
 standby version 2
 standby 1 ip 10.0.10.1
 standby 1 priority 100
 standby 1 preempt
 no shutdown
end
write memory
```

### Switch
```
enable
configure terminal
hostname sw
vlan 10
 name USERS
interface range g0/1-2, f0/1-2
 switchport mode access
 switchport access vlan 10
end
write memory
```

## Verification
`show standby brief` shows R1 Active and R2 Standby.

![Before failover](screenshots/02-standby-before.png)

## Failover Test
1. On PC1: `ping -t 10.0.10.1`
2. On R1: `shutdown` on G0/0/0. R2 becomes Active.
3. On R1: `no shutdown`. R1 becomes Active again (preempt).

![R2 Active](screenshots/03-failover-r2-active.png)
![Ping](screenshots/04-ping-failover.png)

**Result:** 187 packets sent, 183 received, 4 lost (3 during failover, 1 when R1 returned).

## Credit
Lab statement from [ROUIMI-NETWORK/network-labs](https://github.com/ROUIMI-NETWORK/network-labs).