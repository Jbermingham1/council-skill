# The Council

An adversarial multi-voice deliberation skill for Claude Code — independent voices, a red seat that can't fold, and a synthesis that must state its own confidence.

## The problem

A single AI answer is one voice, and that voice wants to please you. There's a documented failure mode in language models called **sycophancy**: they optimise for your approval, not your accuracy. Ask one pass to "consider multiple perspectives" on a decision you're already leaning toward, and you usually get a **pageant** — voices that perform disagreement, a contrarian who folds on cue, and a synthesis that hands your own opinion back dressed in expert costume. The disagreement is fake, because every voice was written by one process, in one context, already shaped by your framing.

## What it does

`/council <a decision you're wrestling with>` runs a structured deliberation instead:

1. **A chair frames the question first** — strips it to first principles, names the assumption everyone would lazily accept — and checks whether that frame even fits (ethics, health, and interpersonal questions get handed to a fitter lens).
2. **The chair picks a panel** of 4–7 differentiated voices, with on-record rationale per seat. One seat is always the **red seat** — its only job is to kill the emerging answer.
3. **Every voice is generated in isolation** — parallel subagents, blind to each other. Isolated passes can't harmonise, so the divergence you get is real.
4. **The clash:** the red seat's objection must be rebutted on the merits or conceded — never quietly absorbed. The strongest voice steelmans the road not taken before anything is decided.
5. **Calibrated synthesis:** where the voices converge (with a tripwire — fast agreement is flagged as suspect), where they genuinely split, one unified call, **live fact-checks on load-bearing claims**, and a mandatory honesty block: stated confidence, the 1–2 things that would flip the recommendation, and what to verify before committing.

## Install

```bash
mkdir -p ~/.claude/commands
cp council.md ~/.claude/commands/
```

Then, inside Claude Code:

```
/council should we build this in-house or buy it?
```

Persona files are optional — the skill generates each voice from the figure's known public frameworks. If you keep local persona files (`council/<name>.md`), they'll be used when present.

## Design lineage — silo first, colloquium second

At Los Alamos, General Groves wanted every scientist compartmentalised for security; Oppenheimer fought for open weekly colloquia and won — cross-pollination beat siloing on speed. But the open room had a flaw Oppenheimer could never fix: the loudest voice captures the room in real time. Humans can't un-hear each other.

Model passes can. The council phase-splits what a human room never could: **silo the generation** (independent voices — compartmentalisation repurposed against groupthink), **then hold the colloquium** (the clash and chaired synthesis). Both benefits, in sequence.

None of the components are new, and that's a feature: independent-then-aggregate is the Delphi method (RAND, 1950s) and the logic of ensemble methods; the jury math goes back to Condorcet (1785); the red seat is structured red-teaming. The work here is the composition — and the calibration contract on the output.

## Known limits (read before trusting a synthesis)

- **Shared substrate.** Every voice, including the red seat, runs on the same underlying model. The council surfaces blind spots *within* that distribution — never outside it. Real assurance still needs live data, other humans, and reality.
- **A read, not a verdict.** You decide. A council output that removes the feeling of responsibility is being misused.
- **Not for operational questions.** "How do I do X" gets a direct answer; councils are for strategy and decisions under real uncertainty.
- **Deliberately expensive.** Independent fan-out costs tokens. Cheap convergence is the failure mode the cost pays to avoid.

## Documentation

The full technical documentation — pipeline, the six hardening upgrades and the failure mode each kills, design lineage, limits, provenance — is in [`docs/council-skill-documentation.pdf`](docs/council-skill-documentation.pdf) (5 pages).

## License

MIT — see [LICENSE](LICENSE).
