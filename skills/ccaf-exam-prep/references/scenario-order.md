# Recommended Scenario Study Order

## The order (not what the guide says)

The exam guide lists scenarios 1 through 6 sequentially. **Do not study them in that
order.** The recommended order builds your mental model progressively — each scenario
you study makes the next one easier to understand.

| Step | Scenario | Why this order |
|------|----------|---------------|
| 1st | Scenario 1 | Most concrete. Every company has tried to automate customer support. You already know what this problem looks like. Start here. |
| 2nd | Scenario 3 | Multi-agent research builds directly on Scenario 1. Same concept (agents completing tasks), now with multiple agents coordinating. |
| 3rd | Scenario 6 | Now you understand data storage and pipelines — what happens to the output agents produce, and how systems stay in sync. |
| 4th | Scenario 5 | Developer productivity. Now that you understand what agents do and where data goes, you can understand how they make dev teams faster. |
| 5th | Scenario 2 | Claude Code. This is the hardest and most technical scenario. Do it last, after you've built context from the others. Going here first is a trap. |

## Why not go 1, 2, 3, 4, 5?

Because Scenario 2 (Claude Code) is extremely technical. Most non-technical people who
start there get stuck and lose momentum. The recommended order gets you to a 70-80%
understanding of the exam before you ever touch the hardest scenario.

This is actually a professional instinct: you sequence work by dependencies and risk,
not by the number on the ticket. If you wouldn't start a sprint by tackling the
riskiest ticket with no context, don't start your exam prep that way either.

## How to study each scenario

For each scenario, in this order:

1. **Understand the business problem** — what company pain is this scenario solving?
2. **Read the task statements** — now that you know the problem, the tasks make sense.
3. **Learn the vocab** — terms that were abstract before now have context.
4. **Do the sample questions** — apply the 4-option framework (right answer /
   temporary fix / decoy A / decoy B).
5. **Build the exercise** — actually set up or sketch the thing the scenario describes.

## Scenario 1 in detail (start here)

**The business problem:** When LLMs first appeared, every company immediately wanted
to replace their customer support and success teams. The scenario is about how you
actually build an AI agent that handles customer inquiries at scale — reliably,
without losing context, without going rogue.

**Why it's first:** You've dealt with customer feedback, support tickets, and CS
escalations. This is familiar territory. Start confident.

**The trap questions look like:** "Should we add more steps to the agent's workflow?"
The right answer almost always favors reliability and traceability over adding
complexity. Temporary fixes usually involve patching symptoms (adding retry logic
without fixing root cause). Decoys usually solve a different problem entirely.

## Scenario 2 last (Claude Code)

**The business problem:** How do you make an entire engineering organization more
productive using Claude Code — at team scale, not just individual scale?

**Why it's last:** This scenario deals with developer workflows, multi-agent coding
systems, and team-level AI orchestration. It requires context from all the other
scenarios to make sense.

**When you get there:** Prompt Claude with "I understand Scenarios 1, 3, 6, and 5.
Now explain Scenario 2 in terms of what I already know about multi-agent systems
and data pipelines."
