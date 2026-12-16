---
title: Synthetic documents
nav_order: 2.2
permalink: /sahtekar/
---

# Test with fictional documents

[Sahtekar](https://github.com/Fatrocu/Sahtekar) generates 20 types of Turkish office documents. Use them to test a workflow without collecting client data.

| Family | Examples |
| --- | --- |
| Counter | Café and market receipts, fuel slips, Z reports and card slips |
| Commercial | Invoices, e-Archive, e-Invoice and delivery notes |
| Subscriptions | Mobile, internet, electricity, gas and water bills |
| Finance | Bank statements, transfers, collections, professional receipts, expense slips and payroll |

## Generate a small batch

Use Python 3.10 or later and the regular and bold DejaVu Sans and DejaVu Sans Mono fonts. If fontconfig is unavailable, point the SAHTEKAR_FONTS environment variable to the directory containing the four TTF files. Use a virtual environment.

```sh
git clone https://github.com/Fatrocu/Sahtekar.git
cd Sahtekar
python -m pip install -r requirements.txt
python sahtekar.py --out ../office-demo --kinds receipt z_report mobile --photos clean copy compressed retake blur crop
```

Choose a fresh directory outside Git. Open **office-demo/inbox** in the [Inbox preview](inbox.md). Keep **labels.json** outside the input folder. It groups the files by original and stores monetary amounts in kuruş. A field on the original can be missing from a cropped photo.

## Reproduce the full example

```sh
python sahtekar.py --seed 42 --out ../office-full --photos clean copy compressed retake shadow creased blur crop
```

This produces 182 input files, including 20 exact copies and 20 re-encoded JPEGs. Each type has a PDF. Two electronic formats also have simplified XML. Generating a document does not imply that the accounting software has an extraction template for it.

These are fictional software fixtures. Never submit them as financial records. Test scores on generated images do not establish real-world accuracy.

[Generator](https://github.com/Fatrocu/Sahtekar/blob/65380b89ccd96412e8094a5d306165f92a9ea410/sahtekar.py) · [Audit script](https://github.com/Fatrocu/Sahtekar/blob/65380b89ccd96412e8094a5d306165f92a9ea410/check_inbox.py)
