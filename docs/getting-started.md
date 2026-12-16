---
title: First run
nav_order: 2
permalink: /getting-started/
---

# Try four documents

The exercise uses a synthetic coffee receipt, a shadowed Z report, a creased receipt and a blurred photo. You should finish with two approved documents and two examples waiting for review.

[Download the sample Inbox](https://github.com/Fatrocu/Fatrocu/releases/download/3.1.0-beta.2/Fatrocu-Demo-Inbox.zip){: .btn .btn-primary }

## 1. Choose a workspace

Unpack the samples outside any Git checkout. The four images are in **Inbox**. Use a separate folder for exports. Back up an existing workspace before trying a new version. To isolate a trial, set the same `FATROCU_DATA_DIR` in every process that should share it.

## 2. Start the application

### Windows

Download the [Desktop OCR ZIP](https://github.com/Fatrocu/Fatrocu/releases/tag/3.1.0-beta.2) and its checksum. In PowerShell, from the downloads folder, run the following and compare the result with the SHA-256 file.

```powershell
Get-FileHash .\fatrocu-desktop-3.1.0-beta.2-windows-x86_64-unsigned.zip -Algorithm SHA256
```

Extract the entire archive to a new directory. From that directory run the launcher.

```powershell
$env:FATROCU_DATA_DIR = "$env:LOCALAPPDATA\FatrocuTrial"
.\Fatrocu.cmd
```

The launcher selects Turkish Tesseract and RapidOCR for this process. Launching the EXE directly skips that setup. Poppler is optional for this image-only trial.

### Linux

The [Linux Desktop archive](https://github.com/Fatrocu/Fatrocu/releases/tag/3.1.0-beta.2) was built on Ubuntu 24.04 x86_64. Use a graphical session with a Vulkan driver and a file portal. Check the downloaded archive next to its checksum, then launch from a new directory.

```sh
name=fatrocu-desktop-3.1.0-beta.2-linux-x86_64-unsigned
sha256sum -c "$name.tar.gz.sha256"
tar xzf "$name.tar.gz"
cd "$name"
export FATROCU_DATA_DIR="$HOME/.local/share/fatrocu-trial"
./fatrocu
```

Install Turkish Tesseract for images. On Ubuntu the packages are `tesseract-ocr` and `tesseract-ocr-tur`. Add `poppler-utils` for PDF rendering and `libxkbcommon-x11-0` for X11. [RapidOCR setup](inbox.md#second-pass-setup) is optional.

### NixOS

Build from sibling source checkouts. Keep the sample Inbox outside both repositories.

```sh
git clone --branch 3.1.0-beta.2 https://github.com/Fatrocu/Fatrocu.git
git clone https://github.com/Fatrocu/fatrocu-cli.git
git -C fatrocu-cli checkout "$(cat Fatrocu/core-revision.txt)"
cd Fatrocu
nix-shell --run 'cargo run --release --locked'
```

## 3. Run the trial

In **Settings / About → Taxpayer profiles** create a test profile called `Demo` with number `1234567890`. Pick that profile on **Upload**, choose the ÖKC template and keep **Local OCR drafts** enabled. Choose **Watch local folder** and select the extracted Inbox.

| Sample | Choose | What to check |
| --- | --- | --- |
| receipt-0001.png | Receipt | Compare number 6515 and total 2.695,00 TRY. Add one printed tax row. |
| z_report-0001-shadow.jpg | Z report | Check the date manually and compare the three printed VAT rates. |
| market-0001-creased.jpg | Receipt | Look for competing readings. Leave the draft in review. |
| market-0001-blur.jpg | Receipt | Look for a quality warning. Leave the draft in review and request a clearer photo. |

Choose **Import** on each row after setting its type. Follow the [Desktop walkthrough](desktop-workflow.md) for field values and approval. For a scriptable trial, follow the [CLI walkthrough](cli-automation.md).

**Expected result** — select just the first two approved records and export to a new CSV. You should see one row from receipt 6515 and three from Z report 427. Different OCR versions can produce different readings. Compare the originals before approving.

[Windows launcher source](https://github.com/Fatrocu/Fatrocu/blob/3.1.0-beta.2/scripts/ocr-pilot.py) · [Nix development shell](https://github.com/Fatrocu/Fatrocu/blob/3.1.0-beta.2/shell.nix)
