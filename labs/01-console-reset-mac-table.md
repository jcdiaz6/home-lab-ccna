# Lab 01 - Console access, factory reset and the MAC address table

## Goal

Get CLI access to a used Catalyst 2960-X, wipe it back to factory defaults, and watch how the switch learns which device sits behind which port.

## 1. Console access

- Cable: RJ-45 to USB console cable into the switch's CONSOLE port.
- Windows Device Manager showed three COM ports. COM3 and COM4 were "Standard Serial over Bluetooth link" (keyboard/mouse). The console cable was **USB Serial Port (COM5)**.
- PuTTY: Serial, COM5, 9600 baud, flow control None.

**Lesson:** COM1 is almost never the console cable. Check Device Manager and unplug/replug the cable to see which port appears.

## 2. Factory reset

```
enable
write erase
delete flash:vlan.dat
reload
```

| Command | What it does |
|---|---|
| `write erase` | Erases the startup-config in NVRAM |
| `delete flash:vlan.dat` | Erases the VLAN database (stored separately from the config) |
| `reload` | Reboots; with no startup-config the switch boots blank |

**Lesson learned the hard way:** `write erase` only deletes the *saved* config. The running-config is still in RAM until `reload`, so running `write memory` before rebooting would have restored it.

- **running-config** = active config, in RAM, lost on power loss
- **startup-config** = saved config, in NVRAM, loaded at boot

## 3. Reading the MAC address table

```
show interfaces status
show mac address-table
show mac address-table dynamic
```

- The first entries in `show mac address-table` are **STATIC / CPU** reserved addresses the switch uses for its own protocols, such as `0100.0ccc.cccc` (CDP) and `0180.c200.0000` (STP).
- Real devices show up as **DYNAMIC**.

### Results

| Port | MACs learned | Device |
|---|---|---|
| Gi1/0/1 | 1 | PC (OUI `9c6b00` = ASRock motherboard) |
| Gi1/0/3 | 8 | T-Mobile gateway, plus every Wi-Fi device behind it |
| Gi1/0/5 | 1 | Printer (OUI `f4a997` = Canon) |

<img src="../photos/switch-overview.jpeg" alt="Switch overview" width="400">

### Things I observed

- **One port, many MACs:** the gateway port shows every phone and TV on Wi-Fi, because their frames all arrive through that port.
- **Randomized MACs:** addresses whose second hex digit is 2, 6, A or E (e.g. `62..`, `92..`, `7e..`) are locally administered "private" MACs used by phones for privacy.
- **MAC aging:** entries disappeared and new ones appeared between runs. The default aging time is 300 seconds.
- **The printer didn't appear at first.** Its port was "connected" but no MAC was learned. The printer was set to **Wireless LAN**, so the Ethernet link was up but carried no traffic. After switching it to **Wired LAN** in the printer menu, its Canon MAC showed up on its port right away.

## 4. Port descriptions

```
configure terminal
interface gi1/0/1
 description PC
interface gi1/0/3
 description Router-TMobile
interface gi1/0/5
 description Impresora-Canon
end
write memory
```

`show interfaces status` now shows the names in the **Name** column.

## Takeaways

- Always confirm which COM port is the console cable.
- Know the difference between running-config and startup-config before erasing anything.
- The MAC table plus OUI lookups is a fast way to map an unknown network.
- "Connected" does not mean "passing traffic."

<img src="../photos/switch-overview.jpeg" alt="Switch overview" width="400">
