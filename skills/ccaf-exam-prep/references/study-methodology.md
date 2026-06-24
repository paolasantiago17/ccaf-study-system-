# Study Methodology

## The study sequence

Do these in order. Skipping ahead feels faster; it isn't.

| Step | Activity | Why |
|------|----------|-----|
| 1 | Scenarios (business understanding) | You need context before anything else makes sense |
| 2 | Task statements | With context, these become clear instead of cryptic |
| 3 | Vocabulary | Terms land when you already understand what problem they're solving |
| 4 | Sample questions | Now you can apply the 4-option framework with understanding |
| 5 | Practice exam | Take it, score it, identify gaps — don't panic at the number |
| 6 | Build the exercises | Doing the thing beats reading about the thing |

## Why vocab is third, not first

If you start with vocab, you're memorizing definitions for words that have no context.
"Retryable" means nothing until you understand why an agent might need to retry a step.
Once you've been through Scenario 1, "retryable" is obvious — it's what you do when
the customer support agent hits an API timeout.

This is the same reason you'd read customer research before a technical spec.
Context first, details second.

## Setting up Claude as your tutor

Copy this setup prompt at the start of every study session:

```
I'm preparing for the CCA-F exam (Claude Certified Architect Fundamentals).
I am a non-technical [your role]. My background is in [your field].

When I ask you questions:
- Always explain technical terms in plain English first
- Give me a business analogy using [my background] when possible
- When I share a practice question, label each answer option as:
  right answer / temporary fix / decoy A / decoy B
  Then explain why each label fits

Ready? Let's start with Scenario [N].
```

## Working through a scenario

For each scenario, use these prompts in sequence:

**Step 1 — Business problem:**
```
Explain Scenario [N] to me like I'm a non-technical [role]. What company pain is this
solving? Why did this become one of the first things companies tried to do with LLMs?
```

**Step 2 — Task statements:**
```
Here are the task statements for Scenario [N]: [paste from exam guide].
For each one, tell me: what is it really asking me to be able to do?
Translate each into one sentence a [role] would say to their team.
```

**Step 3 — Vocabulary:**
```
I now understand what Scenario [N] is about. What are the 5-8 vocabulary terms
I most need to know for this scenario? Define each one, then give me a business
analogy for each.
```

**Step 4 — Practice questions:**
```
Here is a practice question from Scenario [N]: [paste question + 4 options].
Label each option: right answer, temporary fix, decoy A, or decoy B.
Then explain why. Use a [my background] analogy.
```

## Working through a question you got wrong

```
I got this question wrong: [paste question + options + the answer I chose].
The correct answer was [X]. I chose [Y].
Explain why [X] is right and [Y] is wrong. What was I missing?
What pattern should I look for to catch this type of question next time?
```

## Before the practice exam

Take the practice exam cold before you've done all your prep — just to see where you
land. Don't treat it as a final score; treat it as a gap analysis.

After the practice exam:
```
I scored [X] on the practice exam. I got questions wrong in Scenario [N] and [M].
Based on the recommended study order, what should I focus on next?
Give me a 3-day study plan.
```

## The 40-minute daily habit

If you're working on this alongside a full-time role:

| Day | Activity | Time |
|-----|----------|------|
| Monday | One scenario (business understanding + task statements) | 30-40 min |
| Tuesday | Vocab for that scenario | 20-30 min |
| Wednesday | Practice questions for that scenario | 30 min |
| Thursday | Next scenario | 30-40 min |
| Friday | Cumulative review / questions you got wrong | 20 min |

Five scenarios at this pace = ~3 weeks to exam-ready.
