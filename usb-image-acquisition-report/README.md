# Forensic USB Image Acquisition & Hash Verification (FTK Imager)

A documented physical acquisition of a training USB flash drive using **Exterro FTK Imager 8.3.1.6**, with source-to-image hash verification, independent content validation in **Autopsy**, and a follow-up investigation when a later SHA-256 comparison **did not match**. The report records the mismatch honestly, narrows down where it occurred, and states what the evidence can and cannot prove.

> 🎓 **Context:** WADF202 Computer and Digital Forensics practical (lab ID `CIP-B102-Lab4`, evidence `EV-001`, 12 December 2026). Performed on a personal, instructor-approved test USB. No third-party, organisational or production device was used.

---

## 🎯 Summary of Results

| Check | Result |
|---|---|
| Source identified before imaging (Windows Disk 2, USB bus, not boot/system) | ✅ Confirmed |
| Acquisition: whole physical device, single-segment Raw (dd) image, 8,053,063,680 bytes | ✅ Completed |
| FTK verification at acquisition: MD5 and SHA-1, source vs image | ✅ Match, no bad blocks |
| Expected evidence file present inside the image (FTK Imager and Autopsy) | ✅ Confirmed |
| Saved image re-hashed later (MD5) against the acquisition record | ✅ Match |
| Physical USB re-hashed later (MD5 in FTK, SHA-256 via read-only script) | ⚠️ **Differs from acquisition record** |

**Key finding:** the saved image is intact and matches its acquisition record, while the *physical USB* no longer produces the hashes recorded at acquisition. The report treats this as a post-acquisition change to the source, and notes that the hashes alone cannot show which sectors changed or why.

## 🧰 Tools & Environment

| Component | Detail |
|---|---|
| Imaging | Exterro FTK Imager 8.3.1.6 (Windows 11 Home) |
| Independent validation | Autopsy 4.23.1 |
| Verification | FTK Imager (MD5, SHA-1), PowerShell `Get-FileHash` (MD5, SHA-256), read-only Python script (SHA-256 of the physical device) |
| Source device | "VendorCo ProductCode" USB, Windows Disk 2, volume `ESD-USB (A:)`, FAT32 |
| Capacity | 8,053,063,680 bytes (7.5 GiB) = 15,728,640 sectors × 512 bytes |
| Acquisition interval | 12 Dec 2026, 02:28:29–02:35:07 (UTC−03:00) |
| Output | `USB_image.001` plus FTK acquisition report `USB_image.001.txt` (2,447 bytes), saved to the computer's `C:` drive, not the source USB |

## 🗂️ Repository Structure

```
usb-image-acquisition-report/
├── README.md
└── screenshots/
    ├── 01-ftk-image-destination-dialog-before-final-path.png
    ├── 02-powershell-usb-disk-identification.png
    ├── ...
    └── 16-ftk-reverify-physicaldrive2-md5-mismatch.png
```

Screenshots are numbered in the order the work was performed. The disk image itself is not included.

---

## 🧪 Part A — Preparing the Evidence USB

A folder `CIP-B102-Lab4-Evidence` was created on the USB containing the required identification text file, plus an optional PDF and image file so the image would hold more than one file type for validation. The text file records the examiner's name, date and a statement that the USB was prepared for a controlled forensic acquisition lab.

![Source USB — evidence folder and text file](screenshots/11-source-usb-evidence-folder-and-text-file.png)

> The text file's last-modified time (02:06) is recorded, but the exact time preparation finished was not, and the report says so.

## 🔎 Part B — Identifying the Source Before Imaging

The most dangerous mistake with low-level imaging is selecting the wrong device. Instead of trusting the drive letter, the volume was mapped to its physical disk in PowerShell:

```powershell
Get-Partition -DriveLetter A | Get-Disk | Select-Object Number, FriendlyName, BusType, Size, IsBoot, IsSystem | Format-List
```

The result showed **Disk 2, bus type USB, 8,053,063,680 bytes, `IsBoot: False`, `IsSystem: False`**, which ruled out the computer's own disks.

![PowerShell mapping of A: to physical Disk 2](screenshots/02-powershell-usb-disk-identification.png)

## 💽 Part C — Acquisition with FTK Imager

The physical device (`\\.\PHYSICALDRIVE2`) was selected under *Create Disk Image*, recorded as evidence `EV-001`, and **"Verify images after they are created"** was enabled. Raw (dd) format with fragment size 0 produced a single segment.

The destination dialog is shown below before the final path was entered. The USB's own folder is visible in the browser, which is exactly why the destination was then pointed at `C:` so the image would not be written to the source device.

![FTK destination dialog before the final path was entered](screenshots/01-ftk-image-destination-dialog-before-final-path.png)
![FTK evidence identification, verification enabled](screenshots/03-ftk-create-image-physicaldrive2-evidence-info.png)
![FTK creating the image on the C: drive](screenshots/04-ftk-creating-image-progress.png)

## 🧮 Acquisition Summary & Source Measurements

The FTK image summary records the case information, tool version and physical source geometry. The sector count cross-checks arithmetically:

> 15,728,640 sectors × 512 bytes = **8,053,063,680 bytes**, equal to the length of `USB_image.001` listed in PowerShell.

![FTK image summary — case and tool version](screenshots/05-ftk-image-summary-case-and-tool-version.png)
![FTK image summary — geometry and source hashes](screenshots/06-ftk-image-summary-drive-geometry-and-hashes.png)
![PowerShell listing — single image segment and FTK report](screenshots/09-powershell-image-segment-and-report-listing.png)

## ✅ Part D — Hash Verification at Acquisition

FTK hashed the source during acquisition, then verified the saved image against those values. Both algorithms matched and no bad blocks were found.

| Algorithm | Source and image at acquisition | Result |
|---|---|---|
| MD5 | `3c80feb632b9be699efa8e97539cebfc` | Match |
| SHA-1 | `8ce6935d93dac9482f776ca0e2e9ed0878b29277` | Match |

![FTK acquisition and verification timestamps](screenshots/07-ftk-image-summary-acquisition-and-verification-results.png)
![FTK Drive/Image Verify Results — MD5 and SHA-1 match](screenshots/08-ftk-drive-image-verify-md5-sha1-match.png)

## 📂 Part E — Validating the Image Contents

`USB_image.001` was opened in FTK Imager, which showed the FAT32 partition, the `CIP-B102-Lab4-Evidence` folder, and a readable preview of the expected text file. The same image was then opened independently in Autopsy, which listed the same folder and extracted the same text.

![FTK Imager — evidence file previewed inside the image](screenshots/10-ftk-image-contents-evidence-file-preview.png)
![Autopsy — independent validation of the image](screenshots/12-autopsy-image-validation-evidence-folder.png)

---

## ⚠️ The SHA-256 Mismatch — Investigation

Acquisition-time verification used MD5 and SHA-1 only. A later SHA-256 comparison was added using two independent methods, and it **did not match**:

| SHA-256 input | Digest |
|---|---|
| Saved image (PowerShell `Get-FileHash`) | `d748486120819de23e4fab5963e1f0fdddbd516cec4832016646c61a97c27e4f` |
| Physical USB (read-only Python) | `6a9a891c19119f5f87cd0899ff39f84d3303d5860588a6af1146e84a30ff57ac` |
| Comparison | ❌ Mismatch |

![PowerShell SHA-256 of the saved image](screenshots/13-powershell-sha256-saved-image.png)

For the physical device, the script first verified the disk number, bus type, model and size, so the hash could not be run against the wrong disk, then opened the device **read-only** and hashed all 8,053,063,680 bytes:

```powershell
$usbDisk = Get-Partition -DriveLetter A -ErrorAction Stop | Get-Disk -ErrorAction Stop
if ($usbDisk.Number -ne 2 -or $usbDisk.BusType -ne 'USB' -or
    $usbDisk.FriendlyName -ne 'VendorCo ProductCode' -or
    $usbDisk.Size -ne 8053063680) {
    throw 'The device does not match the recorded source USB.'
}
```
```python
import hashlib
device = r"\\.\PhysicalDrive2"
size = 8053063680
remaining = size
digest = hashlib.sha256()
with open(device, "rb", buffering=0) as source:
    while remaining > 0:
        block = source.read(min(4 * 1024 * 1024, remaining))
        if not block:
            raise OSError("The device ended before all expected bytes were read.")
        digest.update(block)
        remaining -= len(block)
print(f"Source: {device}")
print(f"Bytes read: {size:,}")
print(f"SHA-256: {digest.hexdigest()}")
```

![Read-only SHA-256 of all bytes of PhysicalDrive2](screenshots/14-python-readonly-sha256-physical-usb.png)

### Narrowing down *where* the change occurred

Two follow-up MD5 checks located the discrepancy:

| MD5 check | Value | Result |
|---|---|---|
| Acquisition baseline (FTK) | `3c80feb632b9be699efa8e97539cebfc` | — |
| **Saved image**, re-hashed | `3c80feb632b9be699efa8e97539cebfc` | ✅ Match |
| **Physical USB**, re-verified in FTK | `9f207f6d65c0cc8c600a0ad314006115` | ❌ Mismatch |

![Saved image MD5 matches the acquisition record](screenshots/15-powershell-md5-image-matches-acquisition.png)
![FTK re-verification of the physical USB — different MD5, no bad sectors](screenshots/16-ftk-reverify-physicaldrive2-md5-mismatch.png)

**Conclusion:** the saved image is unchanged since acquisition, while the physical USB's bytes now differ from what FTK read at acquisition. FTK reported **no bad sectors**, so this does not look like a failing device. The hashes do **not** identify which sectors changed or what caused it.

**Possible causes (unconfirmed):** the USB was mounted read/write as `A:` after acquisition, so Windows could have updated FAT32 metadata, or a file edit or other write to the volume could have changed the whole-device hash. A file can remain readable even when bytes elsewhere on the device change.

> A second acquisition is not documented in this report, so the mismatch is reported as an open, explained limitation rather than resolved.

## 🔁 What I Would Do Differently

These are lessons drawn from the result, not findings from the evidence:

- **Use a hardware write blocker**, or at minimum mount the source read-only. Windows had the volume mounted read/write as `A:`, which is the most likely route for a change.
- **Compute SHA-256 at acquisition time** (alongside MD5/SHA-1), so every later comparison has a baseline from the same moment.
- **Stop interacting with the source after acquisition.** Browse the image, not the original device.
- **Re-acquire and re-hash** when a mismatch appears, and keep both images so the difference can be compared sector by sector.
- **Standardise time zones.** The evidence file shows a last-modified time of 02:06 in FTK Imager and File Explorer, but 03:06 in Autopsy. This is consistent with FAT's zone-less local timestamps being interpreted under different time-zone settings, so record the zone for each tool.

---

## 📋 Lab Requirement Checklist

| Requirement | Status | Evidence |
|---|---|---|
| A — Prepare USB evidence | ✅ | Screenshots 11 |
| B — Document evidence before acquisition | ✅ | Screenshots 02, 03, 05, 06 (preparation time noted as partly unrecorded) |
| C — Acquire image (FTK Imager, Raw/dd, saved off the source USB, verification enabled) | ✅ | Screenshots 01, 03, 04, 07, 09 |
| D — Compare MD5 and SHA-256 of source and image | ✅ Completed, mismatch documented | Screenshots 07, 08, 13–16 |
| E — Validate that the expected file is in the image | ✅ | Screenshots 10, 12 |

## 💡 Key Skills Demonstrated

- Safely identifying a physical evidence device by disk number, bus type, model and size before touching a low-level imaging tool
- Performing a whole-device Raw/dd acquisition with FTK Imager and post-acquisition verification
- Validating an acquisition with **multiple independent methods**: FTK, PowerShell, a custom read-only Python hasher, and Autopsy
- Cross-checking evidence arithmetically (sector count × sector size = image length)
- Handling an **unexpected result honestly**: isolating the discrepancy to the source device rather than the image, without over-claiming a cause
- Distinguishing what hashes prove (that bytes differ) from what they cannot (which bytes, or why)
- Recommending concrete process improvements: write blocking, baseline SHA-256, re-acquisition

---

## ⚖️ Disclaimer

This project was completed as part of a supervised digital-forensics training course using a personal, instructor-approved test USB. It is shared for portfolio/educational purposes to demonstrate forensic acquisition and verification methodology. Imaging tools can overwrite data if pointed at the wrong device, so never run them against a device you do not own or lack authorisation to examine.
