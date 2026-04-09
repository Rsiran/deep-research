---
name: deep-research
description: Adversarial multi-agent research process for producing investment-grade analysis on any topic. Dispatches parallel research agents on different angles, then critic agents to find errors and gaps, then synthesizes into a final report with fact-checking. Use when asked to deeply research a company, market, technology, or strategic question. Triggers on "deep research", "research report", "analyze [company/market/topic]", "investigate", "due diligence", or when the user wants thorough, multi-perspective analysis that goes beyond surface-level answers.
---

# Deep Research

Produce high-quality research by running multiple agents adversarially: researchers propose, critics destroy, a synthesizer rebuilds from the strongest pieces, and fact-checkers verify.

## Before starting: gather context

**Do not launch any agents until all fields are confirmed with the user.**

1. **Topic** — What to research (company, market, technology, strategic question)
2. **Angles** — 3-5 research perspectives. Propose defaults; let user adjust. Examples:
   - Company M&A targets: targets analysis, competitive landscape, defense/sector drivers, company deep-dive
   - Market analysis: market sizing, competitive dynamics, technology trends, regulatory environment
   - Technology assessment: technical capabilities, competitive alternatives, adoption barriers, market opportunity
3. **Output format** — Report (default), briefing memo, slide outline, comparison matrix
4. **Depth** — Standard (3 rounds: research, critique, synthesis) or thorough (4 rounds: adds fact-check)

---

## Round 1: Parallel Research

Launch 3-5 research agents simultaneously using the Agent tool with `run_in_background: true`.

### Agent design principles

- Each agent gets ONE clear angle. No overlap between agents.
- Every agent prompt must include full context (the topic, what's known, what to search for). Agents have no memory of the conversation.
- Be specific: "Search for X, Y, Z" beats "research the market."
- Require specifics: revenue figures, dates, employee counts, deal sizes, sources.
- End each prompt with: "Be specific with numbers, dates, and sources. Search the web for the latest data."

### Prompt template

```
You are a [role]. Your job is to produce a [deliverable] on [topic].

**Context:**
[Everything the agent needs to know about the subject]

**Your task:**
Use web search to research and produce:
1. [Specific deliverable 1]
2. [Specific deliverable 2]
...

[Specific search instructions — what to look for, what sources to check]

Be specific with numbers, dates, and sources where possible.
```

### Save outputs

Save each agent's output to `[working-dir]/round1-[angle].md` as they complete.

---

## Round 2: Adversarial Critique

Once all Round 1 agents complete, launch 2-3 critic agents in parallel. Each critic has a different job.

### Critic types

**Critic 1: Fact-checker & gap-finder**
- Spot-check specific claims from Round 1 via web search
- Identify missing information both reports should have covered
- Flag overrated and underrated findings
- Verify numbers, dates, company details

**Critic 2: Logic & strategy critic**
- Challenge the strategic reasoning and assumptions
- Present the bear case / contrarian view
- Identify risks nobody mentioned
- Question whether conclusions follow from evidence
- Propose alternative interpretations

**Critic 3: Landscape & completeness critic** (if 3+ research agents were used)
- Cross-reference all research outputs against each other
- Find contradictions between agents
- Identify topics that fell through the cracks
- Verify the competitive landscape is complete

### Critic prompt template

```
You are a [ruthless due diligence analyst / contrarian strategy consultant / senior equity research analyst]. Your job is to find flaws in the following research.

**Your task:** Read the research below, then produce a detailed critique covering:
1. [Specific critique dimension]
2. [Specific critique dimension]
...

Use web search to verify claims. Be specific. Name the problems.

**RESEARCH TO CRITIQUE:**
[Summary of Round 1 findings — key claims, numbers, conclusions]
```

### Save outputs

Save each critic's output to `[working-dir]/round2-critic-[type].md`.

---

## Round 3: Synthesis

Launch ONE synthesis agent with:
- All Round 1 findings (summarized — key data points, not full text)
- All Round 2 corrections (every error, gap, and challenge)
- Clear instructions on verified vs. corrected figures
- The output format the user requested

### Synthesis prompt structure

```
You are a senior analyst writing the definitive report on [topic].
You are synthesizing findings from [N] research agents and [N] critic agents.

Write the final report to: [output path]

**IMPORTANT:**
- Every number must use the VERIFIED figure (corrections listed below)
- Incorporate critics' findings — missing items, corrections, strategic challenges
- Be balanced: present bull AND bear cases
- Structure clearly with [requested sections]

**VERIFIED FACTS (use these, not original claims):**
[List every correction from Round 2]

**RESEARCH FINDINGS TO INCLUDE:**
[Summarized key findings from Round 1]

**CRITIC CORRECTIONS TO APPLY:**
[Every error, gap, and challenge from Round 2]

**FORMAT:**
[Output format requirements]
```

### Save output

Save to `[working-dir]/FINAL_REPORT.md` (or user-specified path).

---

## Round 4: Fact-Check (thorough mode only)

If the user requested thorough depth, launch 2-4 parallel fact-check agents after synthesis.

### Split claims by category

Divide the report's verifiable claims into 2-4 groups (e.g., company data, deal data, market figures, target details). Each fact-check agent gets one group.

### Fact-check prompt template

```
You are a fact-checker. Use web search to verify EVERY specific claim below.
For each claim, state: CONFIRMED, WRONG (with correction), or UNVERIFIABLE.

Claims to verify:
1. [Specific claim with the exact number/date/detail to check]
2. [...]
...

Be thorough. Search for each claim individually. Report exact sources.
```

### Apply corrections

After all fact-checkers complete:
1. Compile all errors into a corrections list
2. Apply corrections directly to the final report (Edit tool)
3. Save a fact-check report to `[working-dir]/FACT_CHECK_REPORT.md`

---

## Working directory

Create `[project-dir]/deep-research-[topic-slug]/` for all intermediate files:

```
deep-research-[topic]/
  round1-[angle-1].md
  round1-[angle-2].md
  round1-[angle-3].md
  round2-critic-facts.md
  round2-critic-strategy.md
  round2-critic-landscape.md
  FINAL_REPORT.md
  FACT_CHECK_REPORT.md        # thorough mode only
```

---

## Communicating progress

Between rounds, give the user a brief status update:
- Which agents completed, key findings (1-2 lines each)
- What's launching next
- Any early red flags or surprises

Do NOT wait for user input between rounds. Run autonomously until complete or blocked.

---

## The test

A good deep research run:

1. **Multiple perspectives** — at least 3 research agents with non-overlapping angles
2. **Adversarial pressure** — critics found real errors, not just nitpicks
3. **Corrections applied** — the final report reflects critic feedback, not just Round 1
4. **Specific and sourced** — numbers have dates and sources, not "approximately" with no anchor
5. **Balanced** — presents both the bull and bear case
6. **Ran autonomously** — didn't stop to ask permission between rounds
