---
name: research
description: Investigate a question before committing to a direction.
model: opus
---

# /research — Investigate a Question

Deep-dive research on a technical or product question. Produces a research document.

## Usage

```
/research [question or topic]
/research --deep [question]      # More thorough, may use web search
```

## Phases

### Phase 1: Scope
- Clarify what we're trying to learn.
- Define what a good answer looks like.
- Identify whether this is codebase research, technical research, or market research.

### Phase 2: Execute
- **Codebase research:** Read relevant code in both repos. Trace flows. Count patterns.
- **Technical research:** Evaluate options, check documentation, compare approaches.
- **Market/Product research:** If `--deep`, use web search for external context.

### Phase 3: Synthesize
- Summarize findings with evidence.
- Present options with tradeoffs if applicable.
- Make a recommendation if the evidence supports one.

### Phase 4: Document
Write the research output to `docs/research/` with this structure:

```markdown
---
date: YYYY-MM-DD
topic: [topic]
status: complete
---

# Research: [Topic]

## Question
## Findings
## Options (if applicable)
## Recommendation
## Sources
```

## Rules

- Research produces documents, not code.
- Cite specific files, functions, or sources for every claim.
- If the evidence is inconclusive, say so. Don't fabricate confidence.
