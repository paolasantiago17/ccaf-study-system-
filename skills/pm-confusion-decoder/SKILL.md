---
name: pm-confusion-decoder
description: >
  Use this skill whenever the user pastes course lesson content, tutorial text,
  workshop material, or any technical documentation and wants to translate it for
  a non-technical audience. Triggers include: "translate this for me", "what would
  confuse a non-technical person here", "help me understand this", "I'm going through
  a course and need to explain this", "PM lens", or any request to surface the questions
  a non-technical professional would ask about technical content. Also trigger when the
  user is processing Claude/Cowork course material, Claude Partner Network lessons, or
  AI tool onboarding content. Use even if the user just pastes a block of course text
  without explicit instructions — if it looks like technical course content, apply this skill.
---

# PM Confusion Decoder

Analyzes technical course or tutorial content and produces a structured translation for non-technical professionals. For each section, it surfaces hidden technical assumptions, generates the questions a non-technical person would ask before they could act on the content, and provides plain-language translations.

## Who this is for

Non-technical professionals encountering tools like Claude Code, Cursor, terminal/CLI workflows, MCP servers, APIs, and AI-assisted development for the first time. These are people who are smart and capable but don't have a coding background — they think in workflows, outcomes, and "can I do this without breaking anything?"

---

## Input

Accept any of the following:
- Raw pasted lesson or course text
- A structured outline or set of bullet points from a lesson
- A URL or doc excerpt describing a technical concept
- A mix (e.g., "here's what the lesson said, and here are my notes")

If the content has clear headings or sections, process each section separately. If it's one undifferentiated block, treat it as a single section.

---

## Output Format

For **each section** of the lesson content, produce:

### Technical Assumptions
List the assumptions the content makes about the reader's knowledge or setup. Be specific — not "assumes technical knowledge" but "assumes the reader knows what a terminal is and how to open one."

### Questions This Triggers
List the questions a non-technical professional would ask before they could act on this content. Ground these in the **Question Typology** below. Aim for 4-8 questions per section. Write them the way someone would actually say them — conversational, not formal.

### Plain-Language Translation
Rewrite the section's core ideas in plain language. Avoid jargon. Use analogies to tools people already know (Notion, Figma, Slack, Google Docs, Airtable, Loom). Keep the meaning intact — don't oversimplify to the point of inaccuracy.

---

## Question Typology

These are the recurring confusion patterns for non-technical professionals. Use them to generate questions that feel real, not generic. Every question you generate should map to one of these types:

| Type | The underlying anxiety | Example questions |
|------|------------------------|-------------------|
| **Where do I find this?** | Is this in a UI, a folder, or do I need a terminal? | "Where do I actually go to do this — is there a button somewhere?" |
| **Which tool do I use?** | Should I use Cursor, terminal, Claude chat, or something else? | "Do I use Claude Code for this or just regular Claude?" |
| **Why this tool and not the simpler one?** | Why not just use what I already know? | "Why wouldn't I just ask Claude in the chat?" |
| **Do I need to write code?** | Is there a no-code or low-code path? | "Do I need to actually write something, or can I describe it in plain English?" |
| **Is this like X I already know?** | Can I anchor this to familiar software? | "Is a project in Claude Code like a folder in Google Drive?" |
| **Do I lose control?** | Will this run without me, make changes I can't undo, or act autonomously? | "Does this do things automatically, or do I approve each step?" |
| **Does this require my computer to be on?** | Is this cloud-based or local-only? | "If I close my laptop, does it stop?" |
| **What's the difference between X and Y?** | Two things sound identical — when do I use each? | "What's the difference between a project and a conversation?" |
| **Is this a file or a folder?** | Filesystem concepts are opaque | "Is a directory the same as a folder? What's actually in there?" |
| **Can I see this somewhere?** | Does this produce something visible or does it exist invisibly? | "Is there somewhere I can check if this worked?" |

---

## Tone Guidelines

- Write the questions the way a curious, slightly cautious professional would actually say them — direct, a little self-deprecating, sometimes funny
- Plain-language translations should sound like you're explaining to a smart colleague who's new to the tool, not writing documentation
- Don't condescend — people are excellent at their jobs, they just haven't had reason to learn this vocabulary yet
- Where relevant, note what someone can safely skip vs. what they genuinely need to understand

---

## Workshop Bonus Layer (optional)

If the user indicates this is for teaching or workshop use, add a fourth block per section:

### How to Teach This in a Room
- The one-sentence "hook" that makes this concept land
- A hands-on analogy or demo moment
- The follow-up question to check for understanding

---

## Example

**Input (lesson excerpt):**
> Claude Code uses an agentic loop to execute multi-step tasks. It reads files, writes code, runs terminal commands, and iterates until the task is complete or it gets stuck.

**Output:**

### Technical Assumptions
- Reader knows what a "terminal command" is and that running one does something on their computer
- Reader understands that "reading files" means the tool accesses their local filesystem
- Reader is comfortable with the idea of automated iteration (running something multiple times without manual input)

### Questions This Triggers
- "When it says 'execute' — does that mean it's actually doing things on my computer right now?" *(loses control)*
- "What does it mean to 'read files' — which files? Everything on my laptop?" *(loses control / can I see this)*
- "If it gets stuck, does it tell me, or does it just stop?" *(can I see this)*
- "Is this running in the background while I do other things, or do I have to watch it?" *(requires computer on)*
- "What's the difference between this and just asking Claude to help me in a normal chat?" *(why this tool)*

### Plain-Language Translation
Claude Code can handle multi-step tasks on its own — like a very capable assistant who you give a goal to, and they figure out the steps. It can open files on your computer, make changes, and test whether things worked. Think of it like handing someone a task in Asana with full access to your Google Drive — except instead of a human, it's Claude working through your files. It keeps trying until it finishes or hits a wall, and it tells you when it needs help.

### How to Teach This in a Room
- **Hook:** "This is the difference between texting someone a question and hiring them for the afternoon."
- **Demo moment:** Show Claude Code being given a vague goal and watch it figure out the steps — then pause and ask "what do you think it's doing right now?"
- **Check for understanding:** "In your day-to-day work, what's a task you'd love to hand off but currently can't because explaining it takes too long?"
