# Killer E3100X (I226-K) NVM Firmware

> Firmware validated only on: **Clevo X58xWNx-G(-D)**.

## Overview

Killer E3100X is essentially an Intel I226-V with OEM identifiers in the NVM header.

| Item | Value |
|---|---|
| Model | Killer E3100X 2.5 Gigabit Ethernet Controller (3) |
| PCI Vendor:Device | `8086:3102` (Linux `igc`: `IGC_DEV_ID_I226_K`) |
| Subvendor:Subdevice | `1558:5802` |
| NVM / Flash | 1 MB layout (`0D20` / `8022`) |
| Stock NVM | 2.23, ETrackId `800003A0` |
| Firmware versions | 2.32 / 2.36, ETrackId `80000425` |

Upstream I226-V firmware: <https://github.com/BillyCurtis/Intel-I226-V-NVM-Firmware>

## Modification

Start from the public I226-V 1 MB image (`FXVL_125C_V_1MB_*.bin`) and change only 8 bytes in the 4 KB NVM header:

| Offset | Field (word) | Public | E3100X |
|---|---|---|---|
| `0x16-0x17` | SUBDEVICE (`w0x0B`) | `0000` | `5802` |
| `0x18-0x19` | SUBVENDOR (`w0x0C`) | `8086` | `1558` |
| `0x1A-0x1B` | DEVICE (`w0x0D`) | `125C` | `3102` |
| `0x7E-0x7F` | Checksum (`w0x3F`) | original | recalculated |

All other fields keep their public values:

| Field | 2.32 | 2.36 |
|---|---|---|
| Version word `w0x05` | `0x2032` | `0x2036` |
| Type `w0x10` | `0x8022` | `0x8022` |
| `w0x12` | `0x47F0` | `0x47F0` |
| `w0x20` | `0x300C` | `0x200C` |
| ETrackId | `0x80000425` | `0x80000425` |
| MAC | `00:A0:C9:00:00:00` | same |

Checksum (16-bit words, little-endian):

```text
checksum(w0x3F) = (0xBABA - sum(words[0x00..0x3E])) & 0xFFFF
Verify: sum(words[0x00..0x3F]) == 0xBABA
```

## Firmware SHA-256

| File | Version | SHA-256 |
|---|---|---|
| `FXVL_3102_K_1MB_2.32.bin` | 2.32 | `eb0a8bac8e70ec4a0ed0b677171f218c919b7ccd37586d343737d9e2dc3f8d2e` |
| `FXVL_3102_K_1MB_2.36.bin` | 2.36 | `4dd16ccb6bef016de09897db4f924ffd154c5483676295ed38aa02aa4c31f816` |

## Flashing 2.32 (nvmupdatew64e.exe)

- **Tool**: Intel NVM Update Tool 1.41.3.1
- **Config**: `nvmupdate.cfg` (keep CRLF; `NVM IMAGE` is `FXVL_3102_K_1MB_2.32.bin`)

Run in an Administrator command prompt from the directory containing these files:

```bat
:: Check current state
nvmupdatew64e.exe -i -l inventory_before.txt

:: Flash the card with the specified MAC (example: 001122334455, no separators)
nvmupdatew64e.exe -u -b -c nvmupdate.cfg -l update_232.log -o update_232.xml -m 001122334455

:: Verify after reboot
nvmupdatew64e.exe -i -l inventory_after.txt
```

| Option | Description |
|---|---|
| `-i` | Inventory only |
| `-u` | Update mode |
| `-b` | Back up current NVM before flashing (`<MAC>\<MAC>.bin`) |
| `-c nvmupdate.cfg` | Config file |
| `-l <file>` | Log file |
| `-o <file>` | XML result |
| `-m <MAC>` | Operate only on the card with this MAC |

On success, the log contains:

```text
Flash update successful.
Device update successful.
```

Note: `nvmupdatew64e` may hang at `Post update inventory` with a 0-byte XML file; once the log stops changing, run `taskkill /PID <pid> /F` and reboot.

Expected: `Device 3102 / Subvendor 1558 / Subdevice 5802 / ETrackId 80000425 / NVM Version x.xx(2.32) / checksum Valid`.

## Flashing 2.36 (EEUPDATEW64e.exe only)

`nvmupdatew64e` 1.41.3.1 does not support the new 2.36 NVM layout (`w0x20=0x200C`) and fails with `Flash update failed`.

- **Tool**: EEUPDATE v5.38.10.00

Run in an Administrator command prompt from the directory containing these files:

```bat
:: List adapters and confirm the /NIC= index (index, not PCI location)
EEUPDATEW64e.exe

:: Check the target card and confirm its MAC before flashing
EEUPDATEW64e.exe /NIC=<n> /ADAPTERINFO
EEUPDATEW64e.exe /NIC=<n> /EEPROMVER

:: Write 2.36 (/D preserves the current card MAC)
EEUPDATEW64e.exe /NIC=<n> /D FXVL_3102_K_1MB_2.36.bin
```

On success:

```text
Shared Flash image updated successfully.
```

### Cold boot required

EEUPDATE writes the shared flash; a full G3 power cycle is required for the new image to take effect.

1. Shut down.
2. Unplug the power adapter.
3. Wait a few seconds, plug in and power on.

Verify after the cold boot:

```bat
EEUPDATEW64e.exe /NIC=<n> /ADAPTERINFO
EEUPDATEW64e.exe /NIC=<n> /TEST
```

Expected: `EtrackID: 80000425`, `NVM Version: 2.36`, unchanged MAC, `EEPROM/NVM test passed`.

## nvmupdate.cfg reference (2.32)

```ini
CURRENT FAMILY: 1.0.0
CONFIG VERSION: 1.20.0

; Killer E3100X (I226-K, 8086:3102, sub 1558:5802), 1MB NVM
BEGIN DEVICE
DEVICENAME: Killer E3100X 2.5 Gigabit Ethernet Controller
VENDOR: 8086
DEVICE: 3102
SUBVENDOR: 1558
SUBDEVICE: 5802
NVM IMAGE: FXVL_3102_K_1MB_2.32.bin
EEPID: 80000425
RESET TYPE: REBOOT
REPLACES: 800003A0
END DEVICE
```

| Field | Description |
|---|---|
| `VENDOR / DEVICE / SUBVENDOR / SUBDEVICE` | Match the card's PCI identity `8086 / 3102 / 1558 / 5802` |
| `NVM IMAGE` | 2.32 firmware file name |
| `EEPID` | ETrackId inside the new image, `80000425` |
| `REPLACES` | Current ETrackId on the card; stock 2.23 is `800003A0` |
| `RESET TYPE: REBOOT` | Reboot after flashing |

The cfg only matches and validates the card and image; keep CRLF line endings.

## Notes

- Run as Administrator.
- Back up before flashing: `EEUPDATEW64e.exe /NIC=<n> /DUMP` (creates `<MAC>.bin/.eep`); add `-b` to NVMUpdate.
- Do not cut power or remove the card while flashing; flash one card at a time and verify it before the next.
- Only for the 1 MB E3100X (`8086:3102 / 1558:5802`) on Clevo X58xWNx-G(-D).
