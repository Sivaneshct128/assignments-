# Networking_Assignments
Cisco Packet Tracer networking practicals, including network topologies, router and switch configurations, IP addressing, client-server communication, and network connectivity testing.

# Cisco Packet Tracer Labs

## Assignment 1: Router and Switch Network Topology

### Network Devices
- 1 Cisco 2911 Router
- 2 Cisco 2960 Switches
- 4 PCs

### Network Configuration

| Device | IP Address |
|---|---|
| PC0 | 192.168.1.2 |
| PC1 | 192.168.1.3 |
| PC2 | 192.168.2.2 |
| PC3 | 192.168.2.3 |

### Subnet Mask
255.255.255.0

### Router Interfaces
- G0/0: 192.168.1.1
- G0/2: 192.168.2.1

### Objective
To establish communication between four PCs connected through two switches using a Cisco router.

### Testing
Network connectivity was verified using the ping command.

### Result
Successfully established communication between all four PCs across two different networks.

### Software
Cisco Packet Tracer


# Assignment 2: Client-Server Communication Using Cisco Packet Tracer

## Aim
To establish communication between a server and a client using a network switch in Cisco Packet Tracer.

## Requirements
- 1 Cisco 2960 Switch
- 2 PCs
- 2 Copper Straight-Through cables

## IP Configuration

| Device | IP Address | Subnet Mask |
|---|---|---|
| PC0 (Server) | 192.168.10.1 | 255.255.255.0 |
| PC1 (Client) | 192.168.10.2 | 255.255.255.0 |

## Procedure
1. Place one switch and two PCs in Cisco Packet Tracer.
2. Connect both PCs to the switch using Copper Straight-Through cables.
3. Configure static IP addresses for both PCs.
4. Open the command prompt on the client PC.
5. Use the ping command to communicate with the server.
6. Repeat the test from the server to the client.

## Result
Successfully established bidirectional network communication between the server and client using a Cisco 2960 switch. Connectivity was verified using the ping command.
