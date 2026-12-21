# Compatibility and portability - NOVASOFT Proteus V1

## Matrix
| Platform | Status | How to build |
|---|---|---|
| Windows 10/11 x64 | full, all tests green | `build.bat` |
| Windows 8.1 / 8 / 7 SP1 x64 | supported | `build.bat` (`/MT`, subsystem 6.00) |
| Windows x86 (32-bit) | yes, 1 GB/file ceiling | `build_mingw32.bat` |
| Linux x64 | full core | `build_linux.bat` (via WSL) or `bash build_linux.sh` |
| macOS x64 / arm64 | full core via CI | GitHub Actions `macos-latest` |
| Windows XP / Vista | **NOT supported** | UCRT needs Vista SP2+, no bcrypt / FindFirstStreamW; XP EOL 2014 |

## The right way to "run on any machine"
Not supporting dead OSes, but a **Live USB**:
1. Ventoy or GRUB on USB stick #1 + a Linux Live ISO (Ubuntu/Fedora/Debian).
2. On USB stick #2: `NOVASOFT_Proteus` (Linux build), `SHA256SUMS.txt`,
   your `.pkey` files.
3. Boot from stick #1 - the system runs entirely in RAM, the host disk is
   NOT mounted.
4. Verify the hash, run the program, work, shut down.
Result: works on any hardware, leaves no trace on the host disk, keys
never touch the internal drive. Safer than XP on a live machine.

## What does NOT port (documented honestly, not silently)
| Feature | Windows | Linux / macOS |
|---|---|---|
| DPAPI vault `proteus.vault` | yes | no - use key files + passphrase |
| NTFS ADS wipe | yes | no (ext4/APFS have no ADS) |
| Recent / Jump List / MRU cleanup | yes | no - the program prints this clearly |
| Win32 timestamps (create/access/write) | yes | mtime only via std::filesystem |
| AES-NI | yes | yes (same code, same KAT) |
| CSPRNG | BCrypt -> CryptGenRandom | getrandom / getentropy -> /dev/urandom |
| Anti-dump | SetErrorMode | RLIMIT_CORE=0 + PR_SET_DUMPABLE=0 |
| Memory locking | VirtualLock | mlock / mlockall (best-effort) |
| Masked input | ReadConsole / _getwch | termios (refuses if not a TTY) |
| Shredding (fail-safe) | yes | yes |

## x86 ceiling
The design reads a whole file into RAM. A 32-bit process has ~2 GB of
address space, so files larger than 1 GB are refused with a clear message.
Use the x64 build for larger files. The Modern streaming format (menu 18)
lifts this limit on x86 too.

## Verifying a portable build
Windows x64: `build.bat` then `build_tests.bat --stress=3` then `build_audit.bat --no-pause`
Windows x86: `build_mingw32.bat` then run `NOVASOFT_Proteus_gcc_x86.exe`
Linux x64:   `bash build_linux.sh` then `./build-linux/ProteusAudit --quick --no-pause`