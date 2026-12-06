<p align="center"><img src="assets/social-preview.png" alt="stuck-protocol: Freeze a stuck task, diagnose it cheaply, then re-plan once or park it." width="100%"></p>

# stuck-protocol

**Freeze a stuck task, diagnose it cheaply, then re-plan once or park it.**

A Claude Code skill for the moment an agent keeps retrying the same thing. The first rule is to stop: no more attempts at the stuck item. Then it writes a three-line snapshot, has one cheap sub-agent classify the stall (looping, blocked, or slow but progressing), and routes to exactly one outcome: re-plan once, park with a note, or continue with a fixed extra time budget.

Bounded by design: one re-plan per item, ever. A second stall after a re-plan means park, no debate.

## Install (Claude Code)

Copy the file into your skills directory. Claude Code loads it by its description, so you can also call it by name.

```bash
# all projects
mkdir -p ~/.claude/skills/stuck-protocol
cp SKILL.md ~/.claude/skills/stuck-protocol/SKILL.md

# one project only
mkdir -p .claude/skills/stuck-protocol
cp SKILL.md .claude/skills/stuck-protocol/SKILL.md
```

On Windows PowerShell: `New-Item -ItemType Directory -Force $HOME\.claude\skills\stuck-protocol`, then copy `SKILL.md` into it. Restart Claude Code, then run `/stuck-protocol` or describe the situation in the skill's description.

## The three verdicts

| Verdict | Meaning | Route |
|---|---|---|
| LOOPING | Same action repeated, no new information | Re-plan once, naming the broken assumption |
| BLOCKED | Missing input, permission or resource | Park with what is missing |
| SLOW-BUT-PROGRESSING | Real forward motion, item sized wrong | Continue with a hard new time budget |

## Before and after

**Without the skill**

> A build step fails. The agent changes a flag, retries, changes another flag, retries. Forty minutes and 30 tool calls later, the same error is on screen.

**With the skill**

> On the second identical failure Claude freezes and writes the snapshot: done-when, 3 attempts, "nothing changed between attempts". The diagnoser returns LOOPING: the loop keeps trusting that the package is installed. One re-plan removes that assumption (check the install first). It fails on a missing credential, so the item is parked with "needs an API key from you" and the run moves on.

## Why Sun Tzu?

> "There is no instance of a country having benefited from prolonged warfare."
> Sun Tzu, *The Art of War*, ch. II, "Waging War" (Lionel Giles translation, 1910)

A long fight against the same wall costs more than any single defeat. Stop early, change the plan, or withdraw.

## Topics

`claude-code`, `claude-skills`, `ai-agents`, `agent-skills`, `debugging`, `agentic-workflows`, `sun-tzu`

## More from AI Suntzu

- [open-firecrawl](https://github.com/ai-suntzu/open-firecrawl): a self-hosted web scraper and search server, built so agents stop burning API credits.
- [agentic-crew](https://github.com/ai-suntzu/agentic-crew): the LLM Council with hands, tools and work zones: plan, build and review as separate steps.

## License

MIT. See [LICENSE](LICENSE).
