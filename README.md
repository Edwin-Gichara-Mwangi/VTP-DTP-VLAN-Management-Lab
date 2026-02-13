# VTP & DTP VLAN Management Lab

![VTP and DTP Network Topology](./Diagrams/VTP%20DTP.png)

---

## 1. Project Overview

This project demonstrates the practical implementation of
**VLAN Trunking Protocol (VTP)** and **Dynamic Trunking Protocol (DTP)**
in a multi-switch Cisco network.

The lab focuses on how VLAN information is distributed across switches,
how trunk links are manually controlled, and how different VTP modes
(server, client, transparent) behave in a real network.

The entire project was designed, configured, and tested using
**Cisco Packet Tracer**.

---

## 2. Network Topology Description

The topology consists of **three interconnected switches**:

- **Switch0** – VTP Server
- **Switch1** – VTP Transparent
- **Switch2** – VTP Client

All switches are connected using **GigabitEthernet trunk links**
with **DTP disabled** to ensure manual trunk control.

End devices (PCs) are placed in different VLANs to verify VLAN
propagation and trunk functionality.

---

## 3. VLAN Design

| VLAN | Network | Purpose |
|----|----|----|
| 10 | 10.0.0.0/26 | User VLAN |
| 20 | 10.0.0.64/26 | User VLAN |
| 30 | 10.0.0.128/26 | User VLAN |
| 40 | 10.0.0.192/26 | User VLAN |

---

## 4. VTP Configuration Summary

- **VTP Domain:** CCNA
- **Switch0:** VTP Server
- **Switch1:** VTP Transparent
- **Switch2:** VTP Client

VLANs are created on the VTP Server and propagated to the VTP Client.
The Transparent switch maintains local VLANs independently.

---

## 5. DTP Configuration Summary

- DTP is disabled using `switchport nonegotiate`
- Trunk links are manually configured
- Ensures predictable and secure trunk behavior

---


---

## 7. Tools Used

- Cisco Packet Tracer
- Cisco IOS CLI
- VLAN, VTP, and DTP configuration

---

## 8. Author

**EDWIN MWANGI**  
Networking & ICT  
Cisco Switching & VLAN Management Lab
