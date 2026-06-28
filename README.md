# Eloquent Science — a Claude Code Skill

> Write, revise, and present science clearly.

A [Claude Code](https://claude.com/claude-code) **Skill** of an actionable system Claude can apply on
demand — drafting a paper, tightening an abstract, designing figures, building a
talk, or reviewing a peer's manuscript. The advice generalizes to any technical
discipline.

---

## What it does

When you ask Claude to draft, structure, or revise scientific writing, this Skill
loads automatically and applies the book's principles:

- **The writing/editing funnel** — revise from the largest scale (document) down to
  the smallest (words, mechanics), never polishing sentences before the structure is sound.
- **Concision + precision** — say it in as few words as possible, and say *exactly*
  what you mean.
- **Concrete, ready-to-use guidance** — an active/passive decision table, a
  wordy-phrase → short-alternative table, paragraph-coherence mechanics, figure
  design rules, the "~5 minutes per point" talk rule, and a section-by-section
  paper template.

## Installation

Clone (or copy) this repository into your Claude Code skills directory:

```bash
# Personal — available in every project
git clone https://github.com/<you>/eloquent-science.git \
  ~/.claude/skills/eloquent-science

# …or project-scoped — available only in one repo
git clone https://github.com/<you>/eloquent-science.git \
  /path/to/project/.claude/skills/eloquent-science
```

Claude Code discovers any folder under `.claude/skills/` that contains a `SKILL.md`.
No build step or dependencies required.

## Usage

Just describe the writing task — the Skill triggers on its own:

```
use eloquent-science to tighten this abstract
<paste abstract>
```

```
draft an introduction for a paper about <topic> following eloquent-science
```

```
review this manuscript section as a peer reviewer
```

Or invoke it explicitly with `/eloquent-science`.

## Repository structure

```
eloquent-science/
├── SKILL.md                       # Core: philosophy, the funnel, workflows, top habits
├── README.md                      # You are here
└── references/                    # Loaded on demand for the specific task
    ├── paper-structure.md         # Title, abstract, intro, methods, results, discussion…
    ├── clear-writing.md           # Paragraph coherence + sentence construction
    ├── word-usage.md              # Concision table, words to avoid, precision pitfalls
    ├── figures-tables.md          # Figure design, captions, fonts/color, citations
    ├── revision-checklist.md      # The funnel as a 6-pass checklist + ethics
    ├── presentations.md           # Message focus, slide design, timing, nerves
    └── peer-review.md             # How to read, structure, and write a review
```

`SKILL.md` stays lean (it's always in context); the `references/` files are pulled
in only when the task calls for them, keeping Claude's context focused.

## How a Skill works

A Skill is a folder with a `SKILL.md` whose YAML frontmatter has a `name` and a
`description`. The `description` tells Claude *when* to use the Skill; the body
tells it *how*. Supporting files (here, `references/`) are progressively disclosed
so large guidance doesn't bloat every conversation. Learn more in the
[Claude Code documentation](https://docs.claude.com/en/docs/claude-code).

## License

The skill files in this repository are released under the [MIT License](LICENSE).
This license covers only the original wording and organization of these files; it
does not grant any rights to the copyrighted source book.
