# Data Carving & File Recovery — xxd, The Sleuth Kit, Binwalk and Scalpel

A hands-on forensic examination of how files are identified and recovered **from raw bytes** when file-system metadata is missing or unreliable. The lab moves from hex-level analysis of a single JPEG, through file-system and sector-level inspection with The Sleuth Kit, to signature discovery with Binwalk and a full **Scalpel carve of a deleted-file USB image**, with hash verification and explicit limitations at every stage.

> 🎓 **Context:** WADF202 Computer and Digital Forensics practical, run on Kali Linux 2026.1 (VirtualBox). All inputs are instructor-supplied, authorised training evidence. Original evidence files were kept in a read-only `evidence/` folder; all working files and outputs went to separate folders.

---

## 🎯 Summary of Results

| Area | Outcome |
|---|---|
| JPEG header/footer identification (`xxd`) | ✅ SOI `FF D8` at start, EOI `FF D9` at end |
| Reconstruction from a plain hex dump (`xxd -r -p`) | ✅ MD5 and SHA-256 **identical** to the original |
| Readable metadata strings (`strings`) | ✅ Camera, software, name and date strings located with offsets |
| FAT12 image examined with Sleuth Kit | ✅ `Income.xls` at metadata address 13 |
| Binwalk signature scan | ✅ JPEG/EXIF, TIFF structure and copyright string located (fallback scan; see limitations) |
| USB image prepared and partition confirmed | ✅ FAT16 partition starting at **sector 128** (confirmed with `mmls`, not assumed) |
| Scalpel JPEG carve | ✅ **17 candidates** (8 Exif + 9 JFIF); two viewed successfully |
| Carved output vs the supplied sample JPEG | ℹ️ **No exact SHA-256 match** in the recorded output |

## 🧰 Tools & Environment

| Component | Detail |
|---|---|
| OS | Kali Linux 2026.1 (VirtualBox) |
| Hex / strings | `xxd`, `strings` |
| File-system analysis | The Sleuth Kit: `img_stat`, `mmls`, `fsstat`, `fls`, `istat`, `icat`, `blkcat` |
| Signature discovery | Binwalk |
| Carving | Scalpel 1.60 |
| Archive / hashing | 7-Zip 26.00, `md5sum`, `sha256sum` |

## 🗂️ Repository Structure

```
data-carving-report/
├── README.md
└── screenshots/
    ├── 01-evidence-download-j-ub-law-jpg.png
    ├── 02-evidence-download-120m-7z-archive.png
    ├── ...
    └── 28-visual-validation-carved-00000001-jpg.png
```

Lab workspace layout used during the exercise: `evidence/` (untouched inputs), `working/` (copies and temporary files), `recovered/` (outputs), `logs/` (command output via `tee`), `screenshots/`.

---

## 🔐 1. Evidence Handling & Baseline Hashes

Three training inputs were downloaded and hashed **before** any analysis:

| Input | MD5 | SHA-256 |
|---|---|---|
| `Ch01InChap01.dd` | `a117773bcf1fc88ec0ab8e0a349fbbcb` | `3ce8053e4f3d9c8ab98b3aadb2480685efb8e4980d34297b83bd5a09b1a7b122` |
| `J_ub_law.jpg` | `83a360ac7f7e0ca318e5bfe39f95f137` | `238ff34393c50e52c0e8b14fcff8ec7dc29e23914dbc435f8ef998d172a91468` |
| `120M.7z` | `dfe7b5424e54cd1bf50d5df47aceeb3c` | `2d2a3d93c9ec65bcad9f89c9894429ea72caa8add07726a3b96ec9a6ab6a58ce` |

An initial log write failed because the path was relative to `evidence/`; running the hash commands from the lab root fixed it.

![Downloading the JPEG sample (1,692,150 bytes)](screenshots/01-evidence-download-j-ub-law-jpg.png)
![Downloading the USB archive](screenshots/02-evidence-download-120m-7z-archive.png)
![Evidence inventory and baseline hashes saved to logs/](screenshots/03-evidence-inventory-and-baseline-hashes.png)

---

## 🔬 Part A — File Signatures & Hex Reconstruction

```bash
xxd -g 1 -l 32 evidence/J_ub_law.jpg                 # header
tail -c 32 evidence/J_ub_law.jpg | xxd -g 1          # footer
xxd -p evidence/J_ub_law.jpg > working/J_ub_law.hex  # plain hex dump
xxd -r -p working/J_ub_law.hex > recovered/J_ub_law_reconstructed.jpg
```

The first bytes are `FF D8` (Start of Image) followed by `FF E1` (APP1) and an `Exif` identifier; the last two bytes are `FF D9` (End of Image). These are exactly the markers a carving tool searches for.

![JPEG header and footer in xxd](screenshots/04-xxd-jpeg-header-and-footer-signatures.png)

The hex dump was reversed into a new file and compared with the original. **Both MD5 and SHA-256 matched**, proving the round trip preserved every byte.

![Hex dump, reverse conversion and matching hashes](screenshots/05-xxd-plain-hex-reverse-and-hash-match.png)

## 🔤 Part B — Readable Strings & Metadata Clues

`strings -a -t x -n 4` was used to list printable text with hexadecimal offsets:

| Observable value | Hex offset |
|---|---|
| Exif identifier | `0x6` |
| NIKON CORPORATION / NIKON D4 | `0xE0` / `0xF2` |
| Adobe Photoshop 21.1 (Macintosh) | `0x10B` |
| A personal-name string | `0x140` |
| `2020:08:20 10:20:05` | `0x12C` |
| `2013:10:08 18:56:21` | `0x3A2` and `0x3B6` |
| "Merrick School of Business" | `0x1861` |

These record what the file **contains**. Their field meanings and provenance were not independently verified, and only values actually visible in the output were recorded.

![Strings with offsets: camera, software, name, dates](screenshots/06-strings-camera-software-and-date-offsets.png)
![Strings with offsets: business-school name and date-like text](screenshots/07-strings-business-school-and-date-text.png)

---

## 🗄️ Part C — File-System Metadata & Data Units (Sleuth Kit)

On `Ch01InChap01.dd`: `img_stat` showed a raw 1,474,560-byte image with 512-byte sectors; `mmls` printed **no partition list**; `fsstat` identified **FAT12 starting at sector 0**; and `fls` listed `Income.xls` at **metadata address 13**.

![img_stat, mmls and fsstat](screenshots/08-sleuthkit-img-stat-mmls-fsstat-fat12.png)
![FAT12 layout and directory listing](screenshots/09-sleuthkit-fat12-layout-and-fls-listing.png)

### A mistake, documented rather than hidden

The first `icat` and `blkcat` attempts failed with *"Missing image name and/or address"* because the inode and sector operands were omitted.

![icat — first attempt, missing address](screenshots/10-icat-first-attempt-missing-address-error.png)
![blkcat — first attempt, missing address](screenshots/11-blkcat-first-attempt-missing-address-error.png)

### Corrected commands (shown from a prior run of the same image)

> **Transparency note:** the successful reads below are evidence from an **earlier examination of the same image** (the baseline MD5 matches the current one), not from this Kali session. The report labels them as prior-run evidence.

`istat` on address 13 reported an allocated, 13,824-byte file on contiguous **sectors 285–311**. At 512 bytes each, 27 sectors account for the whole file (27 × 512 = 13,824). `icat` (by metadata address) and `blkcat` (by sector range) produced files with identical MD5 and SHA-256.

```bash
istat  working/Ch01InChap01.dd 13
icat   working/Ch01InChap01.dd 13       > recovered/icat/INCOME.XLS
blkcat working/Ch01InChap01.dd 285 27   > recovered/blkcat/INCOME.XLS
```

![istat — file size and sectors 285–311](screenshots/12-prior-run-istat-income-xls-sectors-285-311.png)
![icat extraction and hashes](screenshots/13-prior-run-icat-extraction-and-hashes.png)
![blkcat extraction matches icat](screenshots/14-prior-run-blkcat-extraction-hash-match.png)

---

## 🧩 Part D — Binwalk Signature Discovery

```bash
binwalk evidence/J_ub_law.jpg 2>&1 | tee logs/binwalk-jpeg-scan.txt
```

| Decimal | Hex | Detected content |
|---|---|---|
| 0 | `0x0` | JPEG image data with EXIF |
| 12 | `0xC` | Little-endian TIFF structure within the EXIF area |
| 26,844 | `0x68DC` | Adobe Systems copyright string |

The signature at byte zero identifies the outer JPEG; the TIFF structure is consistent with embedded EXIF metadata.

> **Limitation:** the instructor-provided `File_carving.docx` was unavailable, so the demonstrated manual and automatic extraction workflow was **not performed**. The fallback documented signature *discovery* on the supplied JPEG only.

![Binwalk fallback scan](screenshots/15-binwalk-fallback-scan-of-jpeg.png)

---

## 💽 Part E — Preparing the USB Image & Confirming the Partition Offset

```bash
7z l evidence/120M.7z | tee logs/usb-archive-list.txt
7z x evidence/120M.7z -oworking/usb
```

The archive held a raw image of **124,780,544 bytes** and a separate 1,685-byte text file.

![7-Zip archive listing](screenshots/16-7z-archive-listing-120m.png)
![Successful extraction](screenshots/17-7z-extraction-of-usb-image.png)

| Extracted image | Hash |
|---|---|
| MD5 | `ba4a1d0ba49f4a6667b00a3b3e85e604` |
| SHA-256 | `9bfe4b5634ade30764f0e581a4686930f7fab0472378595b789b0cdb248c91d9` |

### The offset was confirmed, not copied

The lab guide mentions an offset of 128, but the value was verified with `mmls`: a DOS partition table with a **FAT16 partition starting at sector 128** (byte offset 128 × 512 = **65,536**).

The partition arithmetic is self-consistent: 124,780,544 bytes ÷ 512 = 243,712 sectors, and the partition runs from sector 128 for 243,584 sectors (128 + 243,584 = 243,712), so it fills the rest of the disk after the 128-sector gap.

```bash
mmls "$usb_image"
fsstat -o 128 "$usb_image"
fls -o 128 "$usb_image"
```

`fsstat` confirmed FAT16 with 512-byte sectors and **2,048-byte clusters**. `fls` marked `J_ub_law.jpg` and `J_ub_night.jpg` as **deleted**, at metadata addresses 41 and 44.

![Extracted-image hashes and partition table](screenshots/18-usb-image-hashes-and-mmls-partition-table.png)
![fsstat with offset 128 — FAT16](screenshots/19-fsstat-offset-128-fat16.png)
![FAT16 geometry and start of the directory listing](screenshots/20-fat16-geometry-and-fls-listing-start.png)
![Root directory — deleted entries marked with *, including both JPEGs](screenshots/21-fls-root-directory-deleted-jpegs.png)

---

## ⛏️ Part F — Carving Deleted JPEGs with Scalpel

The Exif and JFIF JPEG rules were enabled in a **local copy** of the Scalpel configuration (the system file was not edited). Both rules use the footer `FF D9` and a maximum carve size of 5,242,880 bytes:

```
jpg  y  5242880  \xff\xd8\xff????Exif  \xff\xd9  REVERSE
jpg  y  5242880  \xff\xd8\xff????JFIF  \xff\xd9  REVERSE
```

```bash
scalpel -c working/scalpel-jpeg.conf \
        -o recovered/scalpel-usb-jpeg \
        working/usb/120M/usb_fat_carving.001 2>&1 | tee logs/scalpel-usb-jpeg.txt
```

![Scalpel configuration — Exif and JFIF rules active](screenshots/22-scalpel-config-exif-jfif-rules-enabled.png)

Scalpel 1.60 scanned the whole image in two passes and reported **17 carved files: 8 Exif and 9 JFIF**.

![Scalpel completion output](screenshots/23-scalpel-run-17-files-carved.png)

### Reviewing the results

The `audit.txt` log records each carve's start offset and length. File type, MD5 and SHA-256 were then recorded for every carved JPEG into `logs/`.

![Audit excerpt and file-type / hash commands](screenshots/24-scalpel-audit-and-file-type-hash-commands.png)
![file(1) results identify the carved Exif and JFIF JPEGs](screenshots/26-file-type-results-exif-and-jfif-jpegs.png)

**Comparison with the original sample:** searching the carved-output SHA-256 log for the digest of the supplied `J_ub_law.jpg` returned **no exact match**.

![SHA-256 search — no match](screenshots/25-sha256-search-no-match-for-sample-jpeg.png)

**Visual validation:** two 1920 × 1080 Exif outputs (`00000000.jpg`, `00000001.jpg`) rendered correctly in the image viewer.

![Carved 00000000.jpg rendered in the image viewer](screenshots/27-visual-validation-carved-00000000-jpg.png)
![Carved 00000001.jpg rendered in the image viewer](screenshots/28-visual-validation-carved-00000001-jpg.png)

---

## ⚠️ Limitations & Careful Wording

A carving report is only credible if it says what the evidence does **not** prove:

- Carving a byte range that starts with a JPEG signature and ends at a footer does **not** guarantee an intact image. Fragmented files or chance matches can yield partial or extra data.
- Only **two of the 17** candidates were visually checked; the report does not claim the others are intact.
- A whole-image carve can return allocated files, unallocated content or fragments, so the **17 carved outputs and the two deleted FAT16 directory entries are separate findings**, and it is not established that every candidate corresponds to a deleted entry.
- The absence of an exact hash match to the supplied sample does **not** show the sample is absent from the image. A carved copy can differ from the original (for example trailing bytes), and the cause was not investigated.
- Part C's successful `icat`/`blkcat` reads come from a **prior run** of the same image, not this session.
- The Binwalk manual and automatic **extraction** workflow was not performed (`File_carving.docx` unavailable).
- A screenshot or log of the **final baseline-manifest hash checks** was not captured, so the commands are documented without claiming a recorded result:

```bash
md5sum    -c logs/original-md5.txt
sha256sum -c logs/original-sha256.txt
md5sum    -c logs/usb-image-md5.txt
sha256sum -c logs/usb-image-sha256.txt
```

- The audit screenshot is an excerpt; the full audit and per-file hash logs remain in the lab workspace.

## 💡 Key Skills Demonstrated

- Recognising and explaining file signatures (JPEG SOI/EOI) and using them to reason about carving
- Hex-level analysis with `xxd`, including a verified byte-exact round trip
- Extracting and recording evidence of embedded metadata from `strings` output with offsets, without over-interpreting it
- Reading file-system structure and data units with Sleuth Kit, and linking inode, sector and size arithmetic
- **Confirming** a partition offset with `mmls` and checking that the numbers add up, instead of trusting the lab guide
- Configuring and running Scalpel, then validating output by file type, hash and visual inspection
- Documenting mistakes, prior-run evidence and missing resources openly, and separating observations from conclusions

---

## ⚖️ Disclaimer

This project was completed as part of a supervised digital-forensics training course, using authorised training evidence in an isolated virtual lab. It is shared for portfolio/educational purposes to demonstrate forensic carving and recovery methodology. Do not apply these techniques to any device or data without proper legal authorisation.
