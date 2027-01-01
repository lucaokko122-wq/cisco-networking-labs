# VLANs and shared web access in Cisco Packet Tracer

I built a small network for Accounting and IT. Both departments needed access to the same web server. I put the server in its own VLAN and configured an IPv4 access control list (ACL) to restrict traffic between departments.

**[One-page overview (PDF)](Cisco_VLAN_Lab_EN.pdf)** · [Configuration notes](CONFIGURATION.md) · [Test results and next checks](VALIDATION.md)

## What worked

Before I applied the ACL, **each client received 4 of 4 ping replies** from the server. Both clients also loaded its web page. I then applied the ACL to the two client subinterfaces. The final traffic tests are still open.

![Packet Tracer topology with two switches, one router, ten clients and a server](evidence/topology.png)

## Address plan

| VLAN | Purpose | Subnet | Gateway | Test endpoint |
| --- | --- | --- | --- | --- |
| 2 | Accounting | `192.168.2.0/24` | `192.168.2.1` | `192.168.2.10` |
| 3 | IT | `192.168.3.0/24` | `192.168.3.1` | `192.168.3.10` |
| 20 | Web server | `192.168.20.0/24` | `192.168.20.1` | `192.168.20.10` |

I assigned addresses to one client in each department and the server. The remaining eight clients were outside the test.

## How traffic reaches the server

Two Cisco 2960 switches carry VLANs 2 and 3 over their trunk. The server connects directly to Switch0 in VLAN 20. A second trunk connects Switch0 to a Cisco 1941 router and carries all three VLANs. The router uses one subinterface per gateway, a design known as router-on-a-stick.

The filter permits TCP connections to port 80 on the server. A client should still be able to open the site even when ping fails. The [test plan](VALIDATION.md) checks those outcomes separately.

*Luca Presa · Personal lab · 18 December 2026*

This repository contains my notes, selected configuration commands and seven screenshots from the lab. The original Packet Tracer project file is not included.
