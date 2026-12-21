# NOVASOFT Proteus V1 - Threat model

## What it protects against
- **A container without its key.** AES-256-CTR + ChaCha20; keys derived via
  scrypt(N=65536, r=8, 64 MiB) + HKDF-SHA256. Format V1 uses only standard
  ciphers; legacy containers are still readable for compatibility.
- **Tampering and forgery.** HMAC-SHA256 over the header and ciphertext,
  verified **before** decryption. Rejected: any flipped byte, truncation,
  trailing junk, block insert / reorder / splice, version downgrade,
  tampered KDF parameters, wrong codebook, wrong key file.
- **Resource amplification.** The reader caps scrypt memory at 128 MiB and
  pre-checks RAM: a tiny malicious container cannot force a multi-gigabyte
  allocation.
- **Power failure during write.** `.tmp` -> size check -> FlushFileBuffers
  -> atomic rename. The original is shredded only after a successful commit
  plus a verification decrypt.
- **Fake shredding.** On any write/flush error the file stays on disk and
  the function returns false; the program prints a clear warning.
- **Process dump.** Crash dialogs disabled (Windows); `RLIMIT_CORE=0` and
  `PR_SET_DUMPABLE=0` (POSIX). Best-effort `VirtualLock` / `mlock`.
- **Typo in a token.** A broken `PRT-KEY-` / `PRT-2FA-` is rejected instead
  of being silently treated as an ordinary password.

## Modern streaming format (default for new profiles)
Argon2id(m=64 MiB, t=3, p=4) -> HKDF-SHA256 -> K_AEAD, K_MAC.
The 116-byte header is authenticated with HMAC-SHA256; each <=1 MiB chunk is
sealed with XChaCha20-Poly1305. Per-chunk AAD binds header || index || length ||
final_flag, so reorder / truncation / append / splice are rejected. Reader caps:
m <= 256 MiB, t <= 10, p <= 16, chunk <= 16 MiB, plus a free-RAM pre-check.
Constant memory; any file size, including x86. Classic (scrypt + AES-CTR +
ChaCha20 + HMAC) remains readable and writable via Settings -> 22.

## What it does NOT protect against
- A weak password. The entropy estimate is a heuristic, not a proof.
- A fully compromised host: a `.pkey` on the same disk removes the second
  factor; malware running under your account reads the buffer, memory and
  DPAPI vault.
- RAM dump / pagefile / hiberfil. Wiping is best-effort: derived keys and
  `SecureBuffer` are cleared, but copies in the heap / OS / pagefile are
  not guaranteed. `mlock` may not work without privileges.
- SSD wear-leveling / TRIM / Volume Shadow Copies / backups.
- `$MFT` / USN / `$LogFile` forensics. Fake timestamps highlight tampering.
- Side channels: MAC comparison is constant-time. The software AES path uses a
  table-free, branchless S-box (ct_sbox); on AES-NI CPUs the hardware path is
  used. No formal side-channel audit has been performed.
- Hardware keyloggers and physical access to a running machine.

## Binary anonymity
The build zeroes TimeDateStamp / CheckSum / the Rich header / the debug
directory. A string audit looks for `.pdb`, `\Users\`, the current username
and the current PC name. **No code signing**: Authenticode would deanonymize
the author - a deliberate trade-off. Integrity is provided by SHA-256
published in two independent channels.

**Binary anonymity != user anonymity.** Windows still records the program
run (Prefetch, Amcache, SRUM, event logs). The program does not clean
these: they are system-owned data and require administrator privileges.

## What is cleaned, what is not
Cleaned: the current account's current session - scratch dir (`--session`),
Recent / Jump Lists touched this session, the program's own temp files,
screen / input queue / clipboard.
Deep (menu `13 -> 2`, confirm with `CLEAN`): also the account's history
lists (file dialog MRU, Win+R, UserAssist) - records, not files.
NOT cleaned: pagefile / hiberfil, `$MFT` / USN, SSD leftovers,
Prefetch / Amcache / SRUM, VSS, event logs.
For a real guarantee use BitLocker, a RAM disk, or a Live OS.

## Estimating secret strength
One password guess costs scrypt(N=65536, r=8, p=1) and depends on the
hardware. **Menu 16 / `--bench`** measures YOUR CPU.
`years = 2^bits / guesses_per_sec / 3.15576e7`
These are UPPER bounds of uniform brute force; dictionary + rule attacks
are much faster. GPU farms are a different class of hardware.
Recommended: 8-12 random words (menu 7) or a fully random 256-bit master
key (menu 6 -> 2).

## Honestly about the cryptography
Standard, KAT-verified parts: SHA-256, HMAC, HKDF, scrypt, AES-256
(AES-NI and software paths produce identical output), ChaCha20. In format
V1 no home-grown layers are used. Legacy formats keep them as an
additional, non-audited layer; security rests on AES-CTR + ChaCha20 +
HMAC + scrypt. **There has been no external audit.** The format is open
(see `FORMAT.md`).

## Pre-release checks
- `build_tests.bat --stress=3`  regression
- `ProteusAudit`                 full attack suite
- `prepare_release.ps1`        personal-data + artifact scan

## If you lose something
Password / master key / masked key / `.pkey` / private codebook - without
them the data cannot be recovered. `proteus.vault` is not critical if the
key was written down offline. There is deliberately no recovery kit:
keep a second copy on a separate medium (menu 15).

## Self-destruct (menu 17 / `--wipe`)
Shreds gate, keys, vault, codebook, config, traces, and schedules the
removal of the running executable. Containers (`.dat`) are NOT touched.
On Windows the removal runs in a detached process; on POSIX the running
executable is unlinked directly. Confirm with `DESTROY`.