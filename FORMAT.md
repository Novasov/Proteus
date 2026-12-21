# NOVASOFT Proteus V1 — container format

Product version is **V1**. Three on-disk generations: **Legacy**, **Classic**, **Modern**.
All integers little-endian. Hex values are on-disk bytes (compatibility), not product versions.

## Classic format (writeV8 = off)
Header: 84 bytes, then ciphertext.

| Off | Size | Field |
|---|---|---|
| 0  | 4 | magic `PROT` |
| 4  | 2 | format byte `0x0760` |
| 6  | 2 | scrypt `r` |
| 8  | 4 | scrypt `N` |
| 12 | 16 | random salt |
| 28 | 16 | lexicon fingerprint = SHA256(lexicon)[0..15] |
| 44 | 8  | ciphertext length |
| 52 | 32 | HMAC-SHA256(K_HMAC, header[0..51] || ciphertext) |

Cascade: AES-256-CTR(K_AES1, IV1) then ChaCha20(K_ChaCha, Nonce). Reverse on decrypt.

> Note: the reader tolerates up to 3 trailing bytes after the ciphertext
> (narrative %4 alignment). They are NOT covered by the HMAC and carry no
> payload; anything >3 bytes is rejected. Binary `.dat` containers normally
> have a zero-length tail.

## Legacy (readable, not written by default)
Same 84-byte header, bytes `0x0730 / 0x0740 / 0x0750`. Extra non-audited layers
(whitening, S-boxes, ARX64, Feistel-64, permutation, CFB-sponge) on top of the same
standard core. Security rests on AES-CTR + ChaCha20 + HMAC + scrypt.

## Modern streaming format (writeV8 = on, default; menu 18)
Header: 116 bytes, then chunks (<= 1 MiB) each + 16-byte Poly1305 tag.

| Off | Size | Field |
|---|---|---|
| 0  | 4  | magic `PROT` |
| 4  | 2  | format byte `0x0800` |
| 6  | 2  | flags |
| 8  | 4  | argon2id mKiB (default 65536) |
| 12 | 2  | argon2id t (default 3) |
| 14 | 2  | argon2id p (default 4) |
| 16 | 16 | random salt |
| 32 | 16 | lexicon fingerprint |
| 48 | 4  | chunk size (default 1 MiB) |
| 52 | 24 | nonce seed |
| 76 | 8  | framed total length |
| 84 | 32 | HMAC-SHA256(K_MAC, header[0..83]) |

KDF: Argon2id(secret, salt||fp) -> HKDF -> K_AEAD, K_MAC.
Per-chunk nonce: seed XOR LE64(index) in last 8 bytes.
Per-chunk AAD: header || LE64(index) || LE32(len) || final_flag.
Constant RAM. Any size, incl. x86. Auto-detected in menus 2/3; menu 18 forces it.
Original filename stored as UTF-8 inside the encrypted meta.

## Ciphertext inner layout (Classic / Legacy)
flags(1) | extLen(1) | ext | realLen(8) | payload | random chaff | padLen bytes (=padLen).
cipherLen = bucket + padLen, multiple of 16. Buckets 4K…4G then 1G steps; Exact = exact size.

## Name envelope (Classic, extension `.pfn`)
"PRTNAME1"(8) | nameLen u16 | UTF-8 filename | file bytes. Inside ciphertext.

## Key file `.pkey` (44 bytes)
"PRTKEY01"(8) | 32 random bytes | CRC(4)=SHA256(first 40)[0..3]. Secret=SHA256(the 32 bytes).
A Proteus CONTAINER is never accepted as a key file (decrypt it first).

## Masked / Master key
PRT-2FA- + Base64(HMAC-SHA256(keyFileSecret,"PROTEUS_2FA_MIX_V1"||PIN)).
PRT-KEY- + Base64(salt(32)||key(32)||CRC(4)). Broken tokens rejected.

## DPAPI vault (Windows only)
"PROTVLT1"(8) | len u32 | CryptProtectData blob; entropy=SHA256("PROTEUS_VAULT_ENTROPY_V1").

## Container identifier (filename)
hex(SHA256(salt||"PROTEUS_VAULT_PUBLIC_ID_V75")[0..7]) — 16 hex chars.

## Compatibility
| Byte | Generation | Readable by V1 | Writable by V1 |
|---|---|---|---|
| 0x0730 / 0x0740 / 0x0750 | Legacy | yes | no (dev only) |
| 0x0760 | Classic | yes | yes (writeV8=off) |
| 0x0800 | Modern | yes (auto) | yes (default / menu 18) |