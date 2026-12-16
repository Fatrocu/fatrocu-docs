# Fatrocu documentation

[Read the guides](https://fatrocu.github.io/fatrocu-docs/) · [Run a synthetic trial](docs/getting-started.md) · [Review the accuracy limits](docs/benchmark-gate.md)

| [Desktop walkthrough](https://fatrocu.github.io/fatrocu-docs/desktop/#demo) | [CLI walkthrough](https://fatrocu.github.io/fatrocu-docs/cli/#demo) |
| --- | --- |
| [![Check a receipt and its tax rows](media/desktop.webp)](https://fatrocu.github.io/fatrocu-docs/desktop/#demo) | [![Inspect a conflicting document number](media/cli.webp)](https://fatrocu.github.io/fatrocu-docs/cli/#demo) |

The guides cover the unsigned 3.1.0-beta.2 Desktop and CLI builds. The [optional model server](docs/model-server.md) is separate. The examples and recorded application states use synthetic documents.

## Where to start

- [Windows and Linux setup](docs/getting-started.md)
- [Inbox, duplicate checks and OCR](docs/inbox.md)
- [Desktop review and VAT rows](docs/desktop-workflow.md)
- [CLI output, revisions and approval](docs/cli-automation.md)
- [Storage and backups](docs/privacy-and-data.md)
- [Troubleshooting](docs/troubleshooting.md)

## Contributing

Edit the Markdown guides under `docs/`. Keep their permalinks and link the implementation that supports each behavior. Use only synthetic data for media. Run `python3 scripts/check_docs.py`. The Pages build uses Just the Docs and publishes from `codex/publish-docs-wiki`. See [publication checks](docs/openwiki.md).
