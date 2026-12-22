# Talk About Us

> "They have to be able to talk about us without us." - Anil Dash

<img src="images/featured.jpeg" alt="Microphone" width="600">

A skill that helps you audit content for shareability using [Anil Dash's framework](https://www.anildash.com/2025/12/05/talk-about-us-without-us/). Ensure your website copy, SEO descriptions, and marketing content are so clear and compelling that others can share them authentically in your absence.

**Supported platforms:** Claude Code, Codex, OpenCode, ChatGPT

## Two Audits

This plugin ships two skills. Use either one, or both on copy that matters.

| Skill | Asks | Reach for it when |
|-------|------|-------------------|
| `talk-about-us` | Can others explain your work authentically without you there? (Anil Dash's four shareability tests) | Homepages, About pages, SEO titles and descriptions, copy full of jargon or platitudes |
| `made-to-stick` | Will people remember and retell it? (The six principles from Chip and Dan Heath's *Made to Stick*) | Blog posts and announcements, especially funding, partnership, renewal and pilot posts the funder needs to retell internally |

`made-to-stick` presents ranked findings and asks for the specifics it needs.
It doesn't rewrite your copy unless you ask it to, and it never invents facts.
See [Made to Stick Audit](#made-to-stick-audit) below.

## About

- **Framework:** Created by [Anil Dash](https://www.anildash.com/) - [read the original article](https://www.anildash.com/2025/12/05/talk-about-us-without-us/)
- **Skill implementation:** [Olaf Alders](https://github.com/oalders)
- The motivation: [my blog post](https://www.olafalders.com/2026/01/15/can-others-explain-my-work-without-me/)
- **Status:** Unofficial implementation - Anil Dash is not affiliated with or responsible for this project

This is an independent implementation created to make Anil's shareability framework easily accessible in AI coding assistants. All credit for the framework and principles goes to Anil Dash. Bug reports and issues should be directed to this repository, not to Anil.

## What This Does

This plugin provides a systematic audit framework for content, applying four critical tests:

1. **The Absence Test** - Can someone authentically explain this when you're not there?
2. **The Distinctiveness Test** - Does this say what only YOU can say?
3. **The Emotional Resonance Test** - Is this emotionally gripping or comprehensively technical?
4. **The Values-First Test** - Are values embedded in how people naturally discuss this?

## Real-World Example

Here's a small snippet of what the audit found when analyzing https://prettygoodping.com, a monitoring service:

**❌ The Absence Test: FAIL**

Current messaging was too technical: "Monitor SSL/TLS & Domain Expiry, Uptime, and Server Ping"

Problem: Heavy jargon that no one would naturally use when recommending the service. It requires technical knowledge to understand and isn't conversational.

**✅ Recommended Fix:**

**Before:**
> "Monitor SSL/TLS & Domain Expiry, Uptime, and Server Ping"
> "PrettyGoodPing [Beta] is a configurable dashboard for web developers"

**After:**
> "Sleep better knowing your sites are being watched"
> "We monitor your SSL certificates, domains, and uptime - and email you before things break. It's pretty good at it."

*[See the complete audit below](#complete-example-audit)*

## Installation

### Claude Code

```bash
# Add the marketplace
claude plugin marketplace add oalders/talk-about-us

# Install the plugin
claude plugin install talk-about-us@talk-about-us
```

### Codex

Tell Codex:

> Fetch and follow instructions from https://raw.githubusercontent.com/oalders/talk-about-us/main/.codex/INSTALL.md

Or see [docs/README.codex.md](docs/README.codex.md) for manual installation.

### OpenCode

Tell OpenCode:

> Fetch and follow instructions from https://raw.githubusercontent.com/oalders/talk-about-us/main/.opencode/INSTALL.md

Or see [docs/README.opencode.md](docs/README.opencode.md) for manual installation.

### ChatGPT

Paste the contents of [talk-about-us SKILL.md](skills/talk-about-us/SKILL.md) or [made-to-stick SKILL.md](skills/made-to-stick/SKILL.md) into a ChatGPT conversation to use that audit. New Custom GPT creation is currently unavailable on personal accounts; availability in managed workspaces varies. See [OpenAI's GPT guide](https://help.openai.com/en/articles/8554397-creating-and-editing-gpts) and [detailed ChatGPT instructions](docs/README.chatgpt.md).


### Local Development

Clone and test locally:

```bash
git clone https://github.com/oalders/talk-about-us.git
cd talk-about-us
claude --plugin-dir .
```

## Usage

Once installed, the Talk About Us skill becomes available to Claude Code. Claude will automatically invoke this skill when you're:

- Reviewing website copy, About pages, or feature descriptions
- Writing SEO titles and meta descriptions
- Auditing marketing content before publication
- Refining messaging that feels generic or jargon-heavy

### Example

```
You: Review the copy on our homepage for shareability

Claude: [Automatically uses the talk-about-us skill]
I'll audit your homepage copy using Anil Dash's shareability framework...

[Performs the four tests and provides specific feedback]
```

You can also explicitly request it:

```
You: Use the shareability audit on this paragraph: "We're passionate about innovation..."

Claude: [Applies the framework and suggests improvements]
```

The plugin works with both local content and live URLs:

```
You: Use the talk about us test to audit the content on the front page of https://www.prettygoodping.com/

Claude: [Fetches the URL and applies the shareability framework to the page content]
```

## What Makes Content Shareable?

Content passes the shareability test when:

- A community member can naturally explain it without you present
- It's distinctive - not a platitude any competitor could claim
- It leads with emotional resonance, not technical details
- Values are embedded in the natural language people use

## Complete Example Audit

Below is the full audit of PrettyGoodPing's front page, demonstrating all four tests:

---

### Talk About Us Audit: PrettyGoodPing

> **Content Summary**
>
> The front page presents PrettyGoodPing as a monitoring dashboard for web developers, focusing on SSL/TLS certificates, domain expiry, server ping, and uptime checks. The messaging is technical and feature-focused.
>
> ---
>
> **❌ 1. The Absence Test: FAIL**
>
> "Can someone authentically explain this when I'm not there?"
>
> Current messaging:
> - "Monitor SSL/TLS & Domain Expiry, Uptime, and Server Ping"
> - "PrettyGoodPing [Beta] is a configurable dashboard for web developers"
>
> Issues:
> - Heavy jargon: "TLS/SSL," "domain registrations," "server uptime," "URL availability"
> - No one would naturally say this when recommending the service
> - Requires technical knowledge to understand what's being offered
> - Very formal, not conversational
>
> What someone might actually say: "It's a tool that watches your website stuff and emails you before things break" - but the current copy doesn't enable this kind of natural explanation.
>
> ---
>
> **❌ 2. The Distinctiveness Test: FAIL**
>
> "Does this say what only WE can say?"
>
> Generic phrases that any competitor could use:
> - "configurable dashboard for web developers"
> - The feature list (SSL, domain, ping, uptime) is standard for monitoring tools
> - "optional email alerts" - not distinctive
>
> What IS distinctive:
> - The name "PrettyGoodPing" has personality (modest, unpretentious)
> - Specific limits (25 certs, 5 domains) are concrete
> - "Built with Perl" goes against the grain
>
> Problem: The distinctive personality suggested by the name isn't carried into the copy. The messaging could belong to any monitoring service.
>
> ---
>
> **❌ 3. The Emotional Resonance Test: FAIL**
>
> "Is this emotionally gripping or comprehensively technical?"
>
> Current approach: Comprehensively technical
> - Lists features and limits without explaining why you should care
> - No connection to the pain point (expired certs breaking your site, surprise downtime)
> - No emotional benefit (peace of mind, sleeping soundly, avoiding embarrassment)
> - Missing the "what problem does this solve" narrative
>
> Missed opportunities:
> - The anxiety of discovering an expired SSL cert at 3am
> - The relief of proactive monitoring
> - The embarrassment of users seeing security warnings
> - The simplicity of "set it and forget it"
>
> ---
>
> **❌ 4. The Values-First Test: FAIL**
>
> "Are values embedded in how people naturally discuss this?"
>
> The name suggests values: "Pretty Good" implies modesty, pragmatism, honesty (not overpromising "amazing" or "ultimate" monitoring)
>
> The copy suggests different values: Technical precision, comprehensiveness, feature completeness
>
> Disconnect: The personality and values aren't woven into the language. There's an opportunity to embrace the "pretty good" ethos - reliable, unpretentious, does what it says on the tin.
>
> ---
>
> **Recommendations**
>
> 1. **Lead with the problem/emotion, not features**
>
>    ❌ "Monitor SSL/TLS & Domain Expiry, Uptime, and Server Ping"
>    ✅ "Never wake up to an expired SSL certificate again"
>    ✅ "Your sites are being watched, so you can sleep"
>
> 2. **Use natural, shareable language**
>
>    ❌ "configurable dashboard for web developers focused on monitoring TLS/SSL certificates"
>    ✅ "A pretty good way to know when your website stuff is about to expire"
>    ✅ "We'll email you before your SSL certs, domains, or servers go sideways"
>
> 3. **Embrace the personality from your name**
>
>    The "PrettyGoodPing" name is brilliant - modest, honest, approachable. Carry that through:
>    - "We're not fancy, but we're reliable"
>    - "Does what it says, and does it pretty well"
>    - "Simple monitoring that actually works"
>
> 4. **Make it repeatable**
>
>    Test: Can someone explain this at a meetup without sounding robotic?
>
>    ❌ Current: "It's a configurable dashboard for monitoring TLS/SSL certificates, domain registrations, server uptime, and URL availability"
>
>    ✅ Better: "It watches your SSL certificates and domains, and emails you before they expire. Pretty straightforward."
>
> 5. **Show concrete value, not just features**
>
>    Instead of listing emoji-decorated features, try:
>    - "25 SSL certificates watched 24/7"
>    - "Email alerts 10 days before disaster strikes"
>    - "Because finding out your cert expired from an angry user email is the worst"
>
> ---
>
> **Specific Rewrite Suggestions**
>
> Hero Section (current):
> > "Monitor SSL/TLS & Domain Expiry, Uptime, and Server Ping"
> > "PrettyGoodPing [Beta] is a configurable dashboard for web developers"
>
> Hero Section (suggested):
> > "Sleep better knowing your sites are being watched"
> > "We monitor your SSL certificates, domains, and uptime - and email you before things break. It's pretty good at it."
>
> Feature Section (current):
> > 🔒 TLS/SSL Cert Expiry
> > 🌐 Domain Name Expiry
>
> Feature Section (suggested):
> > 🔒 Never miss an SSL renewal - We'll bug you 10 days before it expires
> > 🌐 Your domain won't disappear - 3 weeks warning before expiry
>
> ---
>
> **Summary Score: 0/4 Tests Passed**
>
> The content is technically accurate but fails all four shareability tests. It's jargon-heavy, generic, emotionally flat, and doesn't embody the personality suggested by the excellent brand name.
>
> **Key insight:** You have a distinctive, personable name ("PrettyGoodPing") but corporate, generic copy. Let the personality shine through in the messaging.
>
> ---

## Made to Stick Audit

The `made-to-stick` skill checks copy against six principles: Simple,
Unexpected, Concrete, Credible, Emotional and Stories. For funding posts, it
also identifies the post type (announcement, results/renewal, or pilot → scale)
and reports one check up front: **could the champion inside the funder retell
this in thirty seconds, in a budget meeting, and make the case for the next
round?** If not, that is the first thing to fix.

It returns findings and questions, not a rewrite. Ask for a draft only if you
want one.

```
You: Audit this renewal post with made-to-stick
```

### Example (fictional)

An excerpt from a renewal post:

> We're pleased to share that the Harbor Security Fund has renewed its grant
> to Quillpack, the package-signing toolkit used by several Linux
> distributions, for a second year. [...] Over the past twelve months we:
> closed 40 security-related issues, shipped 3 major releases, published 12
> blog posts [...]. The second round will let us continue this important work.

An excerpt from the audit:

> **Header:** Results/renewal *and* Announcement. Retelling test: fail.
>
> **Fix this first (retelling test).** In a budget meeting, the champion
> at Harbor can say only "they got funded and were busy." Every item in the
> bullet list is an activity count, not an outcome.
>
> **Ranked findings**
> 1. *Concrete: fail.* "closed 40 security-related issues" measures effort.
>    Say what those issues would have allowed if they'd stayed open, and who
>    was exposed.
> 2. *Stories: fail.* No person, project or incident appears. Pick one case:
>    what was at risk, what would have happened, what happened instead.
> 3. *Announcement check: fail.* "continue this important work" plants no
>    checkable goal for round two.
> 4. [...]
>
> **Questions for you**
> - Of the 40 issues, did any matter in particular? What could an attacker
>   have done if it had stayed open?
> - Which distributions use Quillpack? Can they be named?
> - What will be true by the end of round two, and by when?

Once you answer, it re-audits using your facts. It still won't write the
post unless you ask.

## Credits

Framework developed by [Anil Dash](https://www.anildash.com/). Read the original article: [They have to be able to talk about us without us](https://www.anildash.com/2025/12/05/talk-about-us-without-us/) (December 5, 2025)

The `made-to-stick` skill is based on the principles in Chip Heath and Dan Heath, *Made to Stick: Why Some Ideas Survive and Others Die* (Random House, 2007). It is an unofficial summary in our own words. The authors are not affiliated with this project.

## License

MIT License - see [LICENSE](LICENSE) file for details.

## Contributing

Found a way to improve the audit framework? Suggestions welcome! Please open an issue or submit a pull request.

## Image Attribution

Header image: <a href="https://www.flickr.com/photos/28687472@N05/9434755558" target="_blank">Microphone</a> by <a href="https://www.flickr.com/photos/28687472@N05" target="_blank">drestwn</a> is licensed under <a href="https://creativecommons.org/licenses/by/2.0/?ref=openverse" target="_blank">CC BY 2.0</a>.
