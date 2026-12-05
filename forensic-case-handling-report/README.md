# Digital Forensics Case Handling - Autopsy & The Sleuth Kit Analysis of a FAT12 Disk Image

A forensically sound examination of an instructor-provided raw disk image (`Ch01InChap01.dd`), covering evidence acquisition, integrity preservation, deleted-file identification, metadata review, keyword searching, file extraction by three independent methods, and post-examination hash verification - using **Autopsy 4.23.1** (GUI) and **The Sleuth Kit 4.12.1** (command line) cross-checked against each other.

> 🎓 **Context:** ICDFA digital forensics practical (examination dates 3–4 December 2026, evidence ID `E001`). The image is an authorised training image; all work was done on a separate working copy, with outputs written to dedicated folders. Apparent credentials in the source data were not used or reproduced, and customer names in the spreadsheet screenshot are redacted.

---

## 🎯 Summary of Findings

- The image is a raw `.dd` file of **1,474,560 bytes** containing a **FAT12** file system starting at sector 0 (no partition table, consistent with a floppy image).
- **Six regular file-system entries** were found: **two allocated** and **four deleted**. Autopsy additionally **carved two Word documents** whose sizes match two of the deleted ones.
- The allocated spreadsheet `Income.xls` was extracted **three independent ways** (`icat`, `blkcat`, `tsk_recover`); all three copies produced **identical MD5 and SHA-256 hashes**, matching the values Autopsy reported, and the file opened correctly in Excel Protected View.
- After the examination, **all four integrity checks returned OK** — the original and working images were byte-for-byte unchanged.

## 🧰 Tools & Environment

| Component | Detail |
|---|---|
| GUI forensic suite | Autopsy 4.23.1 (Windows) |
| CLI toolkit | The Sleuth Kit 4.12.1 (Ubuntu on WSL): `img_stat`, `mmls`, `fsstat`, `fls`, `istat`, `icat`, `blkcat`, `tsk_recover` |
| Integrity | GNU `md5sum` / `sha256sum` |
| Document check | Microsoft Excel (Protected View) |
| Time zone | `America/Santiago` in Autopsy; timestamps are recorded as displayed by each tool, not interpreted as proof of a person's actions |

## 🗂️ Repository Structure

```
forensic-case-handling-report/
├── README.md
└── screenshots/
    ├── 01-lab-folder-structure-and-baseline-hashes.png
    ├── 02-working-copy-created-hashes-match.png
    ├── ...
    └── 21-final-integrity-verification-all-ok.png
ICDFA_Forensic_Investigation/
├── ICDFA_Final_Forensic_Report.pdf        # final written report (15 pages)
├── ICDFA_Forensic_Investigation.aut       # Autopsy case file
├── autopsy.db                             # Autopsy case database
├── Export/                                # files exported from Autopsy
│   ├── Income.xls                         # MD5 6a2e65af…  SHA-256 8d7cd720…
│   └── Billing Letter.doc                 # deleted file, MD5 9fe241d0…
├── Log/                                   # Autopsy application logs
│   ├── autopsy.log.0
│   ├── autopsy.log.1
│   └── autopsy.log.2
├── Reports/
│   └── ICDFA_Forensic_Investigation HTML Report 12-04-2026-14-19-18/
│       └── report.html                    # Autopsy HTML report (open this first)
├── ModuleOutput/                          # ingest-module output (keyword index, PhotoRec carver)
├── logs/                                  # Sleuth Kit + hash logs (add from WSL)
├── recovered/                             # icat / blkcat / tsk_recover output (add from WSL)
└── screenshots/                           # numbered evidence screenshots (21)
```
```

Screenshots are numbered in the order the work was performed, with descriptive filenames so each is self-explanatory in a GitHub repo browser.

---

## 🔐 1. Evidence Acquisition & Chain of Custody

A dedicated case directory separated `evidence/`, `working/`, `recovered/`, `screenshots/`, `logs/` and `reports/`. Baseline MD5 and SHA-256 hashes of the original image were recorded **before** any examination began.

| Field | Record |
|---|---|
| Evidence ID | E001 |
| Source | Instructor-authorised download |
| File / format | `Ch01InChap01.dd` — raw, 1,474,560 bytes |
| MD5 | `a117773bcf1fc88ec0ab8e0a349fbbcb` |
| SHA-256 | `3ce8053e4f3d9c8ab98b3aadb2480685efb8e4980d34297b83bd5a09b1a7b122` |

A Windows `Zone.Identifier` sidecar file was present and was deliberately **not** treated as part of the raw image.

![Lab folders, evidence size and baseline hashes](screenshots/01-lab-folder-structure-and-baseline-hashes.png)

## 🧬 2. Working-Copy Preservation

A working copy was made with `cp -p`, the original was made read-only with `chmod a-w`, and both copies were hashed and compared — MD5 and SHA-256 matched the baseline for each.

![Working copy created, hashes match](screenshots/02-working-copy-created-hashes-match.png)

| Date | Action | Integrity record |
|---|---|---|
| 03 Dec 2026 | Acquired and recorded E001 | MD5 and SHA-256 calculated |
| 03 Dec 2026 | Created working copy; restricted original's write permissions | Both copies matched baseline |
| 04 Dec 2026 | Examined working copy; extracted outputs to separate folders | Separate recovery and log locations |
| 04 Dec 2026 | Checked both images against baseline | All four checks OK |

> **Limitation noted in the report:** making the original read-only via file permissions prevents ordinary accidental writes but is **not equivalent to a hardware write blocker**. Final integrity was therefore confirmed by hashing. Likewise, the table records the handling demonstrated in the lab, not an independently signed custody transfer.

---

## 🖥️ 3. Autopsy Case Setup

A single-user case was created and the verified working image added as a disk-image data source (sector size: Auto Detect, orphan-file exclusion left unchecked, time zone America/Santiago).

![Autopsy — Add Data Source](screenshots/03-autopsy-add-data-source.png)
![Autopsy — case interface after ingest](screenshots/04-autopsy-case-interface-after-ingest.png)

## 🗑️ 4. Deleted-File Identification

Autopsy identified **four deleted entries** and **two carved Word documents**. The carved files' sizes match two of the deleted documents, but **equal size alone does not establish identity**, and the report treats them accordingly.

| File | Size (bytes) | Classification |
|---|---|---|
| Billing Letter.doc | 24,064 | Deleted |
| confirmation.txt | 227 | Deleted |
| letter1.txt | 121 | Deleted |
| Regrets.doc | 23,552 | Deleted |
| f0000000_13_October_2003.doc | 24,064 | Carved |
| f0000049_02_November_2003.doc | 23,552 | Carved |

![Autopsy — deleted and carved file listing](screenshots/05-autopsy-deleted-and-carved-files-listing.png)

Content remained readable after deletion — but residual data says nothing about **why** a file was deleted.

## 📑 5. Spreadsheet Metadata & Classification

| Property | Finding |
|---|---|
| Name / type | `Income.xls` / Microsoft Excel |
| Size / allocation | 13,824 bytes; **allocated** |
| Embedded organization | Starships CMS |
| Embedded creation / modification | 23 Nov 2002, 03:17:08 CLST / 9 Dec 2005, 14:52:18 CLST |
| File-system creation / modification | 9 Dec 2005, 07:59:07 CLST / 9 Dec 2005, 07:52:18 CLST |

Because Autopsy showed both the filename and metadata as allocated, the spreadsheet was **extracted, not recovered** — an important distinction in forensic terminology. Embedded properties describe the file; they do **not** independently prove authorship.

![Autopsy — Income.xls metadata, allocation and hashes](screenshots/06-autopsy-income-xls-metadata-and-hashes.png)

## 🏷️ 6. Tagging & Keyword Searches

Three evidence tags were created (tag names are examiner annotations, **not conclusions**). Keyword searches returned:

- **"billing"** → 3 results (a deleted document, a carved document, and unallocated space)
- **"Starships"** → 13 results across metadata, documents, deleted files, carved documents and unallocated space — establishing a recurring reference to *Starships CMS* in the image

![Autopsy — evidence tag categories](screenshots/07-autopsy-evidence-tags.png)
![Autopsy — keyword search "billing"](screenshots/08-autopsy-keyword-search-billing.png)
![Autopsy — keyword search "Starships"](screenshots/09-autopsy-keyword-search-starships.png)

## 📄 7. HTML Report Generation

The Autopsy HTML report module was configured against the disk image with **All Results** selected, producing a case report suitable for submission as a separate exhibit.

![Autopsy — HTML report module](screenshots/10-autopsy-html-report-module-selection.png)
![Autopsy — report configuration: all results](screenshots/11-autopsy-html-report-all-results.png)

---

## 🔬 8. Image & File-System Examination (Sleuth Kit CLI)

The same image was then examined independently from the command line to cross-check Autopsy:

```bash
fls -V
img_stat working/Ch01InChap01.dd | tee logs/img_stat.txt
mmls working/Ch01InChap01.dd 2>&1 | tee logs/mmls.txt
fsstat working/Ch01InChap01.dd | tee logs/fsstat.txt
```

`img_stat` confirmed a raw image with 512-byte sectors; `mmls` returned **no output** (no partition table); and `fsstat` identified a **FAT12** file system starting at sector 0 — together consistent with a floppy-disk image.

![Sleuth Kit — version, img_stat, mmls, fsstat](screenshots/12-sleuthkit-version-img-stat-mmls-fsstat.png)
![Sleuth Kit — FAT12 layout from fsstat](screenshots/13-sleuthkit-fsstat-fat12-layout.png)

| Parameter | Value |
|---|---|
| Image size | 1,474,560 bytes |
| Sector / cluster size | 512 / 512 bytes |
| Total sector range | 0–2879 (2,880 sectors) |
| File-system offset | 0 sectors |
| FAT copies | Sectors 1–9 and 10–18 |
| Root directory | Sectors 19–32 |
| Cluster area | Sectors 33–2879 |
| Metadata range | 2–45782 |

## 📋 9. File Listings & Allocation Status

`fls` (standard, recursive, and deleted-only) listed the same six regular files seen in Autopsy; asterisks mark deleted entries.

| File | Metadata address | Status |
|---|---|---|
| Client Info.mdb | 5 | Allocated |
| Billing Letter.doc | 8 | Deleted |
| confirmation.txt | 11 | Deleted |
| Income.xls | 13 | Allocated |
| letter1.txt | 15 | Deleted |
| Regrets.doc | 17 | Deleted |

![Sleuth Kit — standard and recursive fls](screenshots/14-sleuthkit-fls-standard-and-recursive-listing.png)
![Sleuth Kit — deleted-file listing and istat on Income.xls](screenshots/15-sleuthkit-fls-deleted-and-istat-income-xls.png)

---

## 🧪 10. Extraction & Independent Verification

`istat` on metadata address 13 showed `Income.xls` occupying **sectors 285–311** — a contiguous 27-sector extent. The size cross-check closes the loop arithmetically:

> (311 − 285 + 1) × 512 = **13,824 bytes** — matching the file size reported by both Autopsy and `istat`.

The file was then extracted by two different routes:

- **Metadata-based** (`icat` using inode 13) — file identified as an OLE Compound Document (Microsoft Excel)
- **Sector-based** (`blkcat` reading 27 sectors from sector 285) — identical size and identical hashes

![icat extraction — file type and hashes](screenshots/16-icat-extraction-file-type-and-hashes.png)
![blkcat extraction — matching hashes](screenshots/17-blkcat-sector-extraction-hash-match.png)

## 📦 11. Bulk Recovery & Three-Way Hash Comparison

`tsk_recover -e` exported **all six** regular files (allocated and deleted); names and sizes matched the file-system listing. (A recovered entry does not by itself prove every deleted document is intact.)

![tsk_recover — six files exported](screenshots/18-tsk-recover-bulk-recovery-six-files.png)

The three copies of `Income.xls` (icat, blkcat, tsk_recover) were then hashed together:

| Algorithm | Matching digest (all three copies) |
|---|---|
| MD5 | `6a2e65afc5af4fc5f9da2859df134eac` |
| SHA-256 | `8d7cd7204d3dae161a8fa879e184865b3bc4a57a4e688abd522a9ff03f62252d` |

![Three-way MD5 / SHA-256 comparison](screenshots/19-three-way-md5-sha256-comparison.png)

## 📊 12. Local Examination & Final Integrity Check

The recovered spreadsheet opened in Excel **Protected View** and contained a *January Cash Flow* worksheet with five customer records and a displayed grand total of **$3,945.00**. Customer names are redacted in the screenshot.

![Income.xls in Excel Protected View (redacted)](screenshots/20-income-xls-excel-protected-view-redacted.png)

Finally, both baseline hash manifests were re-run against the original and working images. **All four checks returned OK**, confirming the image bytes were unchanged at the end of the examination.

![Final MD5 / SHA-256 verification — all OK](screenshots/21-final-integrity-verification-all-ok.png)

---

## ⚠️ Limitations & Careful Wording

Part of what makes a forensic report credible is stating what the evidence does **not** show. This report explicitly notes that:

- Equal file size between a deleted file and a carved file is **not** proof they are the same document.
- The presence of residual data does **not** establish why a file was deleted.
- Embedded document properties (author, organization) do **not** independently prove authorship.
- Tag names in Autopsy are annotations, **not** findings.
- File-permission write protection is **not** a hardware write blocker.
- Timestamps differ in display between tools (time-zone handling) and are **not** interpretations of a person's actions.

## 💡 Key Skills Demonstrated

- Establishing and documenting a forensic workflow: segregated evidence/working/output directories, baseline hashing before examination, and a working copy for all analysis
- Using **two independent toolchains** (Autopsy GUI and Sleuth Kit CLI) and reconciling their results
- Distinguishing **deleted**, **carved**, and **allocated** files, and choosing the correct term (*extracted* vs *recovered*) accordingly
- Interpreting FAT12 structure from `fsstat`/`istat` and verifying file size arithmetically from sector extents
- Recovering the same file by **metadata-based, sector-based, and bulk** methods and proving consistency with MD5 and SHA-256
- Verifying evidence integrity at the end of the examination, not just the beginning
- Writing findings with appropriate caution — separating observation from inference

---

## ⚖️ Disclaimer

This project was completed as part of a supervised digital-forensics training course using an instructor-provided training image and an authorised lab environment. It is shared for portfolio/educational purposes to demonstrate forensic methodology. Sensitive content in the source data was redacted or not reproduced, and none of the techniques described should be applied to any device or data without proper legal authorisation.
