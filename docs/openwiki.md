---
title: Maintaining the docs
nav_order: 11
permalink: /publication/
---

# Maintaining the documentation

The [public documentation](https://fatrocu.github.io/fatrocu-docs/) is served from the root of `codex/publish-docs-wiki` using GitHub Pages and Just the Docs. Keep navigation order and permalinks stable. Reference the release tag when describing a published feature.

1. Test the instructions with synthetic files in an isolated workspace.
2. Run `python3 scripts/check_docs.py` from the repository root.
3. Check the Jekyll build and the Pages deployment. These are separate jobs.
4. Verify the public permalinks, video playback, captions and download links at narrow and wide viewport sizes.

Do not commit customer documents, OCR dumps, work databases, credentials or private benchmark files.

[Site configuration](https://github.com/Fatrocu/fatrocu-docs/blob/codex/publish-docs-wiki/_config.yml) · [Documentation checks](https://github.com/Fatrocu/fatrocu-docs/blob/codex/publish-docs-wiki/scripts/check_docs.py)
