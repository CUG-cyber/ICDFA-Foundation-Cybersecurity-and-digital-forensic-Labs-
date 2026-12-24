# BMP Steganography and Evidence Integrity

**Digital forensics portfolio project · ICDFA WADF202 Module 8 · Kali Linux**

I embedded and recovered two controlled notes using Steghide, verified both recovered payloads byte for byte, and confirmed that the original BMP still matched its baseline SHA-256. The exercise demonstrates evidence preservation, binary inspection, and verification of recovered data.

## Scenario

During a digital evidence review, an image is suspected of carrying a hidden message. In this controlled ICDFA lab, I played the role of a junior forensic analyst. I used the authorized BMP to create a stego image from a known payload, then examined and recovered that payload so I could verify every result against a recorded baseline. The independent exercise repeated the process with a second note.

## Objectives

- Preserve the carrier and establish SHA-256 baselines for the carrier and the notes.
- Demonstrate how steganography conceals the presence of a message and how encryption protects its contents.
- Use Steghide to embed and extract two controlled notes, then verify each extracted copy byte for byte.
- Compare the image size, header bytes, full-file hashes, and readable strings to understand what each check can reveal.
- Document tool availability, the extraction fallback, and the limits of the findings.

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

**Purpose.** Establish a known starting point so any later change to the carrier can be detected.

**Method.** I separated source evidence, working files, recovered output, and logs. I checked for Steghide, used `file` to identify the carrier, and recorded its SHA-256 before embedding.

**Outcome.** The first package lookup failed. A later check confirmed Steghide at `/usr/bin/steghide`.

![Kali lab workspace and initial package lookup](screenshots/01-kali-workspace.png)

`file` identified a 24-bit Windows BMP at 1,365 × 2,265 pixels. The saved digest served as the reference for later integrity checks.

![BMP format identification and baseline SHA-256](screenshots/02-carrier-baseline.png)

## 2. Embed, extract, and verify the guided note

**Purpose.** Test whether a known message can be concealed and recovered without changing the message’s bytes.

**Method.** I created and hashed `secret.txt`, then embedded it with Steghide into a separate file named `tower_stego_lab4.bmp`. I hashed the stego image, extracted the note with the assigned passphrase, and compared the extracted file with the original using SHA-256 and `diff`.

![SHA-256 of the controlled evidence note](screenshots/03-controlled-note-hash.png)

![Guided Steghide embedding, output hash, and extraction](screenshots/04-guided-embedding-and-extraction.png)

**Outcome.** Steghide recovered `extracted_secret.txt`. The two note hashes matched, `diff` confirmed identical contents, and the original BMP passed its baseline hash check.

![Matching guided-note hashes and successful carrier verification](screenshots/05-guided-integrity-verification.png)

## 3. Compare the original and stego BMPs

**Purpose.** Find out whether changes caused by embedding are visible in basic file checks.

**Method.** I used `stat` to compare sizes, `xxd` to inspect the first 64 bytes, and `sha256sum` to compare the complete files. I also used `strings` to search both images for a distinctive phrase from the original note.

**Outcome.** The size and first 64 bytes matched. The full SHA-256 differed, placing the byte changes beyond the inspected opening region.

![Carrier and stego BMP size, SHA-256, and opening-byte comparison](screenshots/06-bmp-byte-comparison.png)

The selected evidence phrase returned no match in the readable strings from either BMP. The verified extraction established that the stego image contained the original payload.

![Targeted readable-strings search of both BMPs](screenshots/07-readable-strings-check.png)

## 4. Document tool availability

**Purpose.** Determine which recovery check the lab environment could support and record the test actually performed.

**Method.** I checked whether the Kali shell could find StegSeek using `command -v`. The lab allowed known-passphrase extraction and integrity verification as a fallback if the tool was unavailable.

**Outcome.** The shell returned no executable path. The documented verification used the known-passphrase fallback. A dictionary test was not performed.

![StegSeek availability check with no executable path returned](screenshots/08-stegseek-availability.png)

## 5. Repeat the process with an independent note

**Purpose.** Demonstrate that the workflow can be repeated with a different payload and passphrase.

**Method.** I wrote a second note explaining the relevance of steganography to forensics, embedded it into `tower_stego_independent.bmp`, and recorded that image’s SHA-256. I extracted the note using its known passphrase and repeated the hash and direct file comparisons.

![Independent note embedding, hashing, and extraction](screenshots/09-independent-embedding.png)

**Outcome.** The original and extracted independent notes matched by SHA-256 and `diff`. The carrier again passed its integrity check.

![Independent note hash comparison and original carrier verification](screenshots/10-independent-integrity-verification.png)

## Forensic takeaway

Image steganography can use substitution to store data by modifying existing values. Changing the least significant bit of an 8-bit color channel changes its value by at most one, which illustrates why small byte changes can be hard to see in the rendered image.

Matching sizes and file headers can coexist with different content elsewhere in a file. Combining binary inspection, full-file hashing, and payload verification established what changed and whether recovery preserved the note. The comparison did not locate the individual embedding positions.

**Skills demonstrated** · Kali Linux · evidence preservation · SHA-256 verification · hex and strings analysis · controlled evidence recovery · technical reporting
