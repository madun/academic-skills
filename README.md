# Academic Skills

A compact library of packaged AI skills for analyzing academic papers as a group.

This project contains `.skill` archives that define reusable workflows for literature intake, synthesis, methodology review, contradiction analysis, research-gap discovery, assumption testing, citation tracing, knowledge mapping, and plain-language explanation.

The skills are designed for situations where a user shares multiple academic papers and wants structured cross-paper analysis instead of isolated paper summaries.

## What This Project Is

Academic Skills is a set of prompt-driven research-analysis tools. Each `.skill` file is a packaged archive containing a `SKILL.md` instruction file with:

- a trigger description for when the skill should be used
- a step-by-step analysis process
- strict output formatting rules
- quality checks to keep the analysis evidence-based

The core idea is simple: when working with several papers, the assistant should read across the literature, compare claims, identify patterns, and surface useful structure instead of summarizing papers one by one.

## Who This Is For

This project is useful for:

- students preparing literature reviews
- researchers comparing papers in a field
- thesis and dissertation writers
- academic supervisors reviewing paper sets
- analysts turning dense research into clear summaries
- AI-agent builders who want reusable academic-analysis workflows

It is especially useful when the goal is to understand what a body of literature says collectively: where it agrees, where it conflicts, what it leaves unanswered, and why it matters.

## Included Skills

| Skill | Purpose |
|---|---|
| `intake-protocol.skill` | Creates an initial paper inventory, thematic clusters, and contradiction flags before deeper Q&A. |
| `knowledge-map-builder.skill` | Builds a structured map of the literature: central claim, supporting pillars, contested zones, frontier questions, and newcomer reading list. |
| `master-synthesis.skill` | Produces a concise cross-paper synthesis covering consensus, debates, strongest evidence, and the key open question. |
| `methodology-audit.skill` | Compares study designs, data sources, sample sizes, limitations, methodological patterns, and weakest methodology. |
| `contradiction-finder.skill` | Identifies genuine mutually exclusive claims across papers and diagnoses why they disagree. |
| `gap-scanner.skill` | Finds and ranks the most significant research gaps, including causes and paths to resolution. |
| `assumption-killer.skill` | Surfaces shared untested assumptions and explains what breaks if they are false. |
| `citation-chain.skill` | Traces how key concepts evolve, get challenged, and get refined across the paper set. |
| `so-what-test.skill` | Translates the literature into exactly three plain-language takeaways for non-experts. |

## How To Use

Import or install the `.skill` files into an AI environment that supports packaged skills. Each file is self-contained and can be used independently.

Typical workflow:

1. Upload or reference multiple academic papers.
2. Ask for the type of analysis you need.
3. The matching skill guides the assistant through a structured process.
4. Use the output as a map, critique, synthesis, or research-planning aid.

Example prompts:

```text
I uploaded five papers on AI feedback in education. Run an intake protocol first.
```

```text
Compare the methodologies across these studies and tell me which one is weakest.
```

```text
Build a knowledge map of this literature and tell me what a newcomer should read first.
```

```text
Find the biggest research gaps and rank them by theoretical importance.
```

```text
Give me the so-what version for a non-academic audience.
```

## Recommended Workflows

For a first pass over a new paper set:

```text
intake-protocol -> knowledge-map-builder -> master-synthesis
```

For critical literature review:

```text
methodology-audit -> contradiction-finder -> assumption-killer -> gap-scanner
```

For turning research into a clear explanation:

```text
master-synthesis -> so-what-test
```

For tracing how ideas develop:

```text
citation-chain -> knowledge-map-builder -> master-synthesis
```

## Skill File Structure

Each `.skill` file is a zip-style archive. You can inspect one with:

```bash
unzip -l intake-protocol.skill
unzip -p intake-protocol.skill intake-protocol/SKILL.md
```

The internal structure follows this pattern:

```text
skill-name.skill
└── skill-name/
    └── SKILL.md
```

## Design Principles

These skills follow a few consistent rules:

- analyze across papers, not paper by paper
- read all uploaded papers before making comparisons
- ground every claim in the provided paper set
- avoid invented consensus, gaps, or contradictions
- separate genuine contradictions from differences in scope or emphasis
- use structured outputs that are easy to reuse in academic writing
- make uncertainty explicit instead of hiding it behind vague language

## Notes

These skills do not replace reading the original papers. They are designed to make multi-paper analysis faster, more systematic, and easier to discuss.

For best results, provide complete papers rather than abstracts only, and include the topic or research area when starting a new analysis session.
