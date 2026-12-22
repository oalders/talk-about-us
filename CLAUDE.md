# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a multi-platform plugin of two copy-audit skills:

- `talk-about-us` implements Anil Dash's content shareability framework. It audits website copy, SEO descriptions, and marketing content to ensure others can authentically discuss the work without the author present. Core principle: "They have to be able to talk about us without us." - Anil Dash
- `made-to-stick` audits blog posts and announcements, especially funding and partnership posts, against the SUCCESs principles from Chip and Dan Heath's *Made to Stick*.

**Supported platforms:** Claude Code, Codex, OpenCode, ChatGPT

## Development Commands

Run the plugin locally for testing:
```bash
claude --plugin-dir .
```

Install from GitHub marketplace:
```bash
claude plugin marketplace add oalders/talk-about-us
claude plugin install talk-about-us@talk-about-us
```

## Architecture

This is a documentation-only plugin with no build system, dependencies, or executable code. Design specs and plans live in `docs/superpowers/`.

```
skills/
├── talk-about-us/
│   └── SKILL.md              # Anil Dash shareability audit
└── made-to-stick/
    └── SKILL.md              # Made to Stick (SUCCESs) audit, incl. funder stories
tests/
└── made-to-stick/            # Fictional sample drafts + expected findings (hand-checked)
.claude-plugin/               # Claude Code plugin metadata
.codex/
└── INSTALL.md                # Codex installation instructions
.opencode/
└── INSTALL.md                # OpenCode installation instructions
docs/
├── README.chatgpt.md         # ChatGPT usage guide
├── README.codex.md           # Codex usage guide
└── README.opencode.md        # OpenCode usage guide
```

**How it works:** The AI assistant loads SKILL.md when users work with content that matches the skill's description. `talk-about-us` guides the assistant through four tests (Absence, Distinctiveness, Emotional Resonance, Values-First) to audit content shareability. `made-to-stick` applies six tests (Simple, Unexpected, Concrete, Credible, Emotional, Stories), plus funder-story checks for funding and partnership posts. It presents findings and questions only. It never rewrites copy unless the user asks, and never invents specifics.

To check `made-to-stick` after editing it, run the scenarios in `tests/made-to-stick/README.md`.

## Key Files

- `skills/talk-about-us/SKILL.md` - The shareability audit framework with tests, examples, and verification steps
- `skills/made-to-stick/SKILL.md` - The Made to Stick audit, including the Funder Stories section
- `.claude-plugin/plugin.json` - Plugin version and metadata
- `README.md` - User documentation with installation, usage, and one worked audit example per skill
