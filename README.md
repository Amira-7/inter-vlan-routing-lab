![Project Cover](network-project-cover.jpg)

# Inter-VLAN Routing Lab (Router-on-a-Stick)

A Cisco Packet Tracer networking lab implementing Inter-VLAN Routing across four segmented VLANs—including an IoT network—using **802.1q trunking** and **Router-on-a-Stick** subinterfaces.

## Overview

This project demonstrates how to segment a network into multiple **VLANs** (including a dedicated **IoT** segment) and enable communication across them using a router (`R-GW`) and two switches (`SW-Core` and `SW-Access`) connected over `802.1q` trunk links.

## Network Architecture & VLANs

* **Router:** `R-GW` (Router-on-a-Stick)
* **Switches:** `SW-Core` and `SW-Access` connected via `802.1q` trunk links
* **VLAN 10 (Admin & Server):** `Server-Corp` (`192.168.10.10`), `PC-Admin` (`192.168.10.11`)
* **VLAN 20 (Employee LAN):** `Emp 1` (`192.168.20.10`), `Emp 2` (`192.168.20.11`), `Emp 3` (`192.168.20.12`) via `AP-Emp`
* **VLAN 30 (IT):** `IT-PC 1` (`192.168.30.10`), `IT-PC 2` (`192.168.30.11`)
* **VLAN 40 (IoT Network):** `IoT-Gateway`, `Motion-Sensor` (`192.168.40.10`), `Smart-Cam` (`192.168.40.11`)

## Lab Walkthrough & Verification

### 1. Network Topology
Overview of the four segmented VLANs (`VLAN 10, 20, 30, 40`), endpoints, switches, and router connections.

![Network Topology](1-network-topology.png)

### 2. Access Switch Trunk Configuration
Verification of `802.1q` trunking status on `Gig0/1` of `SW-Access` allowing VLANs `1,10,20,30,40`.

![SW-Access Trunk](2-sw-access-trunk.png)

### 3. Core Switch Trunk Configuration
Verification of `802.1q` trunking status on `Gig0/1` and `Gig0/2` of `SW-Core`.

![SW-Core Trunk](3-sw-core-trunk.png)

### 4. Inter-VLAN Ping Test (VLAN 20 to VLAN 10)
Successful ping from wireless client Emp3 (VLAN 20) to Server-Corp (VLAN 10), confirming inter-VLAN connectivity with 0% packet loss.

![Emp3 to Server-Corp Ping Test](4-emp3-to-server-ping.png)

### 5. Inter-VLAN Ping Test (VLAN 20 to VLAN 30)
Testing cross-VLAN reachability from `Emp 3` (`VLAN 20`) to `192.168.30.10` (`VLAN 30`) with `0%` packet loss.

![Ping Test](5-ping-inter-vlan-test.png)

### 6. ICMP / PDU Connectivity Tests
Verification of successful ICMP/PDU tests across VLANs—including from `Motion-Sensor` (`VLAN 40`) to `IT-PC 1` (`VLAN 30`).

![PDU Successful Status](6-pdu-successful-status.png)

### 7. Web Server Access Verification
Accessing the web server (`http://192.168.10.10`) from the browser on `PC-Admin` to confirm end-to-end service reachability.

![Web Server Access](7-web-server-access.png)

## Key Takeaways

* **Network Segmentation:** Separating devices into VLANs—including a dedicated IoT network—helps organize traffic and reduce broadcast domains.
* **Trunking & Routing:** `802.1q` trunk links carry multiple VLANs between switches while the router handles inter-VLAN routing.
* **Multi-Step Verification:** Combining trunk status checks, `ping` tests, PDU status logs, and browser access confirms that routing works end to end.
