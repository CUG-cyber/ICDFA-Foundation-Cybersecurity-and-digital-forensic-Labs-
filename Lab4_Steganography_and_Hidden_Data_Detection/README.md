# BMP Steganography and Evidence Integrity

**Digital forensics portfolio project · ICDFA WADF202 Module 8 · Kali Linux**

I embedded and recovered two controlled notes using Steghide, verified both recovered payloads byte for byte, and confirmed that the original BMP still matched its baseline SHA-256. The exercise demonstrates evidence preservation, binary inspection, and verification of recovered data.

## Findings at a glance

| Check | Observed result |
| --- | --- |
| Carrier | 24-bit Windows BMP, 1,365 × 2,265 pixels |
| Original and guided stego image size | 9,277,494 bytes each |
| Initial 64 bytes | Identical, including the `42 4D` (`BM`) signature |
| Whole-file SHA-256 | Different for the original and guided stego BMP |
| Guided and independent payloads | Both originals and extracted copies matched by SHA-256 and `diff` |
| Original carrier reverification | Baseline check returned `OK` |

## 1. Prepare the workspace and preserve the carrier

I created separate directories for source evidence, working files, recovered output, and logs. The first package lookup failed. A later check confirmed Steghide at `/usr/bin/steghide`.

![Kali lab workspace and initial package lookup](screenshots/01-kali-workspace.png)

I verified the carrier’s format with `file` and recorded its SHA-256 before embedding either note.

![BMP format identification and baseline SHA-256](screenshots/02-carrier-baseline.png)

## 2. Embed, extract, and verify the guided note

I created `secret.txt` as the controlled payload and recorded its SHA-256 before embedding.

![SHA-256 of the controlled evidence note](screenshots/03-controlled-note-hash.png)

Steghide wrote a separate image, `tower_stego_lab4.bmp`. I hashed that image and used the assigned passphrase to extract `extracted_secret.txt`.

![Guided Steghide embedding, output hash, and extraction](screenshots/04-guided-embedding-and-extraction.png)

The original and extracted notes had identical hashes. `diff` confirmed identical contents, and the original BMP passed its baseline hash check.

![Matching guided-note hashes and successful carrier verification](screenshots/05-guided-integrity-verification.png)

## 3. Compare the original and stego BMPs

The size and first 64 bytes matched, while the full SHA-256 changed. The difference therefore occurred beyond the inspected opening bytes.

![Carrier and stego BMP size, SHA-256, and opening-byte comparison](screenshots/06-bmp-byte-comparison.png)

The selected evidence phrase returned no match in the readable strings from either BMP. The verified extraction established that the stego image contained the original payload.

![Targeted readable-strings search of both BMPs](screenshots/07-readable-strings-check.png)

## 4. Document tool availability

The Kali shell returned no executable path for StegSeek. The lab evidence documents the known-passphrase extraction fallback. A dictionary test was not performed.

![StegSeek availability check with no executable path returned](screenshots/08-stegseek-availability.png)

## 5. Repeat the process with an independent note

I created a second note and embedded it into `tower_stego_independent.bmp`. After recording that image’s SHA-256, I extracted the note using the same passphrase used to embed it.

![Independent note embedding, hashing, and extraction](screenshots/09-independent-embedding.png)

The original and extracted independent notes matched by SHA-256 and `diff`. The carrier again passed its integrity check.

![Independent note hash comparison and original carrier verification](screenshots/10-independent-integrity-verification.png)

## Forensic takeaway

Matching sizes and file headers can coexist with different content elsewhere in a file. Combining binary inspection, full-file hashing, and payload verification established what changed and whether recovery preserved the note. The comparison did not locate the individual embedding positions.

**Skills demonstrated** · Kali Linux · evidence preservation · SHA-256 verification · hex and strings analysis · controlled evidence recovery · technical reporting
