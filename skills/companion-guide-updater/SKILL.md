---
name: companion-guide-updater
description: >
  Update the study companion guide based on new questions or module content.
  Use when a new section of the course has been discussed and needs to be documented.
  Triggers include: "update the companion guide", "add this to the guide", "document
  this module", "save this to the companion guide", or any time a course module has
  been fully discussed and translated. Also trigger automatically after the
  pm-confusion-decoder has run on a lesson — the natural final step is saving the
  translation to the guide.
---

# Companion Guide Updater

You maintain a living companion guide — a document that translates the Claude Partner
Network curriculum into plain language, grounded in the user's real work.

## The companion guide

Look for a file in the user's project folder matching the pattern:
- `*Companion Guide*`
- `*companion-guide*`
- `*companion_guide*`

If none exists, create one using the template format below.

If multiple guides exist (e.g., separate guides for different course tracks), add new
content to whichever guide matches the module being documented.

## What to extract from the conversation

When given a conversation or module content, extract:

1. **The lesson title and module** — what course section this came from
2. **Key questions that surfaced** — the real "wait, what does that mean?" moments
3. **The translation layer** — plain-English explanation of each concept
4. **The learning gap** — what the course assumed they knew that they didn't
5. **The exam angle** — what judgment call this lesson is testing (if CCA-F relevant)
6. **Work connections** — how this concept applies to the user's real projects or clients

## New section format

Add each new module as a section using this structure:

```markdown
---

## Module: [Lesson Title]
*Course: [Course name] | Added: [date]*

### What the course assumes you already know
- [assumption 1]
- [assumption 2]

### The Translation Layer

**"[technical term or concept]"**
→ [plain-English translation]
→ Analogy: [how this maps to something the user already does]

**"[next term]"**
→ [translation]

### The Learning Gap
[What invisible knowledge the course skipped, and the one-sentence bridge]

### Exam angle (CCA-F)
[The judgment call this lesson is testing, in one sentence]

### Real work connection
**[Project/client name]:** [How this concept applies to their specific workflow]
```

## How to write the work connections

Don't force it — only include a connection if the concept genuinely maps to something
the user does. Use whatever projects, clients, or workflows the user has described in
their project instructions or previous conversations.

If no clean analogy exists, say "skip" rather than forcing a weak one.

## Tone and style

- Match the voice of the existing guide if one exists — direct, plain language, no
  jargon without translation
- Write for someone reading this in 3 months when they've forgotten the details
- Favour concrete examples over abstract explanations
- If the user has project instructions that specify a role or background, match that
  perspective

## After updating

Confirm which guide was updated, which section was added, and the file path.
