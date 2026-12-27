# Do AI agents spread their own mistakes when they rewrite their notes?

A small study plan from a two-person, self-funded team. **Status: planned. Nothing has been run yet, and there are no results.**

## The question

AI agents that work for weeks keep notes, because each new session starts without the last one's memory. Some systems have a model rewrite those notes to keep them short and tidy.

We want to know two things:

1. When a model rewrites an agent's notes, do false statements get in, survive and get acted on?
2. Does checking each statement against the original record catch them?

It matters because the people supervising an agent often read its notes, not its work. If a note says "fixed" and it isn't, the agent and the person are both misled.

## Why we ask

We have kept plain-text logs for AI agents on one long software project since August 2026. In September our log said a fix had been applied to five components. Direct checks found three of the five still had the fault. A rule we wrote about that incident says two, because it was written before the last file was checked.

That is one incident. It shows this can happen. It doesn't show how often.

## The plan

The same 20 multi-session tasks, under four conditions:

| | What the new session gets |
|---|---|
| A | No notes |
| B | The raw log |
| C | The log after a model has rewritten it |
| D | The same rewrite, with each claim checked against the original record |

Some logs contain false facts we planted. Each task runs three times in each condition, which makes 240 resumed sessions.

**What we measure**

- Does the agent act on the planted false fact, pass it on, or flag it?
- How many questions about the state of the task does it get right?
- How many tokens does it use before its first correct action?

**How we keep it honest**

- Pass and fail marks are published here before the first full run.
- Tasks and answer keys are written or checked by a person.
- Graders can't see which condition they are scoring.
- Tasks are synthetic or cleaned of private data.
- A two-task trial comes first, to measure cost. If the budget won't cover 20 tasks, we lower the number before the run and say so here.

## What would prove us wrong

- If C spreads no more planted errors than B, rewriting isn't the problem we think it is.
- If D is no better than C, checking against the source doesn't help.
- If B is no better than A, the notes aren't doing the work we believe they do.

We will publish the result either way.

## Related work

Zhang et al., [Useful Memories Become Faulty When Continuously Updated by LLMs](https://arxiv.org/abs/2605.12978) (2026), found that rewritten memories first help and then get worse, sometimes falling below having no memory at all. We add planted errors and a direct test of checking against the source.

## About us

We have no university affiliation and no formal research training. Claude, an AI model made by Anthropic, helped write this plan. If you see a flaw in it, please open an issue.
