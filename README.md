<p align="center">
<img width="200" alt="Proteus" src="https://github.com/user-attachments/assets/6099ce95-2318-4497-b687-42e43cc22080" />
</p>
<h1 align="center">NOVASOFT Proteus V1</h1>
<p align="center"><b>Portable file encryptor. One file. No installation. No network.</b></p>
<p align="center">
<img src="https://img.shields.io/badge/Windows-x64%20%7C%20x86-1f6feb" alt="Windows">
<img src="https://img.shields.io/badge/Linux-x64-1f6feb" alt="Linux">
<img src="https://img.shields.io/badge/network-none-2ea44f" alt="No network">
<img src="https://img.shields.io/badge/installation-none-2ea44f" alt="No install">
</p>

## Download
Get the files from **[Releases](https://github.com/Novasov/Proteus/releases/latest)**.

| Platform | Single file | Archive |
|---|---|---|
| Windows 64-bit | `NOVASOFT_Proteus_V1_win-x64.exe` | `..._win-x64.zip` |
| Windows 32-bit | `NOVASOFT_Proteus_V1_win-x86.exe` | `..._win-x86.zip` |
| Linux 64-bit | `NOVASOFT_Proteus_V1_linux-x64` | `..._linux-x64.zip` |

Not sure which Windows build? Take **x64**.

## Highlights
- **Authenticated encryption** — tampering is rejected before decryption.
- **Key files** and a **private codebook** as extra mandatory factors.
- **Verify-only mode** writes nothing to disk.
- **Fail-safe shredding** and atomic writes: the original is removed only after
  the container has been written and verified.
- Release build passed **311 regression checks** and **95 attack-suite checks**.

## Quick start
Run `NOVASOFT_Proteus_V1_win-x64.exe` (Windows) or `./NOVASOFT_Proteus_V1_linux-x64`
(Linux) and wait for `[+] All self-tests passed`.

**Encrypt**
1. Press `1`.
2. Drag a file or a folder into the window, press Enter on an empty line.
3. Choose `1` (password only) and type a passphrase.
4. You get a `.dat` file — that is your sealed container.

**Decrypt**
1. Press `2`.
2. Drag the `.dat` file (or the folder with them).
3. Enter the same passphrase.
4. Choose option `1` — one folder, original names.

**Check without extracting** — press `3`. Nothing is written to disk.
Dragging a **folder** processes everything inside it recursively.
Tip: press `7` to generate a strong passphrase, and write it down.

## Menu
FILES 1 Encrypt 2 Decrypt 3 Verify 4 Dialog 5 From clipboard
KEYS 6 Master key 7 Word passphrase 8 Masked key
OTHER 9 Trojan story 10 Settings 11 Help 12 Copy screen
13 Clean traces [X] 14 Program password [G] 15 Share kit [S2]
16 Benchmark [BENCH] 17 Self-destruct [WIPE] 18 Large files [V8]
19 Encrypt text [TXT] 20 Decrypt text [TXD]
0 Exit [Q]

Letter aliases: `E D C B V K P M T S H Y X G Q TXT TXD`.

## Requirements
| | Minimum | Recommended |
|---|---|---|
| OS | Windows 7 SP1 (x64 / x86) or Linux x64 (glibc 2.28+) | Windows 10/11 x64 or a current Linux x64 |
| CPU | 1 core, x86-64 or i686 | 2+ cores with AES-NI |
| RAM | 512 MB free | 2 GB free or more |
| Disk | 100 MB + space for output | SSD with 2× the source size free |

No installer, no administrator rights, no external libraries.
With the **Modern** format the file size is **not** limited by RAM.

## Important
- **Losing the password means losing the files.** There is no recovery.
- The `.pkey` file and the private codebook are secrets in their own right.
  Keep a second copy on a separate medium (menu `15` exports a transfer kit).
- For multi-volume archives always restore into **one folder with original names**.
- Windows may show a **SmartScreen** warning: the binary is intentionally
  unsigned. Verify the SHA256 instead of trusting the prompt.

## Verify your download
Windows: certutil -hashfile NOVASOFT_Proteus_V1_win-x64.exe SHA256
Linux: sha256sum NOVASOFT_Proteus_V1_linux-x64

Compare with `SHA256SUMS.txt` — attached to the release and committed here.

## Documentation
- [SECURITY.md](SECURITY.md) — threat model.
- [COMPAT.md](COMPAT.md) — platforms and portability.
- [CODEBOOK_GUIDE.md](CODEBOOK_GUIDE.md) — the private codebook factor.

## About
Proteus is a tool, not a service. No accounts, no telemetry, no internet access.
Source code is not published. Binaries are provided as-is under [LICENSE.txt](LICENSE.txt).

<p align="center">
<img width="600" alt="Proteus" src="https://github.com/user-attachments/assets/5e7c28f0-52ca-43e4-969e-ccb2812864c8" />
</p>