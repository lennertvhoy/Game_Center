# Game Center Network Lab

> **Language note:** Device hostnames, labels, configuration comments, and the Packet Tracer file (`Game_Center.pkt`) use Dutch naming from a Belgian IT networking course (`Personeel` = Staff, `Klant` = Guest/Customer, `Kassa` = Point of Sale).

A beginner Cisco Packet Tracer lab that designs, patches, and configures a small two-segment local area network for a game center: **1 central router (`GC-Router`) and 6 Layer 2 switches** divided across two physical `/24` LAN segments (`192.168.10.0/24` for staff and `192.168.20.0/24` for guests), with switch management IPs on `VLAN 1`, basic console/VTY/enable access settings, and unused switch ports administratively shut down.

*Scope note:* Separation between staff and guests in this lab is physical at the router interfaces (`Gi0/0` and `Gi0/1`), with all switches using default `VLAN 1` for management and access. Multi-VLAN 802.1Q trunking and inter-VLAN routing ("router-on-a-stick") are intentionally outside the scope of this introductory lab.

## Learning Objectives

- Separate two `/24` subnets on dedicated router interfaces (`192.168.10.0/24` and `192.168.20.0/24`).
- Assign unique `VLAN 1` management IP addresses and default gateways to Layer 2 switches.
- Apply foundational Cisco IOS device setup: hostnames, `enable secret`, console and VTY login passwords, `service password-encryption`, MOTD banners, and `copy running-config startup-config`.
- Harden unused switch interfaces by shutting them down (`shutdown`).
- Document and verify physical port-to-port patching before testing connectivity.

## Prerequisites

- **Cisco Packet Tracer** (free to download with a Cisco Skills for All / NetAcad account) to open `Game_Center.pkt` and run CLI verification commands.
- **No Packet Tracer installed?** You can still inspect every router and switch IOS configuration directly as plain text in `Configuratie/*.txt` without installing Packet Tracer.

## Network Topology

```mermaid
graph TD
    Router[GC-Router]

    subgraph "Personeel (192.168.10.0/24)"
        SW_P_Core[Personeel-Core-SW]
        SW_P_Kassa[Personeel-Kassa-SW]
        SW_P_Server[Personeel-Server-SW]
    end

    subgraph "Klant (192.168.20.0/24)"
        SW_K_Core[Klant-Core-SW]
        SW_K_Arcade[Klant-Arcade-SW]
        SW_K_Gaming[Klant-Gaming-SW]
    end

    Router -->|Gi0/0 - Gi0/1| SW_P_Core
    Router -->|Gi0/1 - Gi0/1| SW_K_Core

    SW_P_Core -->|Fa0/1 - Fa0/1| SW_P_Kassa
    SW_P_Core -->|Fa0/2 - Fa0/1| SW_P_Server

    SW_K_Core -->|Fa0/1 - Fa0/1| SW_K_Arcade
    SW_K_Core -->|Fa0/2 - Fa0/1| SW_K_Gaming
```

## IP Addressing Summary

| Device | Role | Interface | IP Address / Prefix | Default Gateway |
| --- | --- | --- | --- | --- |
| `GC-Router` | Router / Gateway | `Gi0/0` (Staff) | `192.168.10.1/24` | N/A |
| `GC-Router` | Router / Gateway | `Gi0/1` (Guest) | `192.168.20.1/24` | N/A |
| `Personeel-Core-SW` | Staff Core Switch | `VLAN 1` (Mgmt) | `192.168.10.2/24` | `192.168.10.1` |
| `Personeel-Kassa-SW` | POS Switch | `VLAN 1` (Mgmt) | `192.168.10.3/24` | `192.168.10.1` |
| `Personeel-Server-SW` | Server Switch | `VLAN 1` (Mgmt) | `192.168.10.4/24` | `192.168.10.1` |
| `Klant-Core-SW` | Guest Core Switch | `VLAN 1` (Mgmt) | `192.168.20.2/24` | `192.168.20.1` |
| `Klant-Arcade-SW` | Arcade Switch | `VLAN 1` (Mgmt) | `192.168.20.3/24` | `192.168.20.1` |
| `Klant-Gaming-SW` | Gaming/VR Switch | `VLAN 1` (Mgmt) | `192.168.20.4/24` | `192.168.20.1` |

## Repository Structure

- `Game_Center.pkt`: Cisco Packet Tracer topology file.
- **Documentation (`Documentatie/`, in Dutch):**
  - [Network Design & IP Plan](Documentatie/Netwerk_Documentatie.md)
  - [Physical Patching Table](Documentatie/Verbindingen_Tabel.md)
- **Device CLI Configurations (`Configuratie/`):**
  - Router: [Config_GC_Router.txt](Configuratie/Config_GC_Router.txt)
  - Staff switches: [Personeel-Core-SW](Configuratie/Config_Personeel_Core_SW.txt), [Personeel-Kassa-SW](Configuratie/Config_Personeel_Kassa_SW.txt), [Personeel-Server-SW](Configuratie/Config_Personeel_Server_SW.txt)
  - Guest switches: [Klant-Core-SW](Configuratie/Config_Klant_Core_SW.txt), [Klant-Arcade-SW](Configuratie/Config_Klant_Arcade_SW.txt), [Klant-Gaming-SW](Configuratie/Config_Klant_Gaming_SW.txt)

## Verification Steps in Packet Tracer

Open `Game_Center.pkt` in Cisco Packet Tracer, click any device's **CLI** tab, and verify the interfaces, saved configuration, and reachability across both `/24` segments:

1. **Check interface status and IP assignments** on `GC-Router` and each switch (`Gi0/0`, `Gi0/1`, and `Vlan1` should show `up`/`up`; unused switch ports should show `administratively down`):

   ```text
   show ip interface brief
   ```

2. **Inspect the active configuration** (hostname, MOTD banner, encrypted passwords, default gateway, and shut-down unused ranges):

   ```text
   show running-config
   ```

3. **Test connectivity within and across both `/24` segments** from `Personeel-Core-SW` (`192.168.10.2`) or `GC-Router`:

   ```text
   ping 192.168.10.1
   ping 192.168.10.4
   ping 192.168.20.1
   ping 192.168.20.2
   ```

   Note that the first ICMP echo packet across a freshly booted link may time out while ARP resolves; re-running `ping` should show 5/5 replies.

## Security Note

This is an introductory classroom lab. For simplicity when teaching initial IOS CLI syntax, the device configs enable **Telnet on `line vty 0 15`** and use textbook demo passwords (`cisco` and `class`).

**Never deploy these settings on a real network:**

- Telnet transmits credentials and session traffic in cleartext. Production switches and routers must disable Telnet and enforce **SSHv2** (`transport input ssh` with RSA/ECDSA keys and `ip ssh version 2`).
- `service password-encryption` uses weak Type 7 obfuscation for console and VTY passwords, not strong cryptography.
- Replace all classroom passwords (`cisco`, `class`) with unique, strong credentials or centralized AAA authentication, and move management interfaces off `VLAN 1` into a dedicated management VLAN with ACLs.

## License

MIT. See [LICENSE](LICENSE).
