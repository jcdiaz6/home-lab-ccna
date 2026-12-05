# home-lab-ccna

Hands-on CCNA home lab built around a used **Cisco Catalyst 2960-X** switch. I use it to practice the switching, security and management topics from the CCNA 200-301 exam on real hardware, not just in Packet Tracer.

<img src="photos/link-leds.jpeg" alt="Cisco Catalyst 2960-X with active link LEDs" width="400">

## Hardware

| Device | Model | Role |
|---|---|---|
| Switch | Cisco Catalyst WS-C2960X-24PD-L (IOS 15.2(7)E2, universalk9) | Lab core switch, 24x 1G PoE+ ports, 2x 10G SFP+ |
| Router / gateway | T-Mobile Home Internet gateway | Internet access and DHCP (not configurable) |
| PC | Custom Windows 11 desktop | Management workstation |
| Printer | Canon imageCLASS MF644Cdw | Wired end device |
| Console | RJ-45 to USB console cable | Out-of-band access (PuTTY, 9600 baud) |

## Topology

```
        Internet
           |
  T-Mobile gateway (192.168.12.1)
           |  Gi1/0/3
     SW1 - Catalyst 2960-X (Vlan1: DHCP, 192.168.12.149)
       |  Gi1/0/1            |  Gi1/0/5
      PC                  Printer
       \__ console cable (COM5) __/ SW1 console port
```

## Labs

| # | Lab | Topics |
|---|---|---|
| 01 | [Console access, factory reset and the MAC address table](labs/01-console-reset-mac-table.md) | Console, running vs startup config, MAC learning, aging, OUI lookup, port descriptions |
| 02 | [SSH management and a legacy key-exchange problem](labs/02-ssh-legacy-kex.md) | SVI management IP, SSH v2, VTY lines, local users, troubleshooting SHA1 KEX |

## Next up

- VLANs and access ports
- Port security
- SPAN (port mirroring) + Wireshark
- Second switch for trunking, STP and EtherChannel

## Notes

Passwords, serial numbers and public IPs are removed from every config and screenshot in this repo.
