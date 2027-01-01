[Overview](README.md) / Configuration

# From access ports to routed VLANs

These are selected commands from my Packet Tracer lab. I expanded the subinterface example for all three VLANs using the address plan. Each block starts in global configuration mode.

## Switch0

I assigned the two client groups to access ports in VLANs 2 and 3. The server connects to `Fa0/7`. The inter-switch link needs only the two client VLANs, while the link to the router also needs VLAN 20.

```text
interface FastEthernet0/7
 switchport mode access
 switchport access vlan 20
exit
interface GigabitEthernet0/1
 switchport mode trunk
 switchport trunk allowed vlan 2,3
exit
interface FastEthernet0/8
 switchport mode trunk
 switchport trunk allowed vlan 2,3,20
exit
```

![Switch0 trunk status and VLAN lists](evidence/trunks.png)

**Reading this capture.** On `Fa0/8` the allowed list includes VLANs 2, 3 and 20, while the final forwarding list shows only VLAN 20 at capture time. I would recheck `show interfaces trunk` and the spanning tree state of VLANs 2 and 3 before drawing a conclusion about forwarding. The client tests are recorded separately.

## Router0

When the router link was down, I reconnected the cable and checked `show ip interface brief`. The physical interface and all three gateway subinterfaces showed `up/up`.

```text
interface GigabitEthernet0/0
 no shutdown
exit
interface GigabitEthernet0/0.2
 encapsulation dot1Q 2
 ip address 192.168.2.1 255.255.255.0
exit
interface GigabitEthernet0/0.3
 encapsulation dot1Q 3
 ip address 192.168.3.1 255.255.255.0
exit
interface GigabitEthernet0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
exit
```

![Router interfaces and gateway addresses](evidence/interfaces.png)

I enabled HTTP on Server-PT and ran the [baseline checks](VALIDATION.md) before applying the filter.

## Client traffic filter

I applied `WEB_ACCESS` inbound on each client subinterface. The first rule permits TCP to the web server on port 80. The second denies the remaining IPv4 traffic entering those interfaces. This also blocks other routed services such as DNS and HTTPS, so I used the server's IP address and plain HTTP for this exercise.

```text
ip access-list extended WEB_ACCESS
 permit tcp any host 192.168.20.10 eq 80
 deny ip any any
exit
interface GigabitEthernet0/0.2
 ip access-group WEB_ACCESS in
exit
interface GigabitEthernet0/0.3
 ip access-group WEB_ACCESS in
exit
```

![CLI showing the corrected ACL command and both inbound interface assignments](evidence/acl-setup.png)

The first command in the screenshot contains a typo. I corrected it to `extended` and entered both rules. The router displayed `www` for TCP port 80 in the rule listing.

![Output of show access-lists for WEB_ACCESS](evidence/acl-rules.png)

The list applies to traffic entering the router from the two client VLANs. It does not filter traffic switched locally between hosts in the same VLAN.

[Review the traffic tests](VALIDATION.md) · [Cisco reference on IP access lists](https://www.cisco.com/c/en/us/support/docs/security/ios-firewall/23602-confaccesslists.html)
