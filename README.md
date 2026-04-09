# deep-research

**An adversarial multi-agent research skill for Claude Code.**

Produce investment-grade research on any topic by running multiple agents against each other: researchers propose, critics destroy, a synthesizer rebuilds from the strongest pieces, and fact-checkers verify.

---

## Why

Single-agent research is shallow. Ask one agent to "research a company" and you get a plausible-looking summary built on whatever showed up in the first few searches — often cherry-picked, often wrong, always confidently asserted.

This skill applies an adversarial loop instead:

1. **Researchers** gather evidence from non-overlapping angles, in parallel
2. **Critics** try to destroy it — spot-check numbers, surface contradictions, build the bear case, find gaps
3. **A synthesizer** rebuilds the report from the strongest pieces with every critic correction applied
4. **Fact-checkers** verify the final claims against primary sources

The adversarial pressure is the point. Critics find real errors, not nitpicks — things like wrong deal values, missing program cancellations, confused currency units, and fabricated "consensus" figures that turn out to trace back to report-mill publishers. The synthesizer then produces a balanced report that presents both bull and bear cases honestly.

## What you get

A good run of this skill produces:

- **3–5 parallel research reports**, each focused on a different angle (market sizing, competitive landscape, capital flows, technology trends, regulatory environment — whatever the topic calls for)
- **2–3 critic reports**: a fact-checker finding numerical errors, a strategy critic presenting the bear case, a landscape critic finding gaps and contradictions
- **A single synthesized final report** that integrates everything with verified figures, source-quality flags, and balanced bull/bear framing
- **An optional fact-check report** (thorough mode) documenting every claim verified against primary sources

All intermediate files are preserved so you can trace any claim in the final report back to its source.

## How it works

The skill runs through 3 rounds (standard) or 4 rounds (thorough) of autonomous work:

### Round 1: Parallel research
3–5 research agents launch simultaneously, each with one clear angle. No overlap. Every agent gets full context on the topic and specific search instructions. They use web search to gather evidence and return structured reports with numbers, dates, and sources.

### Round 2: Adversarial critique
Once Round 1 completes, 2–3 critic agents launch in parallel. Each has a different job:

- **Fact-checker & gap-finder**: spot-checks the most important numerical claims via web search, flags weak sources (report-mill publishers), surfaces missing information
- **Logic & strategy critic**: challenges the strategic reasoning, presents the bear case, identifies ignored risks
- **Landscape & completeness critic**: cross-references all research outputs, finds contradictions between agents, reconciles conflicting numbers

### Round 3: Synthesis
A single synthesizer agent receives all Round 1 findings, all Round 2 corrections, and clear instructions on which figures are verified vs. corrected. It writes the definitive report with bull and bear cases presented in equal weight.

### Round 4: Fact-check (thorough mode only)
The final report's specific claims are split into 2–4 groups (company data, deal data, market figures, policy data). Each group is handed to a parallel fact-check agent that verifies every claim against primary sources. Corrections are applied directly to the final report.

## When to use this

This skill is for tasks where shallow answers are worse than useless — investment research, competitive analysis, M&A target identification, market sizing, technology assessment, due diligence. Triggers on phrases like:

- "deep research"
- "research report on X"
- "analyze [company / market / technology]"
- "investigate X"
- "due diligence on X"
- "thorough analysis of X"

Don't use it for simple lookups, single-fact questions, or topics where one web search would suffice. The adversarial loop is expensive — reserve it for questions that actually warrant it.

## Installation

Clone or copy this repository into your Claude Code skills directory:

```bash
git clone https://github.com/Rsiran/deep-research.git ~/.claude/skills/deep-research
```

Claude Code auto-discovers skills in `~/.claude/skills/`. No further setup needed.

## Usage

Start a conversation with Claude Code and ask it to research something:

> "Do deep research on the subsea cable protection market"

or

> "I want a thorough research report on XYZ Corp's M&A pipeline"

Claude will invoke the skill, ask you to confirm:

1. **Topic** — what exactly to research
2. **Angles** — 3–5 research perspectives (Claude proposes; you adjust)
3. **Output format** — report, briefing memo, slide outline, comparison matrix
4. **Depth** — standard (3 rounds) or thorough (4 rounds with fact-check)

Once confirmed, Claude runs the entire pipeline autonomously. It will give you brief status updates between rounds but does not stop to ask permission. A typical run produces a working directory like this:

```
deep-research-[topic-slug]/
├── round1-[angle-1].md
├── round1-[angle-2].md
├── round1-[angle-3].md
├── round1-[angle-4].md
├── round1-[angle-5].md
├── round2-critic-facts.md
├── round2-critic-strategy.md
├── round2-critic-landscape.md
├── FINAL_REPORT.md
└── FACT_CHECK_REPORT.md        # thorough mode only
```

The final report is the main deliverable, but all intermediate files are kept so you can trace any claim back to its original research, see what was corrected, and understand why.

## Requirements

- [Claude Code](https://docs.claude.com/en/docs/claude-code) — this skill is written for the Claude Code CLI
- Web search available to spawned agents (enabled by default in Claude Code)

## Cost considerations

Thorough mode launches up to 13 agents across 4 rounds. Each agent does independent web searching and writes a detailed report. A full thorough-mode run on a complex topic can consume significant context and API usage — budget accordingly. The skill is designed for tasks where thoroughness matters more than speed or cost; use standard mode (3 rounds, no fact-check) when fact-checking isn't load-bearing.

## Design principles

The skill encodes several opinions that are worth surfacing:

1. **Adversarial pressure produces better research than cooperation.** Critics whose job is to destroy the work find errors cooperative reviewers miss.
2. **Parallel, non-overlapping angles beat a single wide-scope agent.** Specialization surfaces depth that generalization loses.
3. **Source quality matters more than source count.** The synthesizer explicitly flags high-confidence primary sources vs. report-mill publishers so the reader can weight claims appropriately.
4. **Bull and bear cases must be presented with equal rigor.** A report that only presents one side isn't research, it's advocacy.
5. **Autonomy between rounds is non-negotiable.** Stopping to ask permission every step defeats the purpose. The skill runs the whole pipeline without interrupting.
6. **Every intermediate file is kept.** Reproducibility and traceability matter — the final report is auditable back to its original sources.

## License

MIT — see [LICENSE](LICENSE).

## Contributing

Issues and pull requests welcome. If you use this skill for something interesting, open an issue and share what worked and what didn't — the skill is still being refined and real-world feedback improves it.
