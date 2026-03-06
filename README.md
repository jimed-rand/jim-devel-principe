# jim-devel-principe

**A structured, three-phase agentic development pipeline skill for Claude**

> Licensed under the GNU General Public License v2.0 (GPL-2.0)
> © 2026 James "Jim" Ed Randson and contributors

---

## Overview

`jim-devel-principe` is a formalised agentic development pipeline designed to govern the manner in which large language models — principally Anthropic's Claude — assist software developers throughout the entirety of a software development lifecycle, from initial conceptualisation through to production-ready source code. The principle was conceived and authored by [James "Jim" Ed Randson](https://github.com/jimed-rand), a part-time software developer and Linux enthusiast, in direct response to a persistent and well-documented problem in AI-assisted development: unconstrained generation of code artefacts that bear no structural relationship to validated logic, thereby introducing hallucination-induced defects into projects at their earliest stages.

The pipeline enforces a rigid three-phase workflow, each phase separated by an explicit developer-controlled gate. No phase may be advanced without the developer's deliberate approval, ensuring that the AI operates as a disciplined collaborator rather than an autonomous agent prone to speculative generation. Phase 1 produces a non-executable blueprint file (`.bssh`) that serves as a structured planning artefact. Phase 2 converts that blueprint into a validated, executable Bash prototype (`.sh`). Phase 3 then translates the confirmed prototype into the developer's chosen production language, with support for single-file and fully structured project layouts. This architecture is explicitly designed to prevent the AI from producing language-specific production code before the underlying logic has been independently verified by the developer in a real execution environment.

This skill is currently implemented for and tested against Claude (Free, Pro, and Max tiers) and is designed with forward compatibility in mind for other LLM platforms. The `SKILL.md` file contained within this repository constitutes the canonical skill definition and is the sole artefact required to install and activate this pipeline within a Claude-compatible environment. The skill is distributed as a `.skill` package — a renamed ZIP archive — that can be uploaded directly to Claude.ai's skill management interface, making the pipeline immediately accessible within any new or existing conversation.

---

## Phase Summary

| Phase | Name | Output | Gate Condition |
|---|---|---|---|
| 1 | Blueprint | `<name>.bssh` | Developer reviews and explicitly approves the plan |
| 2 | Bash Prototype | `<name>.sh` | Developer executes the script and confirms it operates correctly |
| 3 | Language Conversion | `<name>.<ext>` | Developer selects target language and output mode |

---

## Repository Structure

```
jim-devel-principe/
└── SKILL.md
└── README.md
```

---

## Installation

### Prerequisites

Prior to installation, ensure that you possess the following:

- An active Claude.ai account (Free, Pro, or Max tier)
- A file archiving utility capable of producing ZIP archives (e.g., `zip` on Linux/macOS, or any equivalent Windows tool)
- Basic familiarity with the Claude.ai interface and its skill upload functionality

### Step 1 — Clone or Download the Repository

Obtain the repository contents via `git clone` or by downloading the ZIP archive from GitHub:

```sh
git clone https://github.com/jimed-rand/jim-devel-principe.git
cd jim-devel-principe
```

Alternatively, download and extract the repository archive from the GitHub releases page.

### Step 2 — Package the Skill File

The Claude skill system requires skill definitions to be submitted as a `.skill` file, which is structurally a standard ZIP archive with a renamed extension. To package `SKILL.md` into the required format, execute the following commands from within the repository root directory:

```sh
zip jim-devel-principe.zip SKILL.md
mv jim-devel-principe.zip jim-devel-principe.skill
```

On systems where `zip` is unavailable, any ZIP-compatible archiving tool may be substituted, provided the resulting archive contains `SKILL.md` at its root level (i.e., not nested within a subdirectory). The final output file must carry the `.skill` extension for Claude to recognise it as a valid skill package.

To verify the archive's integrity prior to uploading, the following command may be used:

```sh
unzip -l jim-devel-principe.skill
```

The output should list `SKILL.md` directly, without any leading path components.

### Step 3 — Upload to Claude.ai

1. Navigate to [claude.ai](https://claude.ai) and sign in to your account.
2. Open **Settings** from the user menu.
3. Locate the **Skills** or **Custom Instructions** section within the settings panel.
4. Select the option to upload or add a new skill.
5. Upload the `jim-devel-principe.skill` file produced in Step 2.
6. Confirm the upload. The skill will be listed as `jim-devel-principe` and will become active in subsequent conversations.

Once installed, Claude will automatically recognise trigger phrases associated with software development planning and engage the pipeline accordingly.

---

## Usage

### Trigger Phrases

The skill activates automatically when the developer employs any of the following phrases, or semantically equivalent expressions, within a conversation:

- `"Let's build a tool that..."`
- `"Help me plan / scaffold / prototype..."`
- `"Convert my Bash script to [language]"`
- `"I want to start developing..."`
- `"Let's go through the pipeline for..."`
- `"Start Phase 1 / 2 / 3"`

### Phase 1 — Blueprint (`.bssh`)

Upon activation, Claude will request a description of the intended program and a name for the project. It will then produce a `.bssh` file — a non-executable, non-shebang planning document structured with plain-English comments, stub Bash functions, and `# TODO:` markers indicating unresolved logic. This file is not intended for execution; it is a formalised thinking artefact. The developer must review and explicitly approve the blueprint before any further generation occurs.

### Phase 2 — Bash Prototype (`.sh`)

Following approval of the blueprint, Claude converts the `.bssh` file into a fully operational Bash script. All stub functions are implemented with real logic, all `# TODO:` items are resolved, and the script is equipped with a proper shebang (`#!/usr/bin/env bash`) and `set -euo pipefail` for safe execution. The developer is expected to execute this script in their own environment and confirm that it operates correctly. Claude will not advance to Phase 3 until such confirmation is received.

### Phase 3 — Language Conversion

Upon confirmation that the Bash prototype is functional, Claude requests the developer's preferred target language and output mode. The two available output modes are as follows:

- **Single-file mode** — all logic consolidated into a single `main.<ext>` file, appropriate for small-to-medium utilities
- **Structured project mode** — a full, idiomatic directory layout with separate files for configuration, core logic, CLI handling, and related concerns

Supported target languages include, but are not limited to: Go, Rust, Python, C, C++, Zig, D, Nim, Crystal, Java, Kotlin, Swift, and TypeScript (Node.js). All conversion output adheres to the following constraints: no hardcoded values, no inline comments, no unnecessary third-party dependencies, and the provision of a `Makefile` for all compiled language targets.

---

## Gating Rules

The following constraints govern the pipeline's operation and may not be overridden without explicit developer confirmation:

- **Phases must not be merged.** A `.sh` file will not be produced whilst Phase 1 remains active.
- **Phase 2 must not be skipped.** If a developer requests a direct transition from `.bssh` to a production language, Claude will issue a warning and seek explicit confirmation before proceeding.
- **Phase state is tracked throughout the conversation.** Claude maintains awareness of the current phase at all times.
- **Approval must be explicit.** Ambiguous or implied consent does not constitute advancement approval.

---

## File Naming Convention

All generated artefacts follow snake_case naming derived from the project name supplied by the developer:

| Phase | Example Output |
|---|---|
| Phase 1 | `log_cleaner.bssh` |
| Phase 2 | `log_cleaner.sh` |
| Phase 3 (single-file) | `main.go`, `main.py`, `main.rs` |
| Phase 3 (structured) | `log_cleaner/` (full project directory) |

---

## Contributing

Contributions, suggestions, and improvements are welcomed and encouraged. This skill is distributed under the GNU General Public License v2.0, which permits modification and redistribution provided that derivative works are released under equivalent terms. To contribute, please fork this repository, apply your modifications, and submit a pull request with a clear description of the changes proposed.

---

## Author

**James "Jim" Ed Randson**
Part-time Software Developer · Linux Enthusiast · Student at Indonesia Open University

- GitHub: [github.com/jimed-rand](https://github.com/jimed-rand)
- Fediverse: [social.gnuweeb.org/@jimedrand](https://social.gnuweeb.org/@jimedrand)
- Bluesky: [bsky.app/profile/jimedrand.bsky.social](https://bsky.app/profile/jimedrand.bsky.social)

---

## License

This project is licensed under the **GNU General Public License v2.0**.
See the [GPL-2.0 licence text](https://www.gnu.org/licenses/old-licenses/gpl-2.0.en.html) for full terms and conditions.
