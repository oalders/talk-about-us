# Talk About Us for Codex

This guide explains how to use the Talk About Us shareability audit skill with [Codex](https://openai.com/codex).

## Quick Install

Tell Codex:

> Fetch and follow instructions from https://raw.githubusercontent.com/oalders/talk-about-us/main/.codex/INSTALL.md

## Manual Installation

See [.codex/INSTALL.md](../.codex/INSTALL.md) for step-by-step instructions.

## What This Skill Does

Talk About Us applies [Anil Dash's shareability framework](https://www.anildash.com/2025/12/05/talk-about-us-without-us/) to audit your content. It runs four tests:

1. **The Absence Test** - Can someone authentically explain this when you're not there?
2. **The Distinctiveness Test** - Does this say what only YOU can say?
3. **The Emotional Resonance Test** - Is this emotionally gripping or comprehensively technical?
4. **The Values-First Test** - Are values embedded in how people naturally discuss this?

The repository also includes a second skill, **made-to-stick**. It audits blog posts and announcements against the six principles from Chip and Dan Heath's *Made to Stick* (Simple, Unexpected, Concrete, Credible, Emotional, Stories). It includes extra checks for funding, partnership, renewal and pilot posts. It presents findings and questions and doesn't rewrite your copy unless you ask.

## Usage Examples

**Audit local content:**
```
Use the talk-about-us skill to review our About page copy
```

**Audit a URL:**
```
Use the talk-about-us skill to audit the content on https://example.com
```

**Quick check:**
```
Apply the shareability audit to this paragraph: "We leverage innovative solutions..."
```

**Funding or partnership post:**
```
Use the made-to-stick skill to audit this renewal announcement
```

## Skill Location

After installation, the skill is available to Codex from:
```
~/.agents/skills/talk-about-us/SKILL.md
~/.agents/skills/made-to-stick/SKILL.md
```

For Codex's legacy user skill directory, the corresponding path is `${CODEX_HOME:-~/.codex}/skills/talk-about-us/SKILL.md`.

## Getting Help

- Report issues: https://github.com/oalders/talk-about-us/issues
- Read the full framework: https://github.com/oalders/talk-about-us

## Attribution

Documentation pattern based on [obra/superpowers/docs/README.codex.md](https://github.com/obra/superpowers/blob/main/docs/README.codex.md).
