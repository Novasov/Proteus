# Codebook guide - NOVASOFT Proteus V1

## 1. What it is
A **codebook** is a private list of **1024 words** (4 sections x 256). It is used
by the narrative mode and its 16-byte fingerprint is embedded in every container
header. A container created with codebook **A** is rejected under codebook **B**
*before* any key derivation. The codebook is therefore a **mandatory third factor**.

Three different secrets - do not mix them:

| Secret | What it opens | Does the recipient need it? |
|---|---|---|
| Program password (gate) | your LOCAL store (.pkey, vault, codebook) | **No** |
| Container secret | the `.dat` / narrative container | **Yes** |
| Codebook | extra mandatory factor, if one was active | **Yes, if used** |

## 2. File format
Plain text. The extension does not matter (`.txt` is conventional) - the program
parses the content. `CODEBOOK_TEMPLATE.txt` is a commented reference template.

[ADJECTIVES]
256 lowercase words, one per line
[NOUNS]
256 lowercase words
[VERBS]
256 lowercase words
[ADVERBS]
256 lowercase words

Rules: lowercase `a-z` only; no digits/spaces/hyphens/accents; exactly 256 per
section; no duplicates inside a section (repeats across sections are fine);
32 template words are reserved (listed in `CODEBOOK_TEMPLATE.txt`).

## 3. Create a private codebook
1. Run Proteus, press `10` (Settings).
2. Press `10` again (Generate private codebook).
3. Press Enter for the default path, or type a path (e.g. `E:\mybook.txt`).
4. The program prints the fingerprint and activates it. The banner shows
   `[DICT] <fingerprint> (private codebook)`.
5. **Make a second copy on another medium immediately.**

## 4. Load an existing codebook
Settings (`10`) -> `11` -> type or drag the file path. Sealed codebooks are
unwrapped automatically when the program is unlocked. The banner confirms the
active fingerprint.

To go back to the built-in lexicon: Settings -> `13`.

## 5. Encrypt with it
Just encrypt normally (menu `1`). While a private codebook is active, every new
container binds to it. The program prints a reminder that the codebook is required.

## 6. Decrypt
Load the **same** codebook first (Settings -> `11`), then menu `2`. If it is the
wrong one, the program refuses and prints the fingerprint the container needs:

[-] WRONG LEXICON. This container needs codebook fingerprint ABCD...,
but the active one is 1234....

Load the codebook with that fingerprint, or reset to built-in (`13`) if the
container was made with the built-in lexicon.

## 7. Sending files to someone
Send through **separate channels**:
- the container (`.dat` or narrative `.txt`);
- the passphrase / PIN (voice, messenger);
- the `.pkey` if a key file was used (menu `15` exports an unsealed copy);
- the codebook file **only if** a private one was active.

Never put all factors in one archive - that defeats the purpose. Renaming a
`.pkey` to `.dat` is fine (the program recognises it by content), but obscurity
is not security: separation of channels is.

## 8. Loss
Losing the codebook means losing the data. There is no recovery, by design.