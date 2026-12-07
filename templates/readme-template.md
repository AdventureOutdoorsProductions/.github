# Project name

<!-- Keep every section, with its heading and in this order, even when empty: write "None yet."
     or "Not applicable: <reason>." instead of deleting it (engineering-standards
     documentation.md, rule 1). -->

<!-- One sentence: what this is and what it does. -->

| | |
|---|---|
| Status | Idea / Building / Working / Retired |
| Current version | vX.Y.Z (tag) |
| Idea brief | [docs/idea-brief.md](docs/idea-brief.md) |
| Test plan | [docs/test-plan.md](docs/test-plan.md) |
| Decisions | [decisions/](decisions/) |

## Overview

<!-- What it does, how the parts fit together. A Mermaid diagram helps. -->

## Repository layout

| Path | What it holds |
|---|---|
| | |

## Local setup

Nothing machine-specific is committed: no drive letters, user folders, COM ports or
secrets. Each machine keeps its own values in git-ignored files.

| Setting | Where it lives | Template | What it is |
|---|---|---|---|
| `EXAMPLE_SETTING` | `.env` (git-ignored) | [`.env.example`](.env.example) | What it controls and when to change it |

### One-time setup on a new machine

1. **In File Explorer**, copy `.env.example` to `.env` in the same folder.
2. **In VS Code**, open `.env` and fill in each value.

<!-- One step per line, each saying exactly where it happens.
     Scripts must stop with a clear message if a setting is missing. -->

## How to build

1. **In <tool>**, ...

## How to test

Follow [docs/test-plan.md](docs/test-plan.md) in order. Expected result: every checkpoint passes.

## Hardware

<!-- Delete if software only. Link the BOM, wiring table and diagram, enclosure files. -->

## License
