---
title: Accuracy and limits
nav_order: 10
permalink: /benchmark/
---

# What the OCR trial measured

The trial used **180 synthetic images** generated with [Sahtekar](sahtekar.md). We counted exact matches on the date, document number, applicable total and total VAT when present. The denominator includes missing values.

| Set | Targets | First pass correct | With second pass correct |
| --- | ---: | ---: | ---: |
| Development, seeds 42 and 771 | 402 | 309 | 387 |
| Additional dates, seed 20261216 | 201 | 144 | 186 |
| Combined | 603 | 453 (75.1%) | 573 (95.0%) |

The additional set reused the same 20 layouts. Each document had a clean, tilted and creased view. The views are correlated. These numbers describe field suggestions on those fixtures only. They do not measure real customer accuracy, complete accounting records or successful posting.

## Where the improvement came from

The second pass read 180 regions in 116 images. It filled 120 gaps. Eight disagreements were held for a reviewer, and 22 other targets remained blank. All measured fields matched in 155 images, up from 86. Seller details and itemized taxes still require separate review.

An additional 80 stress images were excluded from the table. One blurred preview showed 1.676,55 TRY instead of 1.876,55 TRY. The low-quality warning left the draft empty. Never approve a record from an image score alone.

## Run one comparison

With a sibling Sahtekar checkout, its dependencies and fonts, Turkish Tesseract and the [local runtime](inbox.md#second-pass-setup), run the following in the CLI source checkout.

```sh
cargo build --release --locked --bin fatrocu-cli
python3 scripts/benchmark-ocr.py target/release/fatrocu-cli --seed 42 --workers 2
```

This command generates a single batch. It checks that the selected regions were read and flags a drop in correct suggestions or an increase in wrong values. It does not reproduce the full multi-seed experiment by itself.

## Private validation

The independent real-document benchmark is **pending**. Keep all customer inputs and labels out of source control. The beta makes no real-data accuracy claim.

[Comparison script](https://github.com/Fatrocu/fatrocu-cli/blob/3.1.0-beta.2/scripts/benchmark-ocr.py) · [Private benchmark specification](https://github.com/Fatrocu/fatrocu-cli/blob/3.1.0-beta.2/docs/benchmark.md)
