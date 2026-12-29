---
"@portone/cli": patch
---

Fix `npx @portone/cli` and the installed `portone` command failing to start on macOS and Linux because the launcher was missing its Node.js shebang.

Fix `portone setup` failing with "GitHub fetch latest release failed with HTTP 301" by fetching official skills from the renamed `portone-io/cli` repository.
