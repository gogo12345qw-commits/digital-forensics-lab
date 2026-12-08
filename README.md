# Digital Forensics Lab — Investigation RWQ-2026-014

**Investigator:** Jihad Qanadilo  
**Case ID:** `RWQ-2026-014`  
**Focus:** Metadata extraction, binary carving, archive password cracking, and image steganography analysis.

---

## 🛠️ Tools Used
- **ExifTool** — Image metadata & embedded comment inspection
- **Binwalk** — Binary signature scanning and embedded archive extraction
- **zip2john & John the Ripper** — ZIP hash extraction and wordlist password cracking
- **Forensically** — Visual image forensics & detail enhancement
- **Steghide** — Steganographic payload extraction

---

## 🔍 Investigation Workflow & Findings

1. **Metadata Analysis (`ExifTool`):**
   - Inspected the initial image evidence and uncovered an internal comment describing the passphrase pattern:
     `facility's short English name + 4-digit code on the tag in the photo (no spaces, no symbols)`.
2. **Embedded File Carving (`Binwalk`):**
   - Extracted a password-protected ZIP archive hidden inside the evidence file.
3. **Archive Cracking (`zip2john` + `John the Ripper`):**
   - Extracted the ZIP hash and cracked the archive password using the provided wordlist: `Riwaq2021`.
   - Recovered a hidden folder containing an internal note and a second image.
4. **Steganography Extraction (`Forensically` + `Steghide`):**
   - Used **Forensically** to inspect the fence tag in the image and identified the 4-digit code: `7741`.
   - Combined the facility short name (`Riwaq`) with `7741` to form the passphrase `Riwaq7741`.
   - Extracted `leak.txt` via **Steghide**, confirming exfiltrated confidential data (`FLAG{riwaq_corridor_breach_2026}`).

---

## 📸 Evidence & Analysis Screenshots
All 33 investigation screenshots are stored in [`./screenshots/`](./screenshots/).

![Forensics Screenshot 3](./screenshots/screenshot_03.png)
![Forensics Screenshot 4](./screenshots/screenshot_04.png)
![Forensics Screenshot 6](./screenshots/screenshot_06.png)
