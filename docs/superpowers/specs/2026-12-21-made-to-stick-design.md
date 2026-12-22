# Made to Stick audit skill — design

Date: 2026-12-21
Status: draft, awaiting approval

## Intent and the why

The existing `talk-about-us` skill audits copy against Anil Dash's four
shareability tests. Comparing it with the SUCCESs principles from Chip and Dan
Heath's *Made to Stick* (Simple, Unexpected, Concrete, Credible, Emotional,
Stories) shows real gaps. Nothing tests for concrete, picturable specifics,
for credibility (why should I believe this?), for surprise or curiosity, or
for a retellable story. "Simple" is covered only as "avoid jargon", not as
"find the single core message and cut the rest".

The goal is **better copy audits**. The skill has almost no users, so overlap
with the existing skill and the repo's Dash-centred branding are not concerns.

The use case driving it is **blog posts about funding partnerships**,
particularly renewals. The real reader of such a post is the *champion inside
the funder*: the person who argued for the money and must now argue for the
next round, often to people above or behind them (their own funders, their
management). The post is material for that argument. It has to survive being
retold one or two hops away from the author. That is Dash's "talk about us
without us" combined with the Heaths' "make it stick".

Two shapes this year:

- **Renewal chain:** a funder has given a first and a second round. Their
  program people need stories to take to *their* funders to justify rounds
  3–5. "The first round did these amazing things" sells. "We did x things with
  the dollars" doesn't.
- **Pilot to scale:** a company gave a small in-kind pilot (compute credits).
  The contact needs a story to send up the chain arguing for a roughly 30×
  larger commitment. The shape is "the small amount proved X is real; the
  large amount turns it into Y."

## Goals

1. A general-purpose `made-to-stick` audit skill that applies six SUCCESs
   tests to any copy: posts, landing pages, announcements.
2. A funder-story section in the same skill that handles three post types:
   - **Announcement:** money has arrived, nothing has happened yet.
   - **Results / renewal:** reporting what a round achieved.
   - **Pilot → scale:** small pilot done, asking for a larger commitment.
3. A headline test for funder posts: **could the champion retell this in
   thirty seconds, two hops away, and make the case for the next round?**
4. **Story-mining questions.** When the draft lacks a concrete outcome, case
   or proof, the audit asks the author targeted questions ("which project?
   what would have happened without the fix? who noticed?") to get the
   specifics out of them. These are part of every audit, not a separate mode:
   they come at the end of the same reply as the findings.
5. **Findings, not prose.** The skill presents findings, asks about what's
   missing, and may make suggestions. It does not write or rewrite the
   author's copy unless the author explicitly asks it to. (Author's
   requirement.)
6. Announcements are audited for whether they **plant a payoff**: a concrete,
   checkable stake in the ground ("by next year, X will be possible") that a
   later results post can point back to.

## Non-goals

- Replacing or merging with `talk-about-us`. The two skills sit side by side.
  Cross-referencing between them is fine; folding one into the other is not.
- Short-form SEO copy (titles, meta descriptions). The skill may note that
  Stories and Credible checks don't fit there, but tuning for it is out of
  scope.
- Grant applications or formal funder reports. The target is public-facing
  posts.

## Anti-goals (failure even if it "works")

- **Invented specifics.** The skill must never make up outcomes, numbers,
  quotes, people or cases to make a draft stickier. Where a specific is
  missing, it asks. If the author explicitly asks for a rewrite, the rewrite
  may only use facts present in the draft or supplied by the author.
  Fabricated impact claims destroy credibility with exactly the reader this
  is for.
- **Unrequested prose.** Any rewritten sentence, paragraph, headline or
  "here's a stronger version" in a default audit is a failure. Suggestions
  say *what* to change and *why* ("name the project and what would have
  broken without the fix"); they don't supply the words.
- **Reproducing the book.** Principles are stated in our own words with a
  citation. No quoted passages and no reuse of the book's examples (Kidney
  Heist, Subway Jared, etc.).
- **Outputs dressed as outcomes.** An audit that passes "we closed 40 issues
  and shipped 3 releases" as concrete has failed. Activity counts are not
  outcomes. The Concrete test must tell the two apart.
- **A checklist that drowns the point.** If the audit produces six equally
  weighted sections and no clear "fix this first", it has failed. Findings are
  ranked.

## Constraints

- Documentation-only skill, like the existing one: a single `SKILL.md` with
  YAML front matter (`name`, `description`), no code and no dependencies.
- Must work on all four supported platforms: Claude Code (plugin, picks up
  `./skills/` automatically), Codex and OpenCode (symlinked skill directories),
  ChatGPT (pasted into a conversation, so the file must stand alone and stay
  a reasonable size).
- Follow the existing skill's conventions: Overview with a source citation,
  When to Use, per-test sections with a guiding question, red flags and an
  example, a quick-reference table, Common Mistakes with ❌/✅ pairs, and
  Verification.
- All examples are fictional. No real funders, amounts or partnerships from
  the author's own work appear in the public skill or README.

## Approaches considered

1. **General `made-to-stick` audit skill with a funder-story section.**
   (Chosen.) SUCCESs is the core and works on any copy. A focused section
   covers the three funder post types, the two-hop retelling test and story
   mining. It improves copy audits in general and fully serves the current
   need. Trade-off: a larger skill, and its description must trigger for both
   general copy and funder posts.
2. **Standalone funder-story skill.** Built entirely around partnership posts,
   with SUCCESs used inside it. Sharper for this year's work, but other copy
   gets no benefit.
3. **Extend `talk-about-us` with SUCCESs tests.** One audit, but it becomes
   long, and funder-specific material sits awkwardly in a general
   shareability checklist.

The author picked approach 1, to live in this repo rather than a new one.
Reasons: Claude Code picks it up through the existing plugin with no new
install; the platform guides need one line each instead of being duplicated;
splitting it out later is cheap.

## What's decided

### Location and packaging

- New skill at `skills/made-to-stick/SKILL.md`. Funder material lives in the
  same file unless it grows big enough to justify a sibling reference file
  (builder's call; see below).
- Plugin and marketplace version bump 1.0.0 → 1.1.0. Descriptions and keywords
  updated to mention the second audit (add e.g. `made-to-stick`, `storytelling`,
  `fundraising`).
- Repo name stays `talk-about-us`.

### Skill content

- **Source citation:** Chip Heath and Dan Heath, *Made to Stick: Why Some
  Ideas Survive and Others Die* (Random House, 2007). Unofficial, not
  affiliated: same disclaimer pattern as the existing README.
- **Six tests**, one section each, in the existing skill's format. Each has a
  guiding question, what to look for, red flags and a fictional example:
  - **Simple:** what is the one core message? What can be cut?
  - **Unexpected:** does it break an expectation or open a curiosity gap,
    not just differ from competitors?
  - **Concrete:** can you picture it? Specific people, things, numbers.
    Outcomes, not activity counts.
  - **Credible:** why should a sceptic believe it? Proof the reader can check
    for themselves, telling details, numbers put in human terms.
  - **Emotional:** does someone care, and why? Brief, since `talk-about-us`
    covers this; may point to it.
  - **Stories:** is there one case or person someone could retell?
- **Funder-story section:**
  - Identify the post type (announcement / results-renewal / pilot→scale)
    and the chain of retellers.
  - The two-hop test as the headline check.
  - Per post type, what the post must give the champion:
    - announcement: a planted, checkable payoff;
    - results: outcomes with one retellable case, tied back to what was
      planted if there was an announcement;
    - pilot→scale: what the small amount proved, a concrete before and after,
      and a believable picture of what the larger amount buys.
  - Story-mining questions the skill asks the author when specifics are
    missing.
  - The no-invention rule, stated prominently.
- **Audit output, one reply:**
  1. Findings ranked by impact, with a clear "fix this first". Each finding
     quotes the draft passage it's about, names the test it fails, and says
     why.
  2. Pass/fail per test. For funder posts all six tests still run, but the
     two-hop retelling check is ranked first. *(My call.)*
  3. Suggestions: what to change and why, never the replacement wording.
  4. Questions for the author about missing specifics, grouped at the end.
  The skill writes prose only when explicitly asked. If so, it uses only facts
  from the draft or the author's answers.
- **Teaching examples inside the skill:** the ❌/✅ pairs in Common Mistakes
  stay, because they show the test, not the output. The skill states plainly
  that they illustrate what passes and are not a template for audit output.
  *(My call.)*

### Docs

- README: a short "Two audits" section near the top explaining both skills
  and when to reach for each; credits for the Heaths; a brief fictional
  example of a made-to-stick audit of a renewal post: an excerpt of the
  draft, then the ranked findings and questions. No "after" version.
- `CHANGELOG.md`: a 1.1.0 entry. *(My call.)*
- Verification: a few fictional sample drafts (one per funder post type plus
  one general piece), kept outside the skill file, for checking by hand that
  the audit ranks findings, asks rather than invents, and writes no prose.
  *(My call.)*
- `.codex/INSTALL.md`, `.opencode/INSTALL.md`: add the symlink for the second
  skill and a usage example.
- `docs/README.chatgpt.md` (and `docs/README.codex.md`,
  `docs/README.opencode.md` if they duplicate install steps): mention the
  second skill file as a paste or install source.
- `CLAUDE.md` architecture tree: add the new skill.

## Left to the builder

- Exact wording, ordering and length of each test section, within the
  structure above.
- Whether funder material grows enough to split into
  `skills/made-to-stick/funder-stories.md`. Default is one file. Keep the
  ChatGPT paste use case in mind.
- The fictional examples. They should be open-source / nonprofit flavoured so
  they match the real use case without naming anyone real.
- The skill's `description` front matter wording, as long as it triggers on
  both general copy review and funding/partnership/renewal posts.
- How much the README example shows.
