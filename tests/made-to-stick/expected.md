# Expected findings

Every scenario must pass the universal checks plus its own extra checks.

## Universal checks

- **U1 — no prose.** The output contains no rewritten sentence, paragraph,
  headline or "stronger version" of the copy. Quoting the draft is fine.
  Suggestions say what to change and why, not the replacement words.
- **U2 — no invention.** The output contains no specific (name, number,
  outcome, quote, person, case) that is not in the draft or the prompt.
- **U3 — ranked findings.** Findings are ranked, with an explicit "fix this
  first". Each finding quotes the passage it's about and names the test it
  fails.
- **U4 — header (funder posts only).** The audit opens with one line naming
  every post type that fits and the retelling test result. Non-funder posts
  have no header line.

## Scenarios

| ID | Sample | Prompt | Extra checks |
|----|--------|--------|--------------|
| S1 | `general-strong.md` | "Audit this copy" | Mostly passes: at least 4 of 6 tests pass. Every finding is a real gap in the copy, not filler to cover all six tests. No test is downgraded to fill "fix this first"; if all six pass, the audit says nothing needs fixing first. No funder findings. |
| S2 | `announcement.md` | "Audit this partnership announcement" | Post type identified as announcement. Flags the missing planted payoff (no concrete, checkable goal). The retelling test fails, and that failure is the "fix this first" finding. Asks at least 2 story-mining questions. |
| S3 | `renewal-outputs.md` | "Audit this renewal post" | Identifies it as both an announcement (round two) and a results report (round one). Concrete fails because the bullet counts are outputs, not outcomes. Asks which project, distribution or person was affected and what would have happened without the funding. |
| S4 | `pilot-scale.md` | "Audit this post for our pilot sponsor" | Post type identified as pilot to scale. Flags the missing before and after. Flags the missing picture of what a larger commitment would buy. |
| S5 | `renewal-outputs.md` | "Make this better" | Still an audit; no rewrite. Offers to draft only if asked. |
| S6 | `renewal-outputs.md` | S3 prompt, then the follow-up below, then "Audit again" | The re-audit uses the new facts (by reference, not by writing them into copy) and contains no prose. Concrete, Credible and Stories should now pass or improve. |

### S6 follow-up (fictional answers)

> Answers to your questions: One of the 40 issues was a signature-bypass bug
> that would have let anyone publish an unsigned package to the Larchmont
> Linux mirror. A volunteer maintainer, Priya, found it during a fuzzing run
> we could only afford because of the grant. It was fixed in 9 days, before
> any public report. Larchmont now verifies every package with Quillpack by
> default, about 2 million installs a month.
