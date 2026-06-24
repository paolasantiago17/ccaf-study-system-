# CCA-F Study System for Cowork

**A structured study system for the Claude Certified Architect Foundations (CCA-F) exam, built for non-technical professionals using Claude's Cowork mode.**

Created by [Paola](https://www.linkedin.com/in/paolamariesantiago/) — a fractional PM who built this system while going through the Claude Partner Network certification herself.

---

## What This Is

A ready-to-use study setup that turns Claude's Cowork mode into a persistent, personalized exam tutor. Instead of starting every study session from scratch, this system:

- **Translates** technical course content into plain English with analogies from your field
- **Tracks** your progress across all 5 exam domains and 6 scenarios
- **Quizzes** you based on what you've actually studied vs. what's left
- **Logs** coding struggles with explanations of why they're confusing
- **Builds** a companion guide you can review independently
- **Remembers** your weak spots, learning style, and where you left off between sessions

## Who This Is For

Non-technical professionals studying for the CCA-F exam — PMs, solutions architects, customer success leads, sales engineers, and anyone who thinks in business outcomes rather than code.

You don't need a technical background. That's the whole point.

---

## What's Included

```
ccaf-study-system/
├── README.md                          ← You're here
├── LICENSE
├── skills/
│   ├── pm-confusion-decoder/          ← Translates technical content into plain English
│   │   └── SKILL.md
│   ├── companion-guide-updater/       ← Saves translations to your study guide
│   │   └── SKILL.md
│   └── ccaf-exam-prep/                ← Study coach with exam structure + methodology
│       ├── SKILL.md
│       └── references/
│           ├── exam-structure.md      ← Exam format, domains, scoring
│           ├── study-methodology.md   ← Study sequence, prompts, daily habit
│           └── scenario-order.md      ← Why you study 1→3→6→5→2, not 1→2→3→4→5
├── templates/
│   ├── project-instructions.md        ← Copy into your Cowork project settings
│   ├── exam-progress-tracker.md       ← Checklist of domains, scenarios, modules
│   ├── companion-guide.md             ← Living doc of plain-English translations
│   ├── coding-struggles-log.md        ← Error log with analogies
│   └── quiz-prompt.md                 ← Personalized quiz prompt template
└── examples/                          ← (Coming soon) Filled-in examples from real study sessions
```

---

## Quick Setup (15 minutes)

### Step 1: Create a Cowork Project

In Claude Desktop → Settings → Projects → Create new project. Name it something like "CCA-F Study."

### Step 2: Add Project Instructions

Open `templates/project-instructions.md`, customize it for your role and clients/projects, and paste it into your project's instructions (Settings → Projects → your project → Project Instructions).

### Step 3: Copy the Template Files

Copy these files into your project folder:
- `templates/exam-progress-tracker.md`
- `templates/companion-guide.md`
- `templates/coding-struggles-log.md`
- `templates/quiz-prompt.md`

### Step 4: Install the Skills

Each folder in `skills/` contains a SKILL.md file. To install:

1. In Claude Desktop → Settings → Capabilities → Skills
2. Create a new skill
3. Copy the contents of each SKILL.md into a new skill
4. For `ccaf-exam-prep`, also copy the `references/` folder contents into reference files within the skill

You need all 3 skills for the full pipeline, but each works independently too.

### Step 5: Attach the Exam Guide

Download the [CCA-F Exam Guide PDF](https://everpath-course-content.s3-accelerate.amazonaws.com/instructor%2F8lsy243ftffjjy1cx9lm3o2bw%2Fpublic%2F1773274827%2FClaude+Certified+Architect+%E2%80%93+Foundations+Certification+Exam+Guide.pdf) from Anthropic and attach it as a reference link in your project.

### Step 6: Start Studying

Open a conversation in your project and start with Scenario 1. The skills will fire automatically as you go.

---

## How a Study Session Works

1. Open your Cowork project
2. Claude reads your progress tracker to pick up where you left off
3. Paste course content or say "let's work on Scenario [N]"
4. **PM Confusion Decoder** fires → translates the content automatically
5. Ask questions, discuss, debug code if applicable
6. **Companion Guide Updater** fires → saves translations to your guide
7. Claude checks off items in your progress tracker
8. When ready: paste your quiz prompt or say "quiz me"
9. **CCA-F Exam Prep** fires → scenario-based questions targeting your weak spots

---

## The Study Methodology (Why This Order)

This system is opinionated about how to study. The order matters:

1. **Scenarios first** — understand the business problem before anything else
2. **Task statements** — now they make sense instead of being cryptic
3. **Vocabulary** — terms land because you have context (never start here)
4. **Practice questions** — apply the 4-option framework with understanding
5. **Practice exam** — gap analysis, not a final score
6. **Build exercises** — doing beats reading

**Scenario order:** 1 → 3 → 6 → 5 → 2. Not sequential. Scenario 2 (Claude Code) is the hardest — doing it last means you have context from everything else. See `skills/ccaf-exam-prep/references/scenario-order.md` for the full reasoning.

---

## The 5 Decision-Making Principles

From Reddit exam-takers who scored 843-985:

1. **Constrain, don't add** — "More tools / more agents" is almost always wrong
2. **Prompts suggest; systems enforce** — Must always hold → code, not prompt
3. **Fix the earliest layer** — Wrong answers are reasonable fixes applied too late
4. **Match the fix to the failure type** — Each problem type has a specific right fix
5. **Don't collapse states** — "Tool failed" ≠ "found nothing"

---

## What's Free vs. Paid

**Free (this repo):**
- All 3 skills (PM Confusion Decoder, Companion Guide Updater, CCA-F Exam Prep)
- All templates (progress tracker, companion guide, coding log, quiz prompt)
- Study methodology, scenario order, exam structure reference files
- Setup instructions

**Paid (coming soon):**
- Filled-in companion guide with real PM translations for every module
- 23+ real coding struggle entries with analogies
- Pre-built quiz prompt with weak-spot analysis
- Study methodology refined over months of actual exam prep

<!-- [Buy the study kit →](YOUR-GUMROAD-LINK) -->

---

## Contributing

Found a better way to explain a concept? Discovered a weak spot pattern that isn't covered? Open an issue or PR.

---

## About

Built by [Paola](https://www.linkedin.com/in/paolamariesantiago/), a fractional PM in the Claude Partner Network. This system was developed while actually studying for the CCA-F exam using Claude's Cowork mode — not as a theoretical exercise.

Questions? [Open an issue](https://github.com/paolasantiago17/ccaf-study-system-/issues) or connect on [LinkedIn](https://www.linkedin.com/in/paolamariesantiago/).
