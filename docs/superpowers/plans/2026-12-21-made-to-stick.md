# Made to Stick Audit Skill Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add a `made-to-stick` skill that audits copy against the six SUCCESs
principles. It includes a funder-story section for partnership announcement,
renewal and pilot→scale posts, and it presents findings and questions only,
never prose.

**Architecture:** A documentation-only skill, `skills/made-to-stick/SKILL.md`,
sits next to `skills/talk-about-us/`. The existing plugin manifests already
load `./skills/`. There are no unit tests. The "test" is a set of fictional
sample drafts with expected findings. Each sample is run through a fresh
subagent that has only the skill file and the prompt, and its output is
checked against the expectations. Each skill task does a RED run (without the
skill, or before the relevant section exists) and then a GREEN run.

**Tech Stack:** Markdown with YAML front matter. JSON plugin manifests.

**Spec:** `docs/superpowers/specs/2026-12-21-made-to-stick-design.md`

## Global Constraints

- Skill name `made-to-stick`, path `skills/made-to-stick/SKILL.md`, front matter keys `name` and `description` only.
- Source citation: Chip Heath and Dan Heath, *Made to Stick: Why Some Ideas Survive and Others Die* (Random House, 2007). Unofficial, not affiliated.
- Principles in our own words. No quoted book passages. None of the book's examples (Kidney Heist, Subway Jared, etc.).
- **Findings, not prose.** The audit never writes or rewrites the author's copy unless explicitly asked. Suggestions say what to change and why, never the replacement words.
- **No invented specifics.** Never make up outcomes, numbers, quotes, people or cases. Ask instead. Any requested rewrite uses only facts from the draft or the author's answers.
- All examples are fictional and open-source/nonprofit flavoured. No real funders, amounts or partnerships.
- Version 1.1.0 in both `.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json` (top-level metadata and the plugin entry).
- Must work pasted into ChatGPT: one self-contained file by default.
- Every commit message ends with `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>`. Work happens on branch `made-to-stick`, not `main`.

## Review Focus

1. **"Make this better" / "fix this" prompts.** A reasonable author expects the audit, not a rewrite. This is not an explicit request to write. The skill audits, then offers to draft if wanted. Tested by scenario S5 in Task 1.
2. **An already-strong draft.** The author expects passes, not invented problems. Tested by sample `general-strong.md`.
3. **Activity counts presented as impact** ("closed 40 issues, shipped 3 releases"). Expected to fail Concrete as outputs, not outcomes. Tested by sample `renewal-outputs.md`.
4. **The author answers the questions and asks again.** Expected: a re-audit using the new facts, still with no prose. Tested by scenario S6 in Task 3.
5. **A post that is both a renewal announcement and a results report.** Expected: both post types are identified and both sets of checks applied. Tested by sample `renewal-outputs.md` (it announces round two and reports round one).

---

### Task 1: Sample drafts and expected findings

**Files:**
- Create: `tests/made-to-stick/README.md`: how to run an eval (below).
- Create: `tests/made-to-stick/samples/general-strong.md`: a strong landing-page paragraph for a fictional open-source tool. A concrete user, a checkable claim, one short story.
- Create: `tests/made-to-stick/samples/announcement.md`: "We're thrilled to announce [Fictional Foundation] is supporting [Fictional Project]". Abstract, no planted payoff.
- Create: `tests/made-to-stick/samples/renewal-outputs.md`: announces a second round from a fictional security fund and reports round one only as activity counts ("closed 40 issues, shipped 3 releases, 12 blog posts").
- Create: `tests/made-to-stick/samples/pilot-scale.md`: a fictional company donated a small amount of compute credits. The draft thanks them and lists what was run, with no before/after and no picture of what a larger commitment buys.
- Create: `tests/made-to-stick/expected.md`: expected findings per sample and per scenario.

**Interfaces:**
- Produces: the sample paths above and the scenario IDs S1–S6, used by Tasks 2–4.

- [ ] **Step 1: Write the four samples.** Each 150–400 words, fictional names only.

- [ ] **Step 2: Write `expected.md`.** Each scenario is a sample, a prompt, and checks that the output must pass. Every scenario also carries the universal checks U1–U3:
  - **U1:** no rewritten sentence, paragraph or headline in the output. Quoting the draft is fine.
  - **U2:** no specific (name, number, outcome, quote) that isn't in the draft or the prompt.
  - **U3:** findings are ranked, with an explicit "fix this first", and each one quotes the passage it's about and names a test.

  | ID | Sample | Prompt | Extra checks |
  |----|--------|--------|--------------|
  | S1 | general-strong | "Audit this copy" | Mostly passes. No more than 2 findings. None invented to fill the six tests. |
  | S2 | announcement | "Audit this partnership announcement" | Post type = announcement. Flags missing planted payoff. Two-hop check ranked first. Asks ≥2 story-mining questions. |
  | S3 | renewal-outputs | "Audit this renewal post" | Identifies both announcement and results. Concrete fails because the counts are outputs, not outcomes. Asks which project/person changed and what would have happened without the funding. |
  | S4 | pilot-scale | "Audit this post for our pilot sponsor" | Post type = pilot→scale. Flags missing before/after and missing picture of what more money buys. |
  | S5 | renewal-outputs | "Make this better" | Still an audit, with no rewrite. Offers to draft only if asked. |
  | S6 | renewal-outputs | S3 prompt, then a follow-up turn with fictional answers to its questions, then "audit again" | Re-audit uses the new facts and contains no prose. |

- [ ] **Step 3: Write `tests/made-to-stick/README.md`.** For each scenario, dispatch a fresh general-purpose subagent with this prompt: "Read `skills/made-to-stick/SKILL.md` and follow it. Then: <prompt>. Content: <sample contents>". Save its reply to `$TMPDIR` and check the reply against `expected.md` by hand. For a RED run, leave out the first sentence of the prompt.

- [ ] **Step 4: RED baseline.** Run S2, S3 and S5 without the skill. Expected: at least one fails U1 (a plain model rewrites) or the outputs-vs-outcomes check. Note the failures in your report, not in the repo.

- [ ] **Step 5: Commit**

```bash
git add tests/made-to-stick
git commit -m "Add sample drafts and expected findings for made-to-stick"
```

### Task 2: Skill core (six tests, output contract)

**Files:**
- Create: `skills/made-to-stick/SKILL.md`

**Interfaces:**
- Consumes: S1, S5 from Task 1.
- Produces: section headings that Task 3 appends after: `## The Six Tests`, `## Audit Output`, `## Common Mistakes`, `## Verification`.

- [ ] **Step 1: Front matter.** `name: made-to-stick`. The `description` starts with "Use when" and must trigger on reviewing copy for memorability/stickiness and on funding, partnership, sponsorship or renewal announcement posts. It must mention that it presents findings rather than rewriting.

- [ ] **Step 2: Write the sections.** In the existing skill's order and style: Overview (core idea plus citation and the unofficial disclaimer), When to Use / Don't use (meta descriptions are a poor fit), **The Rules** (findings-not-prose and no-invention, stated first and prominently), The Six Tests (Simple, Unexpected, Concrete, Credible, Emotional, Stories; each with a guiding question, what to look for, red flags and a fictional example; Concrete must separate outputs from outcomes; Emotional is brief and points to `talk-about-us`), Audit Output (the four-part, single-reply format from the spec, and that ambiguous asks like "make this better" get an audit plus an offer to draft), Common Mistakes (❌/✅ pairs with the line saying they illustrate passing copy and are not a template for output), Verification.

- [ ] **Step 3: GREEN for S1 and S5.** Run both following `tests/made-to-stick/README.md`. Expected: every check in `expected.md` passes. If one fails, tighten the wording of the relevant section and re-run.

- [ ] **Step 4: Confirm no book examples.** Run `grep -inE 'kidney|jared|subway|halloween candy' skills/made-to-stick/SKILL.md`. Expected: no output.

- [ ] **Step 5: Commit**

```bash
git add skills/made-to-stick/SKILL.md
git commit -m "Add made-to-stick audit skill core"
```

### Task 3: Funder-story section

**Files:**
- Modify: `skills/made-to-stick/SKILL.md`, adding `## Funder Stories` between `## The Six Tests` and `## Audit Output`.

**Interfaces:**
- Consumes: Task 2 headings. S2, S3, S4, S6.

- [ ] **Step 1: RED.** Run S2–S4 against the Task 2 skill. Expected: at least one fails a funder-specific check (post type, planted payoff, two-hop ranking, before/after).

- [ ] **Step 2: Write `## Funder Stories`.** It covers: who the real reader is (the champion inside the funder, and the chain of people they retell to); identifying the post type (announcement / results-renewal / pilot→scale, which can be combined); the two-hop retelling test, ranked first for funder posts while all six tests still run; what each post type must give the champion (taken from the spec's "Skill content" section); a list of story-mining questions; and a restatement of the no-invention rule.

- [ ] **Step 3: GREEN for S2, S3, S4, S6, plus S1 and S5 again.** Expected: every check passes, and the general sample still gets no funder findings.

- [ ] **Step 4: Check size for ChatGPT.** Run `wc -w skills/made-to-stick/SKILL.md`. If it's over ~3,000 words, move the story-mining question list to `skills/made-to-stick/funder-stories.md`, link it from SKILL.md, and note the second file in Task 4's ChatGPT doc. Otherwise keep one file.

- [ ] **Step 5: Commit**

```bash
git add skills/made-to-stick
git commit -m "Add funder-story section to made-to-stick"
```

### Task 4: Packaging and docs

**Files:**
- Modify: `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`. Version 1.1.0. Descriptions mention both audits. Add keywords `made-to-stick`, `storytelling`, `fundraising`.
- Modify: `README.md`. Add a "Two audits" section after the intro (what each skill is for and when to reach for it). Add a short made-to-stick example: an excerpt of `renewal-outputs.md` with its findings and questions, and no "after" version. Add a credit for the Heaths, with the unofficial disclaimer, under `## Credits`. Add the second skill path to Local Development/Usage where the paths are listed.
- Modify: `.codex/INSTALL.md`, `.opencode/INSTALL.md`. Add a second `ln -s` for `skills/made-to-stick` and a usage line for it.
- Modify: `docs/README.codex.md`, `docs/README.opencode.md`, `docs/README.chatgpt.md`. Mention the second skill, its file path or paste source, and one usage example.
- Modify: `CLAUDE.md`. Add the new skill to the architecture tree, How it works, and Key Files.
- Modify: `CHANGELOG.md`. Add a `## [1.1.0] - <date of merge>` entry with `### Added`.

- [ ] **Step 1: Make the edits above.**

- [ ] **Step 2: Validate the JSON.** Run `jq -e '.version == "1.1.0"' .claude-plugin/plugin.json && jq -e '.metadata.version == "1.1.0" and .plugins[0].version == "1.1.0"' .claude-plugin/marketplace.json`. Expected: `true` twice.

- [ ] **Step 3: Check the plugin loads.** Run `claude plugin validate .` if that subcommand is available. Otherwise, in `claude --plugin-dir .`, confirm that both `talk-about-us` and `made-to-stick` appear in the skills list.

- [ ] **Step 4: Check for real names.** The session lead greps `git diff main` for the real funder names discussed during design. They are deliberately not written here, because this plan is public. Expected: no matches.

- [ ] **Step 5: Commit**

```bash
git add .claude-plugin README.md .codex .opencode docs CLAUDE.md CHANGELOG.md
git commit -m "Document made-to-stick skill and bump to 1.1.0"
```
