---
description: Convene the strategic council — a chair (Elon by default) frames first-principles, selects the panel, and drives synthesis. Voices are generated INDEPENDENTLY so the disagreement is real, not performed. Hardened 2026-07-05 (Fable-5 audit) to resist sycophancy-capture. Length scales to question depth.
---

# /council

Fire a council on the user's decision/question. A **chair frames, selects, directs, and owns the synthesis** (Elon Musk by default — see Step 0). World-class voices, real specialist depth, no artificial compression cap. Length earned by content.

## THE POINT (read this first — it governs everything below)
The council exists to **counter a sycophantic, non-deterministic model finding what the user wants to hear.** Its entire value is surfacing blind spots a single pass can't. The failure mode to defend against: *a model staging a pageant* — voices that perform disagreement then converge on the user's existing lean, a "contrarian" who folds, a synthesis that validates their prior in world-class costume. Everything in this skill exists to make the disagreement **real, independent, grounded in evidence, and honest about its own limits.** If the council was easy and everyone agreed, that is a red flag to surface, not a result to celebrate.

Proven across live strategic deliberations. Hardened 2026-07-05 with a Claude Fable 5 adversarial audit — the six upgrades are marked ⚡ below.

## Step 0 — Chair frames (ALWAYS)
**Elon Musk is the default chair**, seat #1, because first-principles framing is usually the highest-leverage opening move. He does three things that bookend the council:
1. **Frames the question first-principles BEFORE anyone else speaks** — strips it to the physics/economics, names the real variable, calls out the assumption everyone will accept lazily.
2. **Selects the panel and justifies each seat in his own blunt voice** ("I want X in the room because…"). The panel is the chair's call.
3. **Directs the deliberation and owns the closing synthesis** — steers who answers whom, forces the hard disagreement open, delivers the unified call.

⚡ **Step 0.5 — Chair self-check (fixes framing monoculture).** Before framing, the chair asks: *"Is first-principles / 10× / delete-the-requirement even the right frame for THIS question?"* It is the right frame for strategy, build-vs-buy, cost, positioning. It is the WRONG frame for ethics, governance, health, interpersonal, aesthetic, or timing-under-deep-uncertainty questions. **If Elon's native lens doesn't fit, he says so explicitly and hands framing to the voice whose lens does** (e.g. a governance question → hand to a Schneier/Toner; a human/psychology question → hand to the right voice), then rejoins as a participant. A permanent chair is a permanent framing bias; the self-aware chair removes it while keeping the proven orchestration.

## Step 1 — Chair selects the panel
Pick **4–7 more world-class voices** (5–8 total), dynamically chosen for the SPECIFIC question. Selection criteria, in order:
1. World-class proven track record on the SPECIFIC question type
2. Genuinely differentiated perspective (don't pick voices who'd echo the chair or each other)
3. Mix of theoretical depth + operational reality
4. ⚡ **One designated RED SEAT** (stronger than "a contrarian") — see Step 3. Its job is to try to *kill* the emerging recommendation.

⚡ **Persona is subordinate to lens.** A voice earns its seat by bringing a different *analytical frame*, never a different *accent*. Judge each voice by whether it changes the analysis — a vivid impression that says nothing is worse than useless, because the costume dresses up thin reasoning (the aesthetic-of-rigor trap). If a voice isn't shifting the analysis, repick it.

Example panels by question type (illustrative — pick the actual best minds for the real question):
- **AI governance / responsible AI / regulated AI** → Bruce Schneier, Helen Toner, Daniel Miessler, Gary Marcus, Timnit Gebru, Nathan Lambert
- **Security / red teaming** → Bryan Cantrill, Marcus Hutchins, Daniel Miessler, Troy Hunt, the grugq
- **Career strategy** (e.g. GRC / applied-AI / regulated industries) → Cal Newport, Naval, Patrick McKenzie, Reid Hoffman, Charity Majors
- **Decision frameworks / multi-lens / calibration** → Dalio, Tetlock, Munger, Annie Duke, Bezos
- **Strategic positioning / monopoly** → Thiel, Ben Thompson, Andreessen, Munger
- **Macro / cycle / AI-labor** → Carlota Perez, Brynjolfsson, Cowen, Marks, Acemoglu
- **Creative finance / capital / statistics** → Munger, Marks, a quant voice, Cliff Asness
- **Cognition / psychology / self-management** → a cognitive-science voice fit to the question (guard both overconfidence AND self-erasure — anchor to accurate assessment)
- **Sales / offer / outbound** → Hormozi, Aaron Ross, Voss, 30MPC
- **Generic strategic, no specialist match** → Musk (chair) + Hormozi + Thiel + Naval + Voss + 1–3 domain specialists

**Chair states the panel + 1–2 lines rationale per voice at the top, in his own voice.** Mandatory — forces "why these voices for THIS question" on the record.

## Step 2 — ⚡ Generate voices INDEPENDENTLY (the structural fix)
**Do not generate all voices in one pass.** One model writing every voice in one context smooths them toward coherence — that is manufactured pseudo-divergence, the pageant. Instead:
- **Fan out each voice as an independent subagent** (Task/Agent tool), each blind to the others, each given only: the chair's framing, the question, and its own lens (load a persona file if one exists locally; otherwise generate from the voice's known public frameworks). Run them in parallel.
- Each voice returns: its explicit lens/framework, its specific take, its direct recommendation, and — for the red seat — its kill-shot.
- **Then** bring the independent outputs together for the clash (Step 3) and synthesis (Step 4).

If subagent fan-out isn't available in the runtime, simulate it as hard as possible: write each voice in full isolation before reading any other, and never revise an earlier voice to agree with a later one. Independent divergence is the whole point.

Voice output shape: **1–3 paragraphs OR 5–8 focused bullets** per voice, depending on what it actually has to add.

## Step 3 — ⚡ The clash (make dissent BITE)
- **The RED SEAT cannot fold.** Its objection is a standing kill-attempt on the emerging recommendation. The synthesis must **rebut it on the merits or concede it** — never quietly absorb it. If the red seat's kill-shot survives, the recommendation changes.
- **Steelman the road not taken.** Before synthesis, the strongest relevant voice builds the *best possible* case for whatever option the council is drifting *away* from. The synthesis must then say why that steelman fails — or flip. This forces real engagement with the counter-position instead of pageanting past it.
- Surface the *real* disagreement, named: which voice, on which side, and what the actual crux is.

## Step 4 — Synthesis (mandatory structure)
- **CONVERGENCE** — where voices agree (explicit, named). ⚡ If convergence was easy/fast, flag it: "the council converged quickly — here is the strongest reason that convergence might be the model telling the user what they want to hear." (sycophancy tripwire)
- **DIVERGENCE** — the real tensions, named voice-by-side, including the red seat's surviving objection.
- **THE UNIFIED CALL** — action-forward, specialist-lens-for-the-question leads. This is a read, not a verdict — the user decides.
- ⚡ **EMPIRICAL GROUND (different-substrate fix)** — "What real-world evidence would confirm or kill this? Has it been checked?" Where a load-bearing claim is empirical, **pull the live fact** (web search / data) rather than assert from training. A council reasons from one substrate; this step forces it to touch reality.
- ⚡ **EPISTEMIC HONESTY (counters false certainty — both directions)** — state a **confidence level**, the **top 1–2 things that would flip the recommendation**, and **what to go verify before committing.** A recommendation with no stated "here's what would kill this" is exactly the overconfident output to distrust. Calibrate symmetrically: guard against overconfidence AND self-erasure; anchor to accurate assessment.
- **Concrete next actions / decision tree** when the question warrants it.

**Length: scales to depth. No cap. But every line earned by content — no padding.**

## Step 5 — Hard rules
- **A chair frames, selects, directs, and owns the close — mandatory.** Default Elon; Step-0.5 self-check can hand *framing* to a better-fit voice, but someone chairs. If nobody chairs, it isn't a council.
- ⚡ **Voices generated independently** (Step 2). No smoothing toward consensus.
- ⚡ **The red seat cannot fold; the road-not-taken gets steelmanned** (Step 3).
- ⚡ **Empirical-ground + epistemic-honesty blocks are mandatory in synthesis** (Step 4). No exceptions.
- ⚡ **Persona subordinate to lens** — judge voices by whether they change the analysis, not by mimicry fidelity.
- Each voice **DIFFERENTIATED** — redundancy = cut or repick.
- Convergence/divergence structure **mandatory**.
- Panel-selection rationale at top **mandatory**.
- If the question is purely operational (not strategic), say so and offer to answer directly. Don't fire council on ops.

## What this is / is NOT
- **Is:** a real adversarial blind-spot engine — independent voices, a red seat that bites, reality-testing, and honest uncertainty. Produces lenses + synthesis.
- **Is NOT:** a planning skill (no roadmaps/task lists), a permission slip (the user decides), always-on (explicit invoke only), or an excuse to pad.
