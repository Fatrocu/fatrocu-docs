---
title: CLI and automation
nav_order: 4
permalink: /cli/
---

# Inspect OCR results from the terminal

## Demo

<div class="demo-flow">
  <video class="walkthrough" playsinline controls preload="none" poster="{{ '/media/cli-poster.webp' | relative_url }}" aria-label="Two readings of one synthetic receipt number">
    <source src="{{ '/media/cli.mp4' | relative_url }}" type="video/mp4">
    <track kind="captions" label="English" srclang="en" src="{{ '/media/cli.vtt' | relative_url }}" default>
  </video>
  <div><strong>CLI · 18 seconds</strong><p>Tesseract found 44 on line 9. RapidOCR read 4844. The conflict is returned in JSON and the document number stays empty in the draft.</p><p>Animated terminal using actual beta output from the creased synthetic receipt. The file was renamed fis.jpg.</p><a href="{{ '/inbox/#second-pass-setup' | relative_url }}">Configure RapidOCR →</a></div>
</div>

## Preview without storing a record

Extract the [CLI preview](https://github.com/Fatrocu/fatrocu-cli/releases/tag/3.1.0-beta.2) and check its SHA-256 file. On Linux run `chmod +x fatrocu-cli` if needed. Put the executable on PATH and [install the local engines](inbox.md#second-pass-setup). Run the examples from the parent of the [sample Inbox](getting-started.md), outside Git. They use a POSIX shell and jq for selecting JSON fields.

```sh
fatrocu-cli --version
fatrocu-cli ocr Inbox/market-0001-creased.jpg | jq '.conflicts[0]'
```

The example run returned this object. Engine versions and image transformations can change the result.

```json
{
  "field": "document_number",
  "first": "44",
  "second": "4844",
  "line": 9
}
```

Run without the pipe to see all fields. Inspect `second_pass`, `regions`, `candidates` and `conflicts`. The preview requires no taxpayer profile. Its output can contain sensitive document text, so keep logs private.

## Create a draft

Use an empty trial directory. Keep the same shell open for the example. A repeated profile creation or repeated import may be rejected.

```sh
export FATROCU_DATA_DIR="$PWD/trial-data"
profile=$(fatrocu-cli profile add --name Demo --tax-id 1234567890 | jq -er .id)
fatrocu-cli inbox --profile "$profile" ./Inbox
fatrocu-cli process --ocr --kind receipt --profile "$profile" Inbox/receipt-0001.png > draft.json
id=$(jq -er '.[0].document.id' draft.json)
fatrocu-cli show "$id"
```

The Inbox command scans once. For a daily closing report use `--kind z-report`. Local OCR accepts a single-page PDF or an image. For a multi-page PDF use `ocr file.pdf --page 2` to inspect one page.

## Correct the sample

Compare the original coffee receipt with the [Desktop example](desktop-workflow.md). If the sample matches, save its single printed tax row in `vat.json`.

```json
[
  {
    "tax_type": {"value": "KDV"},
    "rate": {"value": "10"},
    "base": {"value": "2450,00"},
    "amount": {"value": "245,00"}
  }
]
```

The following edit assumes a newly created draft at revision 1.

```sh
fatrocu-cli review "$id" --revision 1 --taxes vat.json \
  --set date=2026-12-01 --set document_number=6515 \
  --set seller_name="FATROCU KAHVE" --set seller_tax_id=0000000000 \
  --set currency=TRY --set gross_total=2695,00
fatrocu-cli show "$id"
```

## Approve one reviewed record

Check the new revision and all issues. The commands below apply only after a person has reviewed this example at revision 2. Keep approval out of unattended batch scripts.

```sh
fatrocu-cli approve "$id" --revision 2
fatrocu-cli export --id "$id" --format csv --output receipt.csv
```

Expect one CSV row with number 6515 and VAT 245,00. For corrections, `reopen` requires the current revision. If an edit is stale, reload the record and compare changes before retrying. Export refuses a selection that contains unapproved records.

[Command definitions](https://github.com/Fatrocu/fatrocu-cli/blob/3.1.0-beta.2/src/main.rs) · [Storage and revisions](https://github.com/Fatrocu/fatrocu-cli/blob/3.1.0-beta.2/src/storage.rs) · [Schema and review rules](schema-review.md)
