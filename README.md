[README.md](https://github.com/user-attachments/files/35855982/README.md)
# Enterprise CCNA Lab

A full enterprise network lab for Cisco Packet Tracer 8.2.2 covering most CCNA topics: a redundant HQ, a branch office, and a simulated ISP.

> **Note:** The `.pkt` files were generated programmatically and have not been fully tested end to end in Packet Tracer. If `Enterprise_Lab_CCNA.pkt` does not open, use `Enterprise_Lab_CCNA_ConfigOnly.pkt`. If the configurations are missing after opening, paste the commands from `CCNA_Configs.txt`.

## Files

| File | Description |
|---|---|
| `Enterprise_Lab_CCNA.pkt` | Full lab: 13 devices, 15 links |
| `Enterprise_Lab_CCNA_ConfigOnly.pkt` | Original 9 devices with the new configurations only |
| `CCNA_Configs.txt` | CLI configuration for every device, in order: ISP, R1, R3, R2, SW1, SW3, SW2 |
| `README.md` | Arabic README |

## Getting Started

1. **SSH keys:** On every router and switch run `crypto key generate rsa modulus 1024`. RSA keys are not stored in the file, so VTY access does not work until they exist. The console works without them.
2. **PCs:** Open PC1 to PC5, go to Desktop, then IP Configuration, and select **DHCP**.
3. **Wait about one minute** for STP, LACP, OSPF and HSRP to converge.
4. **Credentials for all devices:** user `admin`, password and enable secret `Cisco@123`.

## Devices

| Device | Role | Model |
|---|---|---|
| ISP | Simulated Internet (Loopback 8.8.8.8) | 2911 |
| R1 | Primary HQ router (HSRP active for VLAN 10 and 99) | 2911 |
| R3 | Backup HQ router (HSRP active for VLAN 20) | 2911 |
| R2 | Branch router | 2911 |
| SW1 | HQ distribution/access switch, STP root | 2960-24TT |
| SW3 | HQ access switch, STP secondary root | 2960-24TT |
| SW2 | Branch switch | 2960-24TT |
| PC1, PC4 | VLAN 10 (Sales) | PC-PT |
| PC2, PC5 | VLAN 20 (IT) | PC-PT |
| PC3 | VLAN 30 (Branch) | PC-PT |

## Topology

| From | To | Network / Notes |
|---|---|---|
| ISP Gi0/0 | R1 Gi0/0 | 200.1.1.0/30 |
| ISP Gi0/1 | R3 Gi0/0 | 200.2.2.0/29 |
| R1 Gi0/1 | R2 Gi0/1 | 10.0.12.0/30 (OSPF) |
| R3 Gi0/1 | R2 Gi0/2 | 10.0.23.0/30 (OSPF) |
| R1 Gi0/2 | SW1 Gi0/1 | 802.1Q trunk |
| R3 Gi0/2 | SW1 Gi0/2 | 802.1Q trunk |
| SW1 Fa0/22 | SW3 Fa0/22 | Redundant trunk (blocked by STP) |
| SW1 Fa0/23-24 | SW3 Fa0/23-24 | LACP EtherChannel Po1 |
| SW1 Fa0/1, Fa0/2 | PC1, PC2 | Access VLAN 10 / VLAN 20 |
| SW3 Fa0/1, Fa0/2 | PC4, PC5 | Access VLAN 10 / VLAN 20 |
| R2 Gi0/0 | SW2 Fa0/1 | Access VLAN 30 |
| SW2 Fa0/2 | PC3 | Access VLAN 30 |

Link and subnet labels in the workspace match this table.

## Addressing Plan

### IPv4

| Network | Address | Usage |
|---|---|---|
| VLAN 10 Sales | 192.168.10.0/24 | VIP `.1`, R1 `.2`, R3 `.3`, DHCP from R1 |
| VLAN 20 IT | 192.168.20.0/24 | VIP `.1`, R1 `.2`, R3 `.3`, DHCP from R1 |
| VLAN 99 Management | 192.168.99.0/24 | VIP `.1`, R1 `.2`, R3 `.3`, SW1 `.11`, SW3 `.12` (static) |
| VLAN 30 Branch | 192.168.30.0/24 | R2 `.1`, SW2 `.2`, DHCP from R2 |
| R1-R2 | 10.0.12.0/30 | R1 `.1`, R2 `.2` |
| R3-R2 | 10.0.23.0/30 | R2 `.1`, R3 `.2` |
| R1-ISP | 200.1.1.0/30 | ISP `.1`, R1 `.2` |
| R3-ISP | 200.2.2.0/29 | ISP `.1`, R3 `.2`, NAT pool `.3` to `.6` |

### IPv6

| Network | Prefix |
|---|---|
| ISP-R1 | 2001:DB8:1:1::/64 |
| ISP-R3 | 2001:DB8:1:2::/64 |
| R1-R2 | 2001:DB8:12::/64 |
| R3-R2 | 2001:DB8:23::/64 |
| VLAN 10 | 2001:DB8:10:10::/64 |
| VLAN 20 | 2001:DB8:10:20::/64 |
| Branch | 2001:DB8:30:30::/64 |
| ISP Loopback | 2001:DB8:8::8/128 |

## VLANs

| VLAN | Name | Notes |
|---|---|---|
| 10 | SALES | |
| 20 | IT | |
| 30 | BRANCH | Branch only |
| 99 | MANAGEMENT | Native VLAN on all trunks |
| 999 | BLACKHOLE | Unused ports (shutdown) |

## CCNA Topics Covered

**Network Access**
- VLANs, 802.1Q trunking, native VLAN, allowed VLAN lists, DTP disabled (`nonegotiate`).
- Router-on-a-stick with sub-interfaces.
- LACP EtherChannel.
- Rapid-PVST, root primary/secondary, PortFast, BPDU Guard.

**IP Connectivity**
- Single-area OSPFv2 with MD5 authentication, point-to-point network type, custom reference bandwidth, `passive-interface default`.
- Default route originated into OSPF. R3 advertises it with a higher metric, so R1 is preferred.
- OSPFv3 and an IPv6 static default route.

**IP Services**
- DHCP server with excluded addresses.
- NAT/PAT: interface overload on R1, pool overload on R3.
- NTP (R1 is the master), SNMP, syslog.
- HSRP with per-VLAN load balancing.

**Security**
- Named extended ACLs and a named standard ACL on the VTY lines.
- Port security (sticky) and DHCP snooping.
- Enable secret, password encryption, local users, SSH-only access, login banner.

## Verification Commands

```
! HQ
R1# show standby brief            ! R1 active for 10 and 99, R3 active for 20
SW1# show spanning-tree summary   ! SW1 is root for VLANs 10,20,99
SW3# show spanning-tree vlan 10   ! Fa0/22 expected to be Alternate/Blocking
SW1# show etherchannel summary    ! Po1 (SU), Fa0/23 and Fa0/24 (P)
SW1# show interfaces trunk
SW1# show ip dhcp snooping
SW1# show port-security interface fa0/1

! Routing
R2# show ip ospf neighbor         ! R1 and R3 in FULL state
R2# show ip route ospf            ! default route from R1 (E2)
R1# show ipv6 route ospf
R1# show ip nat translations
R3# show ip nat translations

! Management
R1# show ntp status
R1# show access-lists
```

## Connectivity Tests

| Test | Expected |
|---|---|
| PC1 ping `8.8.8.8` | Success |
| PC2 ping `8.8.8.8` | Success |
| PC3 ping `8.8.8.8` | Success (via R2 then R1) |
| PC1 ping PC3 | Success |
| PC2 ping PC1 | **Fails** (ACL blocks IT to Sales) |
| PC3 ping `192.168.99.11` | **Fails** (R2 ACL blocks Branch to Management) |
| PC2 SSH to `192.168.99.1` | Success (after generating RSA keys) |
| PC1 SSH to `192.168.99.1` | **Fails** (`MGMT_ONLY` allows VLAN 99, VLAN 20 and 10.0.0.0/8 only) |

### Failover Tests
1. Shut down R1 Gi0/2. R3 becomes active for all VLANs and pings to `8.8.8.8` continue.
2. Shut down R1 Gi0/0. The branch reaches the Internet through R3 after OSPF converges.
3. Shut down Fa0/23 or Fa0/24. The EtherChannel stays up.

## Troubleshooting

| Problem | Fix |
|---|---|
| PC does not get an IP | Make sure it is set to DHCP, the trunks allow VLANs 10 and 20, and the trunk ports are trusted for DHCP snooping |
| SSH does not work | Generate RSA keys, and connect from a source allowed by `MGMT_ONLY` |
| SSH to `192.168.99.1` fails but `.99.2` works | Packet Tracer may not answer on the HSRP virtual IP, so use `192.168.99.2` (R1) or `192.168.99.3` (R3) |
| Port is err-disabled | Usually port security or BPDU Guard. Run `shutdown` then `no shutdown` on the port |
| EtherChannel does not form | Check that Fa0/23-24 have matching speed and duplex on both switches and both ends use `mode active` |
| Configs missing after opening the file | Paste the commands from `CCNA_Configs.txt` |

## Design Limitations
- HQ DHCP runs on R1 only, which is a single point of failure.
- DAI, static NAT, wireless and servers are not included.
- Port security uses `violation restrict` so a mistake during testing does not lock the port.
