# Cisco Packet Tracer Assignments

| Assignment | File | Topic |
|---|---|---|
| 1 | `assignment_1.pkt` | Connecting two LANs with a router |
| 2 | `assignment_2.pkt` | Basic LAN with one switch |

Both files were saved with Cisco Packet Tracer 9.2.

---

## Assignment 1: Connecting Two LANs with a Router

### Objective
Connect two different networks through a router so that hosts in one can communicate with hosts in the other.

### Devices
- 1 Cisco 2911 router
- 2 Cisco 2960-24TT switches
- 4 PCs
- Copper straight-through cables

### Topology
```
PC0 ─┐                                  ┌─ PC2
     ├─ Switch0 ─── Router0 ─── Switch1 ─┤
PC1 ─┘          Gi0/1       Gi0/2       └─ PC3
```

### Connections
| From | Port | To | Port |
|---|---|---|---|
| PC0 | Fa0 | Switch0 | Fa0/1 |
| PC1 | Fa0 | Switch0 | Fa0/2 |
| Switch0 | Gi0/1 | Router0 | Gi0/1 |
| Router0 | Gi0/2 | Switch1 | Gi0/2 |
| PC2 | Fa0 | Switch1 | Fa0/1 |
| PC3 | Fa0 | Switch1 | Fa0/2 |

### IP Addressing
| Device | Interface | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|---|
| Router0 | Gi0/1 | 192.168.1.1 | 255.255.255.0 | - |
| Router0 | Gi0/2 | 192.168.2.1 | 255.255.255.0 | - |
| PC0 | Fa0 | 192.168.1.2 | 255.255.255.0 | 192.168.1.1 |
| PC1 | Fa0 | 192.168.1.3 | 255.255.255.0 | 192.168.1.1 |
| PC2 | Fa0 | 192.168.2.2 | 255.255.255.0 | 192.168.2.1 |
| PC3 | Fa0 | 192.168.2.3 | 255.255.255.0 | 192.168.2.1 |

### Router Configuration
```
enable
configure terminal
interface GigabitEthernet0/1
 ip address 192.168.1.1 255.255.255.0
 no shutdown
 exit
interface GigabitEthernet0/2
 ip address 192.168.2.1 255.255.255.0
 no shutdown
 end
copy running-config startup-config
```

No routing protocol or static route is needed, because both networks are directly connected to the router.

### Verification
From PC0, open **Desktop > Command Prompt** and run:
```
ping 192.168.1.3
ping 192.168.2.2
```
Both should receive replies. The first packet may time out while ARP resolves.

---

## Assignment 2: Basic LAN with One Switch

### Objective
Connect two PCs through a switch and test communication within the same network.

### Devices
- 1 Cisco 2960-24TT switch
- 2 PCs
- Copper straight-through cables

### Topology
```
PC0 ─── Switch0 ─── PC1
```

### Connections and IP Addressing
| PC | Switch Port | IP Address | Subnet Mask |
|---|---|---|---|
| PC0 | Fa0/1 | 192.168.10.1 | 255.255.255.0 |
| PC1 | Fa0/2 | 192.168.10.2 | 255.255.255.0 |

No default gateway is needed, because both PCs are in the same network. The switch uses its default configuration (VLAN 1).

### Verification
From PC0, run:
```
ping 192.168.10.2
```
PC1 should reply.

---

## How to Open
1. Install Cisco Packet Tracer (9.2 or later is recommended).
2. Download the `.pkt` file.
3. Open it using **File > Open** and wait for the link lights to turn green.
