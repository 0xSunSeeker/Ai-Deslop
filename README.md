# Ai-Deslop

A [Claude Code](https://claude.com/claude-code) skill that strips AI tells from any text using a deterministic 60-rule checklist — without touching your facts, claims, or voice.

Cover letters, cold emails, LinkedIn posts, blog articles, landing page copy: if it reads like ChatGPT wrote it, `/deslop` fixes how it's phrased and tells you exactly what it changed and why.

## What it catches

The checklist targets the patterns that make text feel machine-written:

- **Structure tells** — "It's not X, it's Y" negation mirrors, fragment cascades ("No hashtags. No celebrities."), aphorism closers, "In conclusion" endings
- **Rhythm tells** — uniform sentence lengths, cloned grammar, comma pileups, pronoun-start runs
- **Vocabulary tells** — delve, leverage, seamless, robust, game-changing, "plays a crucial role", "at the end of the day", empty intensifiers
- **Density tells** — adjective chains, abstract noun stacks, lists of three abstractions
- **Punctuation tells** — em-dash overuse, semicolon joins

Every fix cites a rule number, and three rules protect your writing: never alter facts or quotes (Rule 59), preserve concrete idiosyncratic voice lines (Rule 58), and never invent numbers to fill a vague claim (Rule 57 — it flags instead).

## Example

**Before:**

> It's not just a productivity tool — it's a game-changing platform that empowers teams to seamlessly navigate the modern workflow landscape. No installs. No onboarding. Just results.

**After:**

> Teams use it to plan and ship work in one place, with nothing to install and no onboarding.

## Install

Requires [Claude Code](https://claude.com/claude-code).

```bash
git clone https://github.com/0xSunSeeker/Ai-Deslop.git ~/.claude/skills/deslop
```

Or download just the skill file:

```bash
mkdir -p ~/.claude/skills/deslop
curl -o ~/.claude/skills/deslop/SKILL.md \
  https://raw.githubusercontent.com/0xSunSeeker/Ai-Deslop/main/SKILL.md
```

That's it — no build step, no dependencies. The skill installs for your user account and works in every project.

## Use

In any Claude Code session:

```
/deslop <paste your text>
```

Claude will also invoke it on its own when you say things like "make this sound less AI", "humanize this", or "remove the AI tells".

### What you get back

1. The rewritten text
2. A list of judgment calls made — what was cut, why, and anything you may want to reverse
3. A verification pass confirming the rewrite didn't reintroduce the patterns it removed

## How it works

The entire skill is one file: [SKILL.md](SKILL.md). It defines 60 numbered rules across eight categories (structure, rhythm, layout, punctuation, openers, word bans, density, verification), a required process (scan → rewrite → verify → report), and a red-flag list that stops the model from "re-slopping" — fixing a pattern by producing a different pattern.

Because the rules are deterministic and cited by number, the output is auditable: you can see which rule fired on which sentence and reverse any call you disagree with.

## License

MIT — see [LICENSE](LICENSE).
