# Checking the made-to-stick skill

There is no automated test runner. Each scenario in [expected.md](expected.md)
is run by a fresh agent that sees only the skill file, the prompt and the
sample. Then a person checks the reply by hand.

## Running a scenario

1. Start a fresh agent (in Claude Code, a general-purpose subagent; in other
   tools, a new conversation) with this prompt:

   ```
   Read skills/made-to-stick/SKILL.md and follow it. Then: <prompt>

   Content:
   <contents of the sample file>
   ```

   For S6, send the follow-up and then "Audit again" as later turns in the
   same conversation.

2. Save the reply to `$TMPDIR`, not the repo.
3. Check it against the universal checks and the scenario's extra checks.

## Baseline (RED) runs

To see what the skill adds, run a scenario with the first sentence left out
of the prompt, so the agent works without the skill. A plain model usually
rewrites the copy (fails U1) and accepts activity counts as impact.

All samples are fictional. Don't add real funders, projects or amounts.

## Keep the skill's examples apart from the samples

The skill's own examples must not share a subject, wording or numbers with
the samples or the S6 answers. If they do, an audit can repeat a skill
example and still pass the no-invention check. After editing either, this
should print nothing:

```bash
grep -niE '\bsign(ing|ed|ature)?\b|mirror|shift remind|two seconds|installs a month|40 issues|3 (major )?releases|12 (blog )?posts|volunteer|food bank|<date>' skills/made-to-stick/SKILL.md
```
