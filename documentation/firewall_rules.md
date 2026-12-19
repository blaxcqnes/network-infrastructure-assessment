# pfSense Firewall Rules

## 1. Network Topology
![Network Topology](01_network_topology.png)

## 2. Network Configuration

| Device | Interface | IP Address |
|---|---|---|
| Manjaro Host | Host Network | `192.168.56.1/24` |
| pfSense | LAN | `192.168.56.2/24` |
| pfSense | OPT1 | `192.168.57.2/24` |
| Ubuntu OwnCloud | OPT1 Network | `192.168.57.100/24` |

## 3. Firewall Rules

### Firewall Rules Prior To Any Setup
![Firewall Rules Initially](screenshots/02_firewall_rules_initially.png)

### Rule 1: Blocking Access To A Certain Service

- **Action:** Block
- **Interface:** LAN
- **Protocol:** Any
- **Source:** Any
- **Destination:** `2.23.245.166` (ndtv.com)
- **Description:** Restricting access to a certain service.
![Blocking Access To A Certain Service](screenshots/03_service_restrict.png)

### Rule 2: Block Unauthorized LAN Access

- **Action:** Block
- **Interface:** LAN
- **Protocol:** Any
- **Source:** `192.168.56.101` (Kali Linux)
- **Destination:** `192.168.57.0/24` (Ubuntu Server)
- **Description:** Restrict unauthorized access to OPT1 network.

**Before**
![Before Blocking A Server](screenshots/05_before_server_block.png)

**After**
![After Blocking A Server](screenshots/06_after_server_block.png)

### Rule 3: Allow Authorized SSH Access

- **Action:** Pass
- **Interface:** LAN
- **Protocol:** TCP
- **Source:** `192.168.56.101` (Kali Linux - Authorized)
- **Destination:** `192.168.57.100` (Ubuntu Server)
- **Destination Port:** 22
- **Description:** Allow authorized SSH access to Ubuntu Server.

**Nmap Scan**
![Nmap Scan](screenshots/04_scan.png)

**Manjaro Linux (Host Machine) - Unauthorized**
![Manjaro Linux](screenshots/07_unauthorized_access.png)

**Kali Linux - Authorized**
![Kali Linux](screenshots/08_authorized_access.png)

## 4. Rule Priority

Firewall rules are evaluated from top to bottom on each interface.

1. Allow authorized SSH traffic.
2. Block unauthorized access to the OPT1 subnet.
3. Apply any remaining required LAN policies.

### Firewall Rules After Applying New Rules
![Firewall Rules Final Stage](screenshots/09_firewall_rules_afterwards.png)

## 5. Verification and Testing

Testing tools:

- Nmap
- Ping
- SSH
- pfSense Firewall Logs

Example:

```bash
nmap -Pn -p 22,80,443 192.168.57.100
ssh admin@192.168.57.100
```
