# Packet Tracer Labs

My main repository for Cisco Packet Tracer networking simulations and lab work, including subnetting and future VLAN, VTP, VLSM, switching, and routing exercises.

## Available simulations

- [Subnetting.pkt](Subnetting.pkt) — original subnetting simulation.
- [vlsm.pkt](vlsm.pkt) — supplied simulation associated with the Class B HR and Sales assignment documented below. The filename is preserved; the documented design uses fixed-length /20 subnets, not VLSM.

## Class B subnetting: HR and Sales

### Objective and assumptions

Use 172.168.0.0/16 for a company with 14 departments. Connect HR (4th subnet) and Sales (6th subnet) through one router, with five PCs and one switch per department.

The assignment calls the second department both Sales and IT. This plan treats IT as Sales and counts 172.168.0.0/20 as the first subnet. These are assumptions, not instructor-confirmed conventions.

### Subnet calculation

Borrow four bits: 2^4 = 16 subnets, sufficient for 14 departments. The new prefix is /20, mask 255.255.240.0, with a third-octet increment of 16 and 4,094 usable addresses per subnet.

- HR, 4th subnet: 172.168.48.0/20; usable addresses 172.168.48.1–172.168.63.254; broadcast 172.168.63.255.
- Sales, 6th subnet: 172.168.80.0/20; usable addresses 172.168.80.1–172.168.95.254; broadcast 172.168.95.255.

### PC addressing

Every PC uses mask 255.255.240.0.

HR PCs use gateway 172.168.63.254:

- Host 1: 172.168.48.1
- Host 5: 172.168.48.5
- Host 272: 172.168.49.16
- Host 312: 172.168.49.56
- Host 423: 172.168.49.167

Sales PCs use gateway 172.168.95.254:

- Host 1: 172.168.80.1
- Host 5: 172.168.80.5
- Host 27: 172.168.80.27
- Host 112: 172.168.80.112
- Host 223: 172.168.80.223

The router uses each subnet's last usable address to avoid conflicting with the PCs assigned host 1.

### Intended topology and router configuration

Connect HR PCs to the HR switch and the switch to R1 Gi0/0. Connect Sales PCs to the Sales switch and the switch to R1 Gi0/1. Use copper straight-through cables. Adapt interface names to the router model.

```text
enable
configure terminal
hostname R1
interface gigabitEthernet 0/0
 description HR-LAN
 ip address 172.168.63.254 255.255.240.0
 no shutdown
 exit
interface gigabitEthernet 0/1
 description Sales-LAN
 ip address 172.168.95.254 255.255.240.0
 no shutdown
 end
write memory
```

No static routes are required: both departmental networks are directly connected.

### Connectivity checks to run

On R1:

```text
show ip interface brief
show ip route
```

Both LAN interfaces should be up/up. Expect connected routes for 172.168.48.0/20 and 172.168.80.0/20.

From HR host 172.168.48.1:

```text
ping 172.168.63.254
ping 172.168.49.167
ping 172.168.80.1
ping 172.168.80.223
tracert 172.168.80.112
```

Also ping 172.168.48.1 from a Sales PC. Repeat an initial ping if ARP resolution causes a timeout. A trace should pass through R1 and then reach the destination; it may show the router and destination on separate lines.

### Review and verification status

The written subnet calculations, host addresses, and gateway choices have been checked. The supplied binary simulation was uploaded unchanged. Its saved topology, device configuration, and end-to-end connectivity have not been inspected or executed in Packet Tracer here. The commands above are a verification procedure, not recorded passing results.

172.168.0.0/16 is retained exactly as required by the assignment. It is public address space and should be confined to this isolated simulation. The private 172 range is 172.16.0.0/12.

Hosts above 254 rule out /24, but do not uniquely require /20: /23 also accommodates host 423. The /20 choice follows from dividing the /16 into enough equal-size subnets for 14 departments.

## Planned topics

- VLANs: logical network segmentation.
- VTP: sharing VLAN configuration between switches.
- VLSM: allocating subnets of different sizes.
- Additional switching and routing simulations.

## Opening a simulation

1. Open a linked .pkt file and download the raw file, or download and extract the repository ZIP.
2. Open the file in Cisco Packet Tracer.
3. Inspect the addressing and configuration, then run the relevant connectivity checks.

Future labs can use topic folders with their own README describing objectives, addressing, configuration, and actual test results.
