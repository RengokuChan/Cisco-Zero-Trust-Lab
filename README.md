# Zero Trust Network Architecture - Cisco Packet Tracer Lab

## 1. Introduction
The objective of this project is to implement a secure network architecture based on the **Zero Trust** model. In this scenario, we assume that the internal network is not inherently safe.

This configuration focuses on:
* **Preventing** unauthorized physical intrusions.
* **Restricting** lateral movements between VLANs.
* **Hardening** infrastructure devices and transport links.

---

## 2. Technical Architecture

### Topology
![Network Topology](img/topology_screenshot.png)  
> **Note:** This architecture features a **3560 Multilayer Switch** as the Core and **2960 Switches** for the Access Layer.

### Addressing Table
| Device | Interface | IP Address | Subnet Mask | Default Gateway | VLAN |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **L3-Core** | Vlan 10 | `192.168.10.254` | `255.255.255.0` | N/A | Admin |
| **L3-Core** | Vlan 20 | `192.168.20.254` | `255.255.255.0` | N/A | Users |
| **L3-Core** | Vlan 99 | `192.168.99.254` | `255.255.255.0` | N/A | Management |
| **PC-Admin** | NIC | `192.168.10.1` | `255.255.255.0` | `192.168.10.254` | 10 |
| **PC-User** | NIC | `192.168.20.1` | `255.255.255.0` | `192.168.20.254` | 20 |

---

## 3. Security Configuration Steps

### A. Core Routing & Inter-VLAN Setup (L3-Core)
First, we define the virtual interfaces (SVI) on the Multilayer Switch to act as gateways and enable the IP routing engine.

```
L3-Core(config)# vlan 10,20,99
L3-Core(config)# ip routing

L3-Core(config)# interface vlan 10
L3-Core(config-if)# ip address 192.168.10.254 255.255.255.0
L3-Core(config-if)# no shutdown

L3-Core(config)# interface vlan 20
L3-Core(config-if)# ip address 192.168.20.254 255.255.255.0
L3-Core(config-if)# no shutdown

L3-Core(config)# interface vlan 99
L3-Core(config-if)# ip address 192.168.99.254 255.255.255.0
L3-Core(config-if)# no shutdown
```

B. Trunk Hardening & Native VLAN Migration
To secure communication between switches, we disable DTP (Dynamic Trunking Protocol) and move the native VLAN to 99 to prevent VLAN Hopping attacks.

# Configuration on L3-Core
```
L3-Core(config)# interface range fa0/1-2
L3-Core(config-if-range)# switchport trunk encapsulation dot1q
L3-Core(config-if-range)# switchport mode trunk
L3-Core(config-if-range)# switchport trunk native vlan 99
L3-Core(config-if-range)# switchport nonegotiate 
``` 


Verification on Access Layer
Verification of the trunk status to ensure the native VLAN mismatch was resolved.

C. Access Layer Security (Port-Security)
On the 2960 switches, we lock down the ports. We limit access to a single MAC address and configure the port to shutdown in case of a violation.
```
Access-Switch(config)# interface fa0/10
Access-Switch(config-if)# switchport mode access
Access-Switch(config-if)# switchport access vlan 10 # (or vlan 20)
Access-Switch(config-if)# switchport port-security
Access-Switch(config-if)# switchport port-security maximum 1
Access-Switch(config-if)# switchport port-security violation shutdown
```

