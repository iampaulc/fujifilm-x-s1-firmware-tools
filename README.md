# fujifilm-x-s1-firmware-tools

Reverse-engineering & Ghidra 12.2 decompilation artifacts for **Fujifilm X-S1** (`FPUPDATE.DAT`, v1.02).

> Part of the **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** project.
> **No proprietary firmware binaries are hosted in this repository.**

## Firmware Summary

| Field | Value |
| :--- | :--- |
| **Camera Model** | Fujifilm **X-S1** |
| **Processor** | Unknown |
| **Firmware File** | `FPUPDATE.DAT` (v1.02, 25.89 MB) |
| **Container Type** | Type 4 |
| **Support Status** | **CFW-FULL (`XOR 0xFF` + Method-4 LZSS)** |
| **SHA-256** | `049e1b5e726cce2e96a780caeb6da9f0f9f8b25dc5378c251a3cac4631ad163f` |
| **Decompiled Functions** | **2** (Ghidra 12.2 Headless) |

## Executable Code Streams

| Stream | DAT Offset | Arch | Base Address | Entry Point | Functions | Decompiled C |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `stream_00_0xcc25c.bin` | `0xcc25c` | 32-bit | `0x5a4400` | `0x5dfe74` | 1 | `decompiled/stream_00_0xcc25c.c.gz` |
| `stream_01_0x1c425c.bin` | `0x1c425c` | 32-bit | `0xde4000` | `0xf065e0` | 1 | `decompiled/stream_01_0x1c425c.c.gz` |

## Usage

Inspect or unpack your own official `FPUPDATE.DAT` with [open-camera-firmware](https://github.com/iampaulc/open-camera-firmware):

```bash
node open-camera-firmware.mjs info FPUPDATE.DAT
node open-camera-firmware.mjs unpack FPUPDATE.DAT unpacked/
```
