[Overview](README.md) / Validation

# Can both departments reach the web server?

## Recorded before filtering

I sent four echo requests from each client to `192.168.20.10`. I then opened `http://192.168.20.10` in each Packet Tracer browser to test the application separately.

| Client | Ping replies | Packet loss | HTTP |
| --- | --- | --- | --- |
| PC1 | 4 of 4 | 0% | Loaded “Hello world” |
| Laptop0 | 4 of 4 | 0% | Loaded “Hello world” |

![PC1 and Laptop0 each received four replies](evidence/ping.png)

![Both client browsers loaded the test page](evidence/http.png)

## After applying WEB_ACCESS

I recorded the [commands assigning the ACL](evidence/acl-setup.png) and the [rule listing](evidence/acl-rules.png). The following table is my plan for the next run. The expected outcomes come from the rules.

| From | Test | Expected outcome | Status |
| --- | --- | --- | --- |
| Both clients | Open `http://192.168.20.10` in a fresh browser session | Page loads on each client | Pending |
| Both clients | `ping 192.168.20.10` | No echo replies from the server | Pending |
| Accounting client | `ping 192.168.3.10` | No echo replies from IT | Pending |
| IT client | `ping 192.168.2.10` | No echo replies from Accounting | Pending |

### How I will check the result

1. Verify the addresses and gateways on both clients. Check the router link and the current forwarding VLANs on Switch0.
2. On the router, check the inbound ACL on `G0/0.2` and `G0/0.3`. Record `show access-lists` before testing.
3. Run each test separately. In Simulation mode, follow the HTTP and ICMP traffic and record where each packet is forwarded or dropped. Compare rule counters if the simulator displays them.
4. Save the evidence for each direction before changing a status. A failed ping alone cannot distinguish a policy drop from a disconnected link.

If HTTP also fails, I will check the server service, address plan and trunk forwarding state before changing the ACL.
