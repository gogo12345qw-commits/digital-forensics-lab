# Digital Forensics Lab — Investigation `RWQ-2026-014`

**Investigator:** Jihad Qanadilo  
**Case ID:** `RWQ-2026-014`  
**Focus:** Metadata Forensics, Binary File Carving, Archive Password Cracking, and Image Steganography  
**Tools:** `ExifTool`, `Binwalk`, `zip2john`, `John the Ripper`, `Forensically`, `Steghide`

---

## 1. Case Overview
An internal data exfiltration incident (`RWQ-2026-014`) was investigated after sensitive company information was suspected to have been smuggled out inside an image file. Using a layered digital forensics workflow, hidden archives, passphrases, and steganographic payloads were uncovered step by step to recover the leaked file (`leak.txt`).

<details>
<summary>📸 View Initial Evidence Preview</summary>

| Evidence Preview 1 | Evidence Preview 2 |
|---|---|
| ![Evidence 1](./screenshots/step_01.jpg) | ![Evidence 2](./screenshots/step_02.png) |

</details>

---

## 2. Step-by-Step Investigation & Outcome

### Step 1 — Metadata Inspection with `ExifTool`
- **Action:** Ran `exiftool` against the initial evidence image to inspect embedded metadata fields.
- **Finding:** Discovered an internal `Comment` field containing the passphrase rule for a hidden payload:
  ```text
  Comment: internal note: embed-pass pattern = facility's short English name (see archive) immediately followed by the 4-digit code on the tag in this photo, no spaces, no symbols
  ```
- **Outcome:** Established the exact password format needed later in the investigation.

<details>
<summary>📸 View Step 1 Screenshots (ExifTool Output)</summary>

| ExifTool Run (1/2) | ExifTool Run (2/2) |
|---|---|
| ![ExifTool 1](./screenshots/step_03.png) | ![ExifTool 2](./screenshots/step_04.png) |

| Metadata Evidence (3/4) | Metadata Comment (4/4) |
|---|---|
| ![ExifTool 3](./screenshots/step_05.jpg) | ![ExifTool 4](./screenshots/step_06.png) |

</details>

---

### Step 2 — Binary Carving with `Binwalk`
- **Action:** Scanned and extracted embedded binary signatures inside the image using `binwalk`.
- **Finding:** `Binwalk` detected and carved out a **password-protected ZIP archive** hidden inside the image.

| Binwalk Scan | Carved Encrypted ZIP |
|---|---|
| ![Binwalk 1](./screenshots/step_07.jpg) | ![Binwalk 2](./screenshots/step_08.png) |

---

### Step 3 — Hash Extraction & Password Cracking (`zip2john` + `John the Ripper`)
- **Action:** Extracted the ZIP password hash using `zip2john` and ran a dictionary attack with `john` against the provided wordlist.
- **Finding:** Successfully cracked the archive password: **`Riwaq2021`**.

| Hash Extraction (`zip2john`) | Password Cracked (`Riwaq2021`) |
|---|---|
| ![zip2john](./screenshots/step_09.jpg) | ![John the Ripper](./screenshots/step_10.png) |

---

### Step 4 — Archive Extraction & Hidden Folder Analysis
- **Action:** Extracted the carved ZIP archive using the recovered password `Riwaq2021`.
- **Finding:** Uncovered a hidden folder containing:
  1. An internal note identifying the facility's short English name: **`Riwaq`**.
  2. A second image suspected of containing a steganographic payload.

| Archive Extraction | Extracted Contents |
|---|---|
| ![Archive Extraction](./screenshots/step_11.jpg) | ![Extracted Contents](./screenshots/step_12.png) |

<details>
<summary>📸 View Hidden Folder, Internal Note & Second Evidence Image</summary>

| Hidden Folder | Internal Note (`Riwaq`) | Second Image |
|---|---|---|
| ![Hidden Folder](./screenshots/step_13.jpg) | ![Internal Note](./screenshots/step_14.jpg) | ![Second Image](./screenshots/step_15.png) |

</details>

---

### Step 5 — Visual Image Enhancement with `Forensically`
- **Action:** Loaded the second image into **Forensically** and enhanced detail on the fence tag referenced in the `ExifTool` comment.
- **Finding:** Read the 4-digit tag code: **`7741`**.
- **Outcome:** Combined the facility short name (`Riwaq`) with the tag code (`7741`) to reconstruct the final passphrase: **`Riwaq7741`**.

<p align="center">
  <img src="./screenshots/step_16.jpg" alt="Forensically enhancement revealing 4-digit code 7741" width="700" />
</p>

---

### Step 6 — Steganographic Payload Extraction (`Steghide`) & Verification
- **Action:** Ran `steghide extract` on the second image using passphrase **`Riwaq7741`** and verified the file hash.
- **Outcome:** Successfully extracted **`leak.txt`**, confirming the exfiltration of confidential company data (`FLAG{riwaq_corridor_breach_2026}`).

| Steghide Extraction (`Riwaq7741`) | Recovered `leak.txt` & Flag |
|---|---|
| ![Steghide Extraction](./screenshots/step_17.jpg) | ![Recovered Leak](./screenshots/step_18.jpg) |
