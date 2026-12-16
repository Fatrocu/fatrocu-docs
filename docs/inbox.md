---
title: Inbox and local OCR
nav_order: 2.3
permalink: /inbox/
---

# Decide which documents need attention

Choose a taxpayer before scanning. Use a folder outside Git and separate each taxpayer’s documents. [Desktop](desktop-workflow.md) can keep watching while it is open. The [CLI](cli-automation.md) scans once per command.

## Read the evidence

| Signal | What it means | Next action |
| --- | --- | --- |
| Exact copy | Same file bytes | Check the earlier record before importing. |
| Visually similar | Thumbnails look alike | Compare the originals. Two similar receipts can be distinct. |
| Low image score | A blur, lighting or framing check needs attention | Retake the photo or enter values manually. |
| Two different readings | The first and second engines disagree | Check the source line. The draft leaves that field empty. |
| No usable reading | Evidence is missing or does not pass the checks | Request a clearer original. |

A previous sighting does not establish that a document was approved, exported or posted. Re-importing identical bytes into the same profile is blocked once the original is retained. For a different capture, check the receipt number, date and total.

## What happens during a read?

1. **Inspect the image.** Fatrocu estimates quality and straightens tilted text. An uneven-lighting check can select adaptive thresholding. A score below 85 leaves fields blank in the draft. The preview can still contain mistakes.
2. **Read the page.** Tesseract uses Turkish language data. PDFs with a text layer can use their embedded text. Local OCR drafts accept single-page documents.
3. **Revisit uncertain regions.** When configured, the local helper uses line geometry and word confidence to select candidates. RapidOCR reads those crops. A new value must pass format checks and a score threshold. Two different readings trigger review.
4. **Compare the source.** Check printed dates and totals. Verify the tax rows individually even when the VAT total looks correct. A quality score of 100 does not establish field accuracy.

## Second pass setup

**Windows Desktop** ships with the runtime. Start the application using `Fatrocu.cmd`. To run its bundled CLI from PowerShell, open the extracted directory and set these variables for the current shell.

```powershell
$env:PATH = "$PWD\tesseract;$env:PATH"
$env:TESSDATA_PREFIX = "$PWD\tesseract\tessdata"
$env:FATROCU_RAPID_DIR = "$PWD\rapid"
.\fatrocu-cli.exe ocr C:\Trial\Inbox\market-0001-creased.jpg
```

**Linux** and standalone CLI packages require a separate runtime. First confirm that `tesseract --list-langs` includes `tur`. The example below targets a conventional x86_64 Linux Python 3.12 installation with venv support. It downloads dependencies and the Latin model during setup. None of the commands upload a document.

```sh
export FATROCU_RAPID_DIR="$HOME/.local/share/fatrocu-rapid"
mkdir -p "$FATROCU_RAPID_DIR"
python3.12 -m venv "$FATROCU_RAPID_DIR/python"
"$FATROCU_RAPID_DIR/python/bin/python" -m pip install \
  rapidocr-onnxruntime==1.4.4 onnxruntime==1.23.2 \
  opencv-python==4.12.0.88 numpy==2.2.6
(
  set -e
  cd "$FATROCU_RAPID_DIR"
  curl -fL https://www.modelscope.cn/models/RapidAI/RapidOCR/resolve/v3.10.0/onnx/PP-OCRv4/rec/latin_PP-OCRv3_rec_mobile.onnx -o latin.onnx
  echo 'e9d7a33667e8aaa702862975186adf2012e3f390cc0f9422865957125f8071cf  latin.onnx' | sha256sum -c -
)
```

Start Fatrocu from the same shell. The path must be absolute. On Windows the runtime expects `python/python.exe` under the configured directory. On Linux it expects `python/bin/python`. Both read `latin.onnx` from the configured directory. On NixOS use the [Nix shell](getting-started.md#nixos) for the application libraries. Python wheels may require additional native libraries.

## Interpret the JSON

| `second_pass` | Result |
| --- | --- |
| `not_configured` | The runtime directory is unset. Only first-pass evidence is available. |
| `not_needed` | The selection step chose no regions. |
| `rapidocr` | The helper read at least one region. Inspect conflicts before approving. |
| `failed` | Check the model checksum, executable path and Python packages. First-pass readings can still appear. |

In the [four-file trial](getting-started.md) the blurred market receipt produced a plausible but wrong total. The score of 59 kept it out of the editable fields. This is why the original matters.

[Folder indexing](https://github.com/Fatrocu/fatrocu-cli/blob/3.1.0-beta.2/src/inbox.rs) · [Draft policy](https://github.com/Fatrocu/fatrocu-cli/blob/3.1.0-beta.2/src/ocr.rs) · [Region selection](https://github.com/Fatrocu/fatrocu-cli/blob/3.1.0-beta.2/src/rapid.py) · [Second-pass rules](https://github.com/Fatrocu/fatrocu-cli/blob/3.1.0-beta.2/src/second_pass.rs)
