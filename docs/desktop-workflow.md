---
title: Desktop review
nav_order: 3
permalink: /desktop/
---

# Review a receipt beside the original

## Demo

<div class="demo-flow">
  <video class="walkthrough" playsinline controls preload="none" poster="{{ '/media/desktop-poster.webp' | relative_url }}" aria-label="Synthetic coffee receipt reviewed in Fatrocu Desktop">
    <source src="{{ '/media/desktop.mp4' | relative_url }}" type="video/mp4">
    <track kind="captions" label="English" srclang="en" src="{{ '/media/desktop.vtt' | relative_url }}" default>
  </video>
  <div><strong>Desktop · 18 seconds</strong><p>Compare the receipt with the proposed date and total. Complete the seller details and VAT breakdown. Approve only after checking the original.</p><p>Animated walkthrough using the Linux beta and a synthetic document. The pointer and timing are illustrative.</p><a href="{{ '/getting-started/' | relative_url }}">Download the exercise →</a></div>
</div>

## 1. Choose the right taxpayer

Open **Settings / About → Taxpayer profiles**. Create the test profile in [First run](getting-started.md) and select it on **Upload**. Choose **OKC / Z report / UTTS**, then **Receipt**. Leave **Local OCR drafts** checked. This path uses the local image reader without contacting a model endpoint.

Choose **Watch local folder** to inspect a folder or **Choose documents** for a one-time import. The watcher looks at top-level files while the application runs. **Read text** shows temporary evidence. **Import** retains a copy and creates a draft. Check the profile and document type before importing each file.

## 2. Verify the coffee receipt

Open **receipt-0001.png → Review**. The original appears on the left. Compare it with each field on the right. Hover over an OCR line reference to see the text that produced a suggestion. Use **Verified** only for a matching value. Correct any other value manually.

| Field | Value in the synthetic example |
| --- | --- |
| Date | 2026-12-01 |
| Document number | 6515 |
| Seller legal name | FATROCU KAHVE |
| Seller VKN/TCKN | 0000000000 |
| Currency | TRY |
| Gross total | 2.695,00 |

A total VAT suggestion cannot tell you how many rates the receipt contains. Choose **Add tax row**. For this receipt, enter `KDV`, rate `10`, base `2450,00`, amount `245,00`. The base and tax add up to 2695,00.

**Save corrections** keeps the record in review. Reopen it to resume. **Save and approve this document** approves only the document on screen. An issue that blocks approval must be resolved first. If the source is ambiguous, leave the record in review.

## 3. Check the Z report

Return to **Upload**, switch to **Z report**, then import **z_report-0001-shadow.jpg**. The example shows SEPET 42, VKN 0000000000, date 2026-12-01, number 427 and total 6.786,24 TRY. Read the shadowed date directly. Enter the printed tax rows individually.

| Type | Rate | Base | Tax |
| --- | ---: | ---: | ---: |
| KDV | 1 | 1.505,18 | 15,05 |
| KDV | 10 | 1.168,90 | 116,89 |
| KDV | 20 | 3.316,85 | 663,37 |

The VAT total is 795,31. There are three rows. Adding the total as a fourth row would count the same tax twice. Verify the original before approving.

## 4. Export and correct

In **Approved**, select the two records and choose a new path outside Git. CSV gives one tax row per line in this exercise. XLSX separates documents and taxes. JSON omits internal OCR evidence. Confirm the two document numbers and four tax rows in your export. To fix an approved record, use **Back to review**, correct it and approve it again. Previous exports are separate files.

**Stop watching** ends the folder scan. It leaves saved records in place. See [retention and backups](privacy-and-data.md) for cleanup and [troubleshooting](troubleshooting.md) if the preview fails.

[Review UI](https://github.com/Fatrocu/Fatrocu/blob/3.1.0-beta.2/src/main.rs) · [Inbox](https://github.com/Fatrocu/Fatrocu/blob/3.1.0-beta.2/src/inbox.rs) · [Export implementation](https://github.com/Fatrocu/fatrocu-cli/blob/3.1.0-beta.2/src/export.rs)
