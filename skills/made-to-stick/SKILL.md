---
name: made-to-stick
description: Use when reviewing blog posts, announcements, landing pages or other copy for whether it will be remembered and retold, including funding, sponsorship, partnership, grant renewal and pilot announcements.
---

# Made to Stick

## Overview

**Core idea:** Copy sticks when someone can remember it and retell it later,
without you there and without the page in front of them. Copy that is
abstract, unsupported, or a list of facts with no story behind it is
forgotten by the next meeting.

This skill audits copy against six principles: **S**imple, **U**nexpected,
**C**oncrete, **C**redible, **E**motional, **S**tories. It tells the author
what isn't sticking and why, and asks for the specifics that would fix it.
The author does the writing.

**Source:** Chip Heath and Dan Heath, *Made to Stick: Why Some Ideas Survive
and Others Die* (Random House, 2007). This is an unofficial summary in our own
words. The authors are not affiliated with it. Read the book for the full
treatment.

**Companion skill:** `talk-about-us` (Anil Dash's shareability tests) covers
jargon, platitudes and values in more depth. Use both on important copy.

## When to Use

Use this skill when:
- Reviewing blog posts, announcements, About pages or landing pages
- Auditing funding, sponsorship, partnership, renewal or pilot posts (see
  **Funder Stories**)
- Copy is accurate but forgettable, or reads like an activity report

Don't use for:
- SEO titles and meta descriptions. There's no room for stories or proof.
  Use `talk-about-us` instead.
- API references, changelogs or internal technical docs

## The Rules

These come before the tests. Breaking either one fails the audit, however
good the findings are.

1. **Findings, not prose.** Don't write or rewrite any of the author's copy:
   no "here's a stronger version", no sample headline, no rewritten
   paragraph, no fill-in-the-blanks template. Quote the draft to point at
   problems. Suggestions say **what** to change and **why** ("name who was
   affected and what they can do now that they couldn't before"), never the
   replacement words. Write prose only when the author explicitly asks you to
   write, draft or rewrite. "Make this better", "fix this" and "improve this"
   are requests for an audit. Give the audit, then offer to draft if they
   want one.
2. **Never invent specifics.** Never supply names, numbers, outcomes, quotes,
   people, places or cases that aren't in the draft or the author's messages,
   not even as "for example". If a specific is missing, ask for it. If the
   author later asks for a draft, use only facts from the draft and their
   answers.

## The Six Tests

Run all six. Each produces a **pass**, **weak** or **fail**, with the
passage quoted.

### 1. Simple
**Question:** "What is the one thing this copy must get across, and does
everything serve it?"

- Can you state the core message in one sentence? Is that sentence in the
  copy, near the top?
- What could be cut without losing it? Second and third messages compete
  with the first.
- Simple means *focused*, not dumbed down.

**Red flags:** several equally weighted points; the main point buried in
paragraph three; lists where one item matters and the rest are padding.

**Example:** A release post that leads with "this release includes many
improvements" and mentions the crash fix that affects every user in
bullet seven.

### 2. Unexpected
**Question:** "Is there anything here the reader didn't already expect?"

- Does it break an assumption the reader holds, or open a question they
  want answered?
- Being *different from competitors* isn't the same as being *surprising
  to the reader*. Copy can be unique and still predictable.
- Surprise has to serve the core message, not be a gimmick.

**Red flags:** every sentence is what the reader would guess from the
headline; "we're excited to announce"; no question left open.

**Example:** "Our test suite got faster" is expected. "Our test suite got
faster by deleting a third of it" opens a question.

### 3. Concrete
**Question:** "Can the reader picture it?"

- Specific people, places, things and numbers the reader can see in their
  head.
- **Outcomes, not outputs.** "Merged 18 pull requests", "cut 2 releases",
  "gave 5 talks" are *activity*. They describe effort, not what
  changed. An outcome is what's different in the world: who can now do
  what, what no longer breaks, what risk is gone. Activity counts don't
  pass this test, however large they are.
- Abstract nouns ("sustainability", "ecosystem", "empowering") with nothing
  to picture behind them.

**Red flags:** bullet lists of counts; "significant progress"; "important
work"; "organizations everywhere".

**Example:** "Improved reliability" is abstract. "The nightly build hasn't
failed since March" is concrete.

### 4. Credible
**Question:** "Why should a sceptical reader believe this?"

- Can the reader check it for themselves? A command they can run, a page
  they can visit, a result they can reproduce. This is the strongest kind of
  proof.
- A telling detail: one specific, verifiable fact that implies the rest.
- Big numbers made human-sized ("used in 300 schools" means more than
  "widely adopted"; "every school in the district" beats both).
- Endorsement by someone the reader trusts, in their own specific words.

**Red flags:** claims with nothing behind them ("trusted by many",
"industry-leading"); credibility borrowed from adjectives; a funder's name
used as proof of quality.

**Example:** "Fully accessible" asks for trust. "Turn on your screen reader
and tab through the demo" lets the reader check.

### 5. Emotional
**Question:** "Who should care about this, and does the copy give them a
reason?"

- People care about people and stakes, not features and statistics.
- Is the emotion the *reader's* (relief, worry, pride) or only the
  *author's* ("thrilled", "excited", "grateful")?
- `talk-about-us` covers this in more depth (Emotional Resonance and
  Values-First tests).

**Red flags:** all emotion belongs to the author; no stakes for anyone
outside the project.

### 6. Stories
**Question:** "Is there one case someone could retell?"

- A specific person or situation, what happened, and what changed. It can
  be three sentences.
- A story does Concrete, Credible and Emotional at once, and it's the part
  people repeat.
- One good story beats five statistics.

**Red flags:** no people in the copy; "users" and "the community" as the
only characters; a list where a story should be.

## Funder Stories

Use this section, as well as the six tests, for posts about funding:
sponsorships, grants, partnerships, renewals and pilots.

### The real reader

The most important reader is often not the public. It's the **champion
inside the funder**: the person who argued for the money and now has to
argue for the next round. They retell your post to people who never read
it: their manager, their board, *their* funders. By the second retelling,
everything except one or two concrete outcomes has fallen away.

"The first round did these amazing things" gets a second round funded. "We
did x things with the dollars" doesn't.

### Identify the post type

Name the type in the audit's header line (see **Audit Output**). A post
can be more than one type, such as a renewal announcement that also
reports on the first round. Apply the checks for every type that fits.

| Type | Situation | What the post must give the champion |
|------|-----------|--------------------------------------|
| **Announcement** | Money has arrived; nothing has happened yet | A **planted payoff**: a concrete goal a reader could check later, naming who benefits, what they will be able to do, and by when. A later post can point back to it. Without one, the results post has nothing to deliver against. |
| **Results / renewal** | Reporting what a round achieved | **Outcomes**, not activity. At least one retellable case: who, what would have happened, what happened instead. Tie back to what the announcement promised, if there was one. |
| **Pilot → scale** | A small pilot is done; asking for more | What the small amount **proved**, as a concrete before and after. Then a believable picture of what the **larger amount buys** that the small one couldn't. |

### The retelling test

**Question:** "Could the champion retell this in thirty seconds, two
retellings away from you, and make the case for the next round?"

Imagine the champion in a budget meeting with only what they remember from
the post. What do they say? If the honest answer is "they got funded and
were busy", the post fails, and this is the **fix this first** finding.
If it passes, say so in the audit's header line and rank the other
findings as usual. All six tests still run either way.

**Red flags:** the funder's name is the news; gratitude takes up more room
than outcomes; "we look forward to sharing more"; a list of activity counts
as the only evidence; "continue this important work".

### Story-mining questions

When the specifics are missing, ask for them. Choose the ones that fit; don't
ask all of them:

- Of everything this money paid for, which one thing would you tell in a
  hallway?
- Which project, organization or person was affected? Can they be named?
- What would have happened without the funding? Did something almost go
  wrong?
- What can someone do now, or stop worrying about, that wasn't true before?
- How many people or systems does that reach? Is there a number the reader
  can picture?
- What could a sceptic check: a release, a report, a fixed bug, a public
  page?
- (Announcement) What will be true by the end of this round, and by when?
- (Pilot) What did the pilot show was possible? What would a larger
  commitment make possible that this one couldn't?
- Did anyone at the funder or a user say, in their own words, why it
  mattered?

The answers belong to the author. Never guess them, suggest likely answers,
or fill them in, even as an example. An impact claim you invented is the
fastest way to lose a funder's trust.

## Audit Output

Give the whole audit in **one reply**, in this order:

1. **Header** (funder posts only). One line: every post type that fits,
   and the retelling test's result (pass or fail).
2. **Fix this first.** The single change that would help most, quoting the
   passage and naming the test. For a funder post whose retelling test
   fails, that is this finding. If every test passes, say so and say that
   nothing needs fixing first. Don't downgrade a passing test to fill this
   slot.
3. **Ranked findings.** Most impact first. Each finding:
   - quotes the passage (or names what is missing),
   - names the test it fails,
   - says why it matters for this copy's reader,
   - suggests what to change. This is a direction, not wording.

   Only report real problems. Strong copy gets few findings. Don't invent
   weaknesses to fill all six tests.
4. **Scorecard.** One line per test: pass / weak / fail.
5. **Questions for you.** The specifics you need from the author to fix the
   findings: names, outcomes, numbers, cases. Ask only what the draft
   doesn't answer.

End by offering to draft a revision **only if** they want one. Don't start
one.

When the author answers your questions and asks for another audit, re-run
the tests treating their answers as available material. Say which findings
their answers can now resolve and where those facts belong. Still don't
write the copy.

## Common Mistakes

The ✅ lines below, like every **Example** in this skill, show what passing
copy looks like, to teach the tests. They are **not** a template for audit
output: never reuse their wording, subject or numbers in a suggestion or a
question. Audits never include rewritten copy.

### Activity counts as impact
❌ "Over the past year we merged 18 pull requests and cut 2 releases."
✅ "Since the fix, the screen reader announces every form error, so blind
customers can finish checkout on their own."

### Author's excitement instead of reader's stakes
❌ "We're thrilled to announce an exciting new partnership!"
✅ "Rural clinics can book an interpreter for the same day instead of next
week."

### Unbelievable claims
❌ "The most trusted tool in the ecosystem."
✅ "Paste your own spreadsheet into the demo and see the chart in your
browser."

### Burying the one thing
❌ Six bullets of equal weight, with the important one fifth.
✅ The important one first; the rest cut or moved below it.

## Verification

Before sending an audit, check:
1. No sentence in your reply is a rewrite of the author's copy.
2. Every specific in your reply is from the draft or the author.
3. Funder posts open with the one-line header. There's one clear "fix this
   first" (or a plain statement that every test passes), and the findings
   are ranked.
4. Every finding quotes the draft or names what's missing.
5. The questions ask for what's missing; they don't suggest answers.
