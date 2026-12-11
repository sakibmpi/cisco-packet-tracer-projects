# Module 11 — ACL Configuration

- Standard ACL 10 on both core routers: the external network 203.0.113.0 is denied and all internal networks are permitted, applied on the MZ zone interface.
- Extended ACL 110 on INT-RTR: the zone 40 manager (40.0.0.10) is permitted for web access and the zone 50 manager (50.0.0.10) is permitted for FTP access; all other traffic from zone 40 and 50 is denied, everything else is permitted.
- Verified: ping from Outside_Host to the MZ host (60.0.0.10) is unreachable, PC4 reaches the MZ host, PC5 (zone 40) cannot reach the internet host (203.0.113.8), PC0 can.
- 39 devices, 50 links.

Open `Cisco_Project_9.pkt` in Cisco Packet Tracer.
