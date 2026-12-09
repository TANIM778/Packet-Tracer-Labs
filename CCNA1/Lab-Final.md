# Lab Final — VLSM for ID 22-48551-3

[Simulation](Lab%20Final.pkt) · [CCNA1 index](README.md)

## Task

Allocate non-overlapping subnets from 172.168.0.0/16 with minimum wastage for HR, Marketing, Sales, and Finance. Connect HR and Finance through one router. Configure HR hosts 1, 5, 272, 403 and Finance hosts 1, 5, 27, 52.

ID mapping: AB-CDEFG-H = 22-48551-3; D=8, E=5, F=5, G=1.

## Host requirements and minimum subnets

| Department | Formula | Department hosts | Smallest subnet | Mask | Usable addresses | Spare after department hosts | Spare if one gateway is also reserved |
| --- | --- | ---: | --- | --- | ---: | ---: | ---: |
| HR | E × 100 | 500 | /23 | 255.255.254.0 | 510 | 10 | 9 |
| Marketing | D × 40 | 320 | /23 | 255.255.254.0 | 510 | 190 | 189 |
| Sales | F × 50 | 250 | /24 | 255.255.255.0 | 254 | 4 | 3 |
| Finance | G × 4 | 4 | /29 | 255.255.255.248 | 6 | 2 | 1 |

Gateways consume usable addresses. The minimum prefixes above remain sufficient even if the host counts exclude the gateway.

## Minimum-capacity allocation

| Department | Network | Usable range | Broadcast | Total addresses |
| --- | --- | --- | --- | ---: |
| HR | 172.168.0.0/23 | 172.168.0.1–172.168.1.254 | 172.168.1.255 | 512 |
| Marketing | 172.168.2.0/23 | 172.168.2.1–172.168.3.254 | 172.168.3.255 | 512 |
| Sales | 172.168.4.0/24 | 172.168.4.1–172.168.4.254 | 172.168.4.255 | 256 |
| Finance | 172.168.5.0/29 | 172.168.5.1–172.168.5.6 | 172.168.5.7 | 8 |

Allocate largest first. All blocks are aligned and do not overlap. Total allocated: 1,288 addresses. This is the minimum allocation for the formula-based capacities, but it cannot satisfy Finance host ordinals 27 and 52.

## Finance requirement conflict

A /29 has six usable addresses, so Finance hosts 27 and 52 do not exist in that subnet. To meet all explicitly requested host numbers, use /26 for Finance if those host numbers must all be implemented. This is the smallest prefix supporting host 52, although it exceeds the formula-only capacity requirement.

| Finance option | Network | Mask | Usable range | Broadcast | Gateway |
| --- | --- | --- | --- | --- | --- |
| Formula-only minimum | 172.168.5.0/29 | 255.255.255.248 | 172.168.5.1–172.168.5.6 | 172.168.5.7 | 172.168.5.6 |
| All requested host numbers | 172.168.5.0/26 | 255.255.255.192 | 172.168.5.1–172.168.5.62 | 172.168.5.63 | 172.168.5.62 |

The /26 option leaves 58 usable addresses beyond four departmental hosts, or 57 after reserving a gateway. HR, Marketing, and Sales remain unchanged. Total allocated with /26 Finance: 1,344 addresses. Use the /26 alternative if all specified host numbers are mandatory; ask the instructor which requirement takes priority if strict formula-only minimum wastage is expected.

## PC addressing — submitted two-PC Finance variant

| Department | Host ordinal | IP address | Subnet mask | Default gateway |
| --- | ---: | --- | --- | --- |
| HR | 1 | 172.168.0.1 | 255.255.254.0 | 172.168.1.254 |
| HR | 5 | 172.168.0.5 | 255.255.254.0 | 172.168.1.254 |
| HR | 272 | 172.168.1.16 | 255.255.254.0 | 172.168.1.254 |
| HR | 403 | 172.168.1.147 | 255.255.254.0 | 172.168.1.254 |
| Finance | 1 | 172.168.5.1 | 255.255.255.248 | 172.168.5.6 |
| Finance | 5 | 172.168.5.5 | 255.255.255.248 | 172.168.5.6 |

Host ordinal = network address + ordinal. Router addresses are reserved separately, with no conflict with listed PCs.

The user reports that only two Finance PCs were added because the requested host ordinals do not fit /29. The plan lists the valid requested ordinals 1 and 5; the saved file has not been inspected here. Four ordinary PCs would fit in /29, but the specific ordinals 27 and 52 do not.

## Router and topology

HR PCs → HR switch → R1 Gi0/0. Finance PCs → Finance switch → R1 Gi0/1. Use straight-through cables and adapt interface names to the router model.

| Interface | Department | IP address | Mask |
| --- | --- | --- | --- |
| Gi0/0 | HR | 172.168.1.254 | 255.255.254.0 |
| Gi0/1 | Finance | 172.168.5.6 | 255.255.255.248 |

```text
enable
configure terminal
hostname R1
interface gigabitEthernet 0/0
 description HR-LAN
 ip address 172.168.1.254 255.255.254.0
 no shutdown
 exit
interface gigabitEthernet 0/1
 description Finance-LAN
 ip address 172.168.5.6 255.255.255.248
 no shutdown
 end
write memory
```

No static routes are required for these two directly connected networks. Marketing and Sales are allocated but are not required to be connected in this topology.

## Verification procedure — not recorded results

| Source | Command or check | Expected outcome |
| --- | --- | --- |
| R1 | show ip interface brief | Both LAN interfaces up/up |
| R1 | show ip route | Connected routes 172.168.0.0/23 and 172.168.5.0/29 |
| HR 172.168.0.1 | ping 172.168.1.254 | HR gateway responds |
| HR 172.168.0.1 | ping 172.168.1.147 | Same-subnet host responds |
| HR 172.168.0.1 | ping 172.168.5.1 | Finance host 1 responds |
| HR 172.168.0.1 | ping 172.168.5.5 | Finance host 5 responds |
| Finance 172.168.5.1 | ping 172.168.1.16 | HR host 272 responds |
| Finance 172.168.5.5 | ping 172.168.1.147 | HR host 403 responds |
| HR 172.168.0.1 | tracert 172.168.5.5 | Reaches destination through R1 |

Retry an initial ping if ARP resolution causes a timeout. Check PC masks and gateways if traffic fails.

## Review status

The supplied written design was reviewed and its Finance conflict documented. The original Lab Final.pkt is uploaded unchanged; its saved addressing, topology, and connectivity have not been inspected or executed here. The user reports a two-PC Finance implementation. The /29 commands above describe the intended two-PC variant; the /26 table is an alternative only. This document does not claim the saved configuration has been verified or the tests have passed.

172.168.0.0/16 is retained as required for the isolated lab. It is public address space; the private 172 block is 172.16.0.0/12.
