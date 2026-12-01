# Panasonic Lumix DMC-FS4 - Full Firmware Reverse Engineering, Decompilation & Modding Toolkit

Complete reverse engineering and full **Ghidra MN103S C decompilation (5,560 functions / 236,288 lines of C)** for the **Panasonic Lumix DMC-FS4** (v1.10, MN103S / AM33, uITRON RTOS), powered by our universal **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** (`lumix_fw_tool.mjs`).

## Highlights

- **Firmware Format (UPD `encMode=1`)**:
  - Stream cipher: **MT19937** + plaintext bit-parity index skip.
  - MD5: `cf2226cebfe6e6eccfe2a8fb1263cd1b`.
  - SHA-256: `b8cbbade84cbc701b22a0af5273dc4865fbc361911337417d76c1e064ed8361e`.
- **Full C Decompilation Included (`decompiled/fs4_program_all.c`)**:
  - `01_program.bin` mapped at exact SDRAM execution base **`0x55be0000`** (`mn10300:LE:32:default`).
  - **5,560 functions** decompiled (**99.96% clean**, **236,288 lines of C**, ~5.71 MB) + searchable index (`decompiled/functions_index.txt`).

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| `lumix_fw_tool.mjs` | Universal zero-dependency CLI ([open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)) |
| `decompiled/fs4_program_all.c` | Full Ghidra 12.2 C decompilation of `01_program.bin` (`@0x55be0000`) |
| `decompiled/functions_index.txt` | Address, size, and name index of all discovered functions |
| `FS4__110.bin` | Official v1.10 firmware image |
| `FS4_MODDING_BLUEPRINT.md` | Memory map, SDRAM base & modding targets |
| `HANDOFF.md` | Quick-start guide to resume modding on any PC |
| `ghidra_scripts/ExportAllC.java` | Headless Ghidra 12.x C export script |

---

## Quick Usage

```bash
node lumix_fw_tool.mjs wrap-elf decrypted_partitions/01_program.bin fs4_program.elf auto
```
