# Module 10 — DHCP, NAT and PAT

- DHCP server with pools for MZ, VLAN 10 and VLAN 20, DHCP relay on the core routers.
- WEB and DNS servers in the DMZ.
- Static NAT for the web server (10.0.0.10 ↔ 203.0.113.10), OSPF area 0.
- 38 devices, 50 links.

Open `Assignment-10-DHCP-NAT-FIXED.pkt` in Cisco Packet Tracer.

## My working files

- `Cisco_Project_6-b6075739.pkt` — the starting file before the fix (no DHCP or NAT yet).
- `Cisco_Project_7.pkt` — intermediate version: the Module 9 topology with the internet zone added.
- `Cisco_Project_8.pkt` — my hands-on version with NAT and the internet zone. Note: this copy has a duplicate IP (10.0.0.10 on Server0 and Server3), so use the FIXED file above for the clean lab.
