# technical-intake

## What it does and who uses it

A Claude skill that turns a vague software idea into a developer-ready specification, in one
conversation. It is a set of instructions for Claude, not an app: there is no code to run and nothing
to host.

It runs a structured 25-question adaptive interview (five rounds of five) with a non-technical
client, silently calibrates to their technical literacy, watches for goal drift, and produces five
outputs:

1. **Technical Specification**: a markdown document with a screen inventory and a user flow map.
2. **Implementation Prompt**: a paste-ready prompt for LLM code generation.
3. **React/HTML UI Mockup**: a working visual skeleton of the primary user flow. Opt-in.
4. **Tool Recommendations**: a ranked, personalised Claude ecosystem setup for the project.
5. **Project Style**: a custom Claude style tuned to the project's communication needs.

**Domains:** web apps and SaaS, mobile, automation and bots, data pipelines and dashboards.

Who uses it: developers, consultants and agencies turning client conversations into a build plan. It
triggers on phrases such as "I want to build something", "help me scope this", "my client needs a
build plan" and "I have an app idea".

Author: Oleg Strutsovski, [cyrillical00](https://github.com/cyrillical00).

| Principle | In practice |
|-----------|------------|
| Infer, don't interrogate | Never ask "what stack?"; earn the recommendation |
| Speak their language | 4 vocabulary tiers, silently applied |
| One idea per question | Multi-part questions mean multi-part confusion |
| Gate the output | Nothing generates until scope is locked |
| Summaries build trust | Every round ends with a client-correctable reflection |

## How it connects to other repos

None. The skill calls no service of its own. During an interview it uses whatever web search tool the
Claude environment offers, at the end of each round; with none available it works from the reference
files and marks research-dependent fields as unverified.

## Run

```
SKILL.md                          # The skill: execution protocol, card rendering, UX rules
references/
  domain-probes.md                # Domain-specific deep-dive questions (e-commerce, SaaS, etc.)
  stack-defaults.md               # Tech stack inference rules by domain and tier
  security-probes.md              # Compliance flags, risk pattern library (HIPAA, PCI, SOC 2)
  ui-patterns.md                  # Design reference mappings (Notion, Linear, Stripe, etc.)
  spec-template.md                # Output 1: Technical Specification template
  impl-prompt-template.md         # Output 2: Implementation Prompt template
  mockup-rules.md                 # Output 3: React/HTML Mockup rendering rules
  tool-recommendations.md         # Output 4: Claude tool recommendation logic
  style-template.md               # Output 5: Project Style generation template
  cache-strategy.md               # Developer reference: API caching for programmatic use
```

You need a Claude environment that supports skills and offers the `show_widget` tool: `SKILL.md`
renders every question, summary and scope lock as a card with it, and never as plain text. Nothing
needs installing or signing in beyond that.

**As a skill in Claude Code.** Clone this repo into your personal skills folder (needs `git`):

```bash
git clone https://github.com/Method-Communications/technical-intake.git ~/.claude/skills/technical-intake
```

**As a skill in the Claude apps.** Add it as a custom skill by uploading a zip whose top level is the
skill folder, `technical-intake/`, holding `SKILL.md` and `references/`.

**Manual.** Paste the contents of `SKILL.md` as a system prompt. Load reference files on demand as the
interview progresses; the Reference Files table in `SKILL.md` says when to load each one. In a chat
without `show_widget` the cards cannot render, so expect to adapt the card protocol.

How to tell it works: start a new conversation and say "I have an app idea". Claude should begin the
intake interview with its first round of questions instead of answering in general terms.

## Test

There are no automated tests. To check a change, run one interview end to end in a Claude
environment with the changed skill installed, and confirm each round ends with a summary the client
can correct and that the outputs generate once scope is locked. The mockup is offered, not
automatic: it generates only when the client accepts, and a decline is noted in the spec instead.
The Pre-Flight Checklist in `SKILL.md` lists what must be true before any output generates, and a
change to the interview should still satisfy it.

No CI runs on pull requests apart from Dependabot's auto-merge workflow for its own update PRs.

## Deploy

This repo deploys nothing. A change reaches people when they install or update the skill: `git pull`
in a clone under `~/.claude/skills/`, or a fresh upload in the Claude apps. To roll back, revert the
change on `main` and update the same way.

## Secrets and config

None. The skill reads no settings and needs no keys. `references/cache-strategy.md` describes prompt
caching for developers who build a programmatic integration around the skill; such an integration
brings its own API credentials, and none belong in this repo.

## One-off scripts

None.
