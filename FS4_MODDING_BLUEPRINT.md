# Panasonic Lumix DMC-FS4 - Reverse Engineering & Modding Blueprint

- **Firmware**: `FS4__110.bin` (v1.10, 6161920 bytes)
- **MD5**: `cf2226cebfe6e6eccfe2a8fb1263cd1b` (verified)
- **SHA-256**: `b8cbbade84cbc701b22a0af5273dc4865fbc361911337417d76c1e064ed8361e`
- **SDRAM VMA**: `0x55be0000`
- **Ghidra 12.2 C**: **5,560 functions** (99.96% clean, 236,288 lines, 5.71 MB)

## Partitions (10)

| # | Name | File Offset | Size | Flash Address |
| :--- | :--- | :--- | :--- | :--- |
| `00` | `boot` | `0x600` | `0x4000` (16 KB) | `0x00000000` |
| `01` | `program` | `0x4600` | `0x2c0000` (2816 KB) | `0x00010000` |
| `02` | `storage` | `0x2c4600` | `0x0` (0 KB) | `0x00320000` |
| `03` | `eep_ow_a` | `0x2c4600` | `0x2000` (8 KB) | `0x00320000` |
| `04` | `eep_ow_b` | `0x2c6600` | `0x2000` (8 KB) | `0x00324000` |
| `05` | `eep_adj` | `0x2c8600` | `0x3000` (12 KB) | `0x00328000` |
| `06` | `eep_fix` | `0x2cb600` | `0x5000` (20 KB) | `0x0032b000` |
| `07` | `history` | `0x2d0600` | `0x10000` (64 KB) | `0x00330000` |
| `08` | `osdover` | `0x2e0600` | `0x180000` (1536 KB) | `0x00340000` |
| `09` | `osddata` | `0x460600` | `0x180000` (1536 KB) | `0x004c0000` |

## X-Ray Scan

```text
=== LUMIX FIRMWARE X-RAY: FS4 v1.10 ===
Partitions: 10
Program VMA (detected): 0x55be0000
Free Code Cave (0xFF) : 0x214b40..0x2bffff (685.2 KB)
  DMC-          -> 0xff10:"DMC-FS4"
  .upd          -> 0x1c6d1b:"A:\\FS4e.upd", 0x1c6d26:"A:\\FS4.upd"
  .AHX          -> 0x1d2a10:"U\\FS4.AHX", 0x1d2a1a:"\\FS4E.AHX"
  FIRMWARE.BIN  -> 0x1e92c9:"B:\\FIRMWARE.BIN", 0x1e92d9:"A:\\FIRMWARE.BIN"
  ROMDATA.BIN   -> 0x1e92ab:"B:\\ROMDATA.BIN", 0x1e92ba:"A:\\ROMDATA.BIN"
  SETUP.ADJ     -> 0x1e909f:"B:\\SETUP.ADJ", 0x1e90ad:"A:\\SETUP.ADJ", 0x1e928f:"UB:\\SETUP.ADJ"
  .RW2          -> 0x1e9388:".RW2", 0x1ea6c7:".RW2"
  .RAW          -> 0x1e9382:".RAW", 0x1ea6cd:".RAW"
OSD Magic / Battery   : 0x12345678 / lockout @ 0x9628c
```
