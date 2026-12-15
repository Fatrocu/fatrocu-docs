---
title: Inbox and local OCR
nav_order: 2.3
permalink: /inbox/
---

# Inspect a folder with Inbox

> **Development preview** · Inbox and local OCR are available in the [CLI source](https://github.com/Fatrocu/fatrocu-cli/tree/codex/inbox-quality) and [Windows desktop source](https://github.com/Fatrocu/Fatrocu/tree/codex/inbox-quality). The 3.1.0-beta.1 downloads predate this feature.

## Try a synthetic document

Generate the [small Sahtekar batch](sahtekar.md) first. Keep it outside Git. In a directory alongside Sahtekar and office-demo, use a current stable Rust toolchain.

```sh
git clone --branch codex/inbox-quality https://github.com/Fatrocu/fatrocu-cli.git
cd fatrocu-cli
cargo build --locked --bin fatrocu-cli
cargo run --locked --bin fatrocu-cli -- ocr ../office-demo/inbox/receipt-0001.png
```

For image OCR, install Tesseract with Turkish language data. Run `tesseract --list-langs` and look for `tur`. For scanned PDFs also install Poppler and put `pdftoppm` on PATH. Each command reads one page. Use `--page 2` for the second PDF page. Files must be regular files up to 64 MiB and PDFs can have at most 50 pages.

**Read the method field.** A result of `pdf_text` comes from the PDF's embedded text. If the selected page contains no alphanumeric text, Fatrocu renders it and uses `tesseract_tur`. For mixed pages, compare the visible document with the result. A text layer can be incomplete.

## Watch a folder on Windows

1. On Upload, select the correct taxpayer. Use a separate test profile for fictional documents.
2. Choose **Watch local folder** and select the inbox directory. The desktop checks the top level every five seconds while running. A change in names, sizes or modification times triggers another scan.
3. Choose **Read text** for a local preview. Check the date, number, tax lines and total against the original. The preview does not populate accounting fields.
4. Import only a document supported by the selected template. Use **Stop watching** to disconnect the folder.

## Understand the labels

| Label | What it means |
| --- | --- |
| Seen | The same file hash was scanned previously under this taxpayer. Posting status is unknown. |
| Exact copy | Another file in this folder has identical bytes. Both remain visible. |
| Possibly similar | Two images look close after resizing. Check them individually, especially small changes to numbers. |
| Below 85 | Inspect the crop, glare, lighting or focus. You can still read and import the file. |

[Capture](capture.md) uses an 85-point shutter threshold. Inbox adapts its image measurements to existing files, including full-page scans. Even a 100-point image can produce incorrect text.

## Check the entire batch

The CLI scans once. Run these commands with an existing synthetic profile ID in place of PROFILE_ID. Keep the scan output outside Git. It includes private paths and hashes.

```sh
cargo run --locked --bin fatrocu-cli -- profile list
cargo run --locked --bin fatrocu-cli -- inbox --profile PROFILE_ID ../office-demo/inbox > ../scan.json
python ../Sahtekar/check_inbox.py ../office-demo/labels.json ../scan.json
```

The audit checks file identities and duplicate suggestions. It does not grade accounting accuracy. Inbox stores scan history per taxpayer. The standalone OCR command prints text locally without updating those records. Keep its output private.

[Quality checks](https://github.com/Fatrocu/fatrocu-cli/blob/51a04be9c043ceb1e09e9833858ce90399f69c2e/src/quality.rs) · [Text reader](https://github.com/Fatrocu/fatrocu-cli/blob/51a04be9c043ceb1e09e9833858ce90399f69c2e/src/ocr.rs) · [Windows UI](https://github.com/Fatrocu/Fatrocu/blob/4cb4ce57c6b4e2bcf0595c2d58b7ab6820dd42ab/src/inbox.rs)
