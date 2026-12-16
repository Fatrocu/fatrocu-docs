---
title: Home
nav_order: 1
permalink: /
---

<div class="eyebrow">Fatrocu &nbsp; / &nbsp; 3.1.0-beta.2</div>

# From receipt to reviewed export

Read a Turkish receipt locally, compare the figures with the original, then decide what belongs in the export.
{: .intro }

[Run the four-file trial](docs/getting-started.md){: .btn .btn-primary }
[Understand local OCR](docs/inbox.md){: .btn }

<div class="routes">
  <a href="{{ '/desktop/#demo' | relative_url }}"><img src="{{ '/media/desktop.webp' | relative_url }}" width="1080" height="528" alt="Watch the Desktop receipt review demonstration"><strong>Desktop →</strong><span>Check a coffee receipt, add a tax row and approve the record.</span></a>
  <a href="{{ '/cli/#demo' | relative_url }}"><img src="{{ '/media/cli.webp' | relative_url }}" width="1080" height="528" alt="Watch a CLI demonstration of two conflicting readings"><strong>CLI →</strong><span>See why two readings of the same receipt number require a decision.</span></a>
</div>

## Download the preview

| Tool | Windows x86_64 | Linux x86_64 |
| --- | --- | --- |
| Desktop | [ZIP with local OCR](https://github.com/Fatrocu/Fatrocu/releases/download/3.1.0-beta.2/fatrocu-desktop-3.1.0-beta.2-windows-x86_64-unsigned.zip) | [Ubuntu 24.04 build](https://github.com/Fatrocu/Fatrocu/releases/download/3.1.0-beta.2/fatrocu-desktop-3.1.0-beta.2-linux-x86_64-unsigned.tar.gz) |
| CLI | [Windows ZIP](https://github.com/Fatrocu/fatrocu-cli/releases/download/3.1.0-beta.2/fatrocu-cli-3.1.0-beta.2-windows-x86_64-unsigned.zip) | [Linux ZIP](https://github.com/Fatrocu/fatrocu-cli/releases/download/3.1.0-beta.2/fatrocu-cli-3.1.0-beta.2-linux-x86_64-unsigned.zip) |

These previews are unsigned. Check each archive against the SHA-256 file on its [Desktop](https://github.com/Fatrocu/Fatrocu/releases/tag/3.1.0-beta.2) or [CLI](https://github.com/Fatrocu/fatrocu-cli/releases/tag/3.1.0-beta.2) release page. Only the Windows Desktop ZIP includes both OCR engines.

## What do you need to do?

- **Collect** — [Photograph a document](docs/capture.md) or [generate a synthetic batch](docs/sahtekar.md). Transfer photos to your Inbox folder yourself.
- **Review** — [Inspect the folder](docs/inbox.md), [compare the source](docs/desktop-workflow.md) and [resolve field and tax issues](docs/schema-review.md).
- **Automate** — [Preview a file as JSON](docs/cli-automation.md) or [configure a separate model endpoint](docs/model-server.md). Local OCR works without a model server.
- **Maintain** — [Protect stored data](docs/privacy-and-data.md), [manage upgrades](docs/updates.md) and [troubleshoot a failed import](docs/troubleshooting.md).

The [accuracy report](docs/benchmark-gate.md) describes synthetic tests. Real customer accuracy is unverified. Fatrocu does not submit records to GİB or Zirve.
