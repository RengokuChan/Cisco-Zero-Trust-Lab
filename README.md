# Zero Trust Network Architecture - Cisco Packet Tracer Lab

## 1. Introduction
The objective of this project is to implement a secure network architecture based on the **Zero Trust** model. In this scenario, we assume that the internal network is not inherently safe. This configuration focuses on:
* Preventing unauthorized physical intrusions.
* Restricting lateral movements between VLANs.
* Hardening infrastructure devices.

## 2. Technical Architecture

### Topology
![Network Topology](img/topology_screenshot.png)  
*Note: Replace with your actual screenshot from Packet Tracer.*

### Addressing Table
| Device | Interface | IP Address | Subnet Mask | Default Gateway | VLAN |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **L3-Core** | Vlan 10 | 192.168.10.254 | 255.255.255.0 | N/A | Admin |
| **L3-Core** | Vlan 20 | 192.168.20.254 | 255.255.255.0 | N/A | Users |
| **L3-Core** | Vlan 99 | 192.168.99.254 | 255.255.255.0 | N/A | Management |

---

## 3. Security Configuration Steps

### A. Access Layer Security (Port-Security)
To prevent rogue devices from joining the network, we restrict physical access ports to a single authorized MAC address. If an unauthorized device is detected, the port is automatically disabled.

```bash
interface range f0/1-24
 switchport mode access
 switchport port-security
 switchport port-security maximum 1
 switchport port-security violation shutdown
