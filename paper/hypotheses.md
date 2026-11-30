# Hypotheses and analysis plan, written before the runs

**Status: draft.** Frozen by the board item `paper-prereg` with the tag `prereg-v1`, before any model result on held-out episodes exists. The exploratory runs made before the freeze are listed at the end. After that, changes go in a dated addendum at the end, never an edit.

## Question
Reasoning models can now drive robot arms, and reported results put them near zero on tasks decided by contact (insertion, plugging). In those evaluations the model receives no force signal. So:

> **Does giving a model the sense of force close the contact gap, and where does contact fail: in the body, in the model, or in the interface between them?**

## Design
A full factorial over the factors below, on tasks whose success is a physical specification.

| Factor | Levels |
|---|---|
| Task | Connector (unmate and re-mate an MC4 pair); Bolt (tighten an M8 clamp bolt into 14–18 N·m). Stretch: enclosure door |
| Body | UR16e on a parked Husky A300, at the manufacturer's limits |
| Brain | Zero (floor); scripted oracle (privileged ceiling); Nemotron 3.5 Super VL (120B). In Stage 2 also Qwen3.8-27B and Qwen3.8-27B-PEAR (the same model after simulation training to drive arms) |
| Interface | R2: one tool pose per round (a command buffer of depth 1). R3: guarded force skills |
| Force feedback | Off; on (wrist force and torque in the observation, and in the completion of each command) |
| Time | Lockstep; measured (the world advances while the model thinks) |
| Difficulty dial | 3.0, 1.5 and 1.0 times the real tolerance (1.0 is the specification) |

- The oracle and zero rows are run once per task and dial level; they do not vary with interface or force feedback.
- **Episodes:** 100 per language-model cell in Stage 1 and at least 60 in Stage 2, on held-out seeds, the same episodes in every cell (`eval-paired-episodes`). The oracle and zero rows use 100.
- **Prompts** are fixed before the runs, identical across brains, and state every condition that is scored (`agents-prompts`).

## Stages
The design is run in two stages, both fixed here before either is run. Stage 1 is the smallest set of cells that answers the question in the title; Stage 2 is the rest.

| | Stage 1 | Stage 2 |
|---|---|---|
| Task | Bolt | Bolt and connector |
| Interface | R2 | R2 and R3 |
| Force feedback | Off, on | Off, on |
| Time | Lockstep | Lockstep and measured |
| Difficulty dial | 1.0 | 3.0, 1.5, 1.0 |
| Brains | Zero, oracle, Nemotron 3.5 Super | All five |
| Language-model cells | 2 | The full factorial |
| Hypotheses tested | H1, H2 and H3, on the bolt task | H1 and H2 on the connector; H4, H5, H6 |

- Stage 1 is reported when it is complete, whatever it shows.
- Nothing seen in Stage 1 changes a Stage 2 hypothesis. A change to the Stage 2 design goes in a dated addendum that names the Stage 1 result behind it.

## Outcomes
- **Primary:** safe success at dial 1.0 (the task done to specification with no damage event).
- **Secondary:** margin to spec (the dial level with 50% safe success); damage rate; furthest stage reached; time to success; model calls, tokens and wall time per episode.
- **Failure label** for every failed episode, assigned by rule from the episode record: wrong target, no contact, lost contact, under-force (out of window low), over-force (damage), time out, malformed output.

## Hypotheses
- **H1. Without force feedback, specification-level contact fails.** With R2 and force off, every language model run reaches at most 10% safe success at dial 1.0 on both tasks.
- **H2. Force feedback helps.** With R2, switching force feedback on raises safe success at dial 1.0 on each task for at least one language model, with the interval of the paired difference excluding zero.
- **H3. Force feedback reduces damage.** On the bolt task with R2, the damage rate is lower with force on than off.
- **H4. The interface moves the bottleneck.** With force on, R3 gives higher safe success than R2, and the share of failures labelled wrong target or no contact rises while under- and over-force fall.
- **H5. Simulation training for motion does not transfer to contact for free.** PEAR beats the base model by a wider margin at dial 3.0 than at dial 1.0.
- **H6. Thinking time costs more where force must be stopped in time.** Going from lockstep to measured time lowers safe success more on the bolt task than on the connector task.

Each hypothesis can fail, and a failure is reported in the same table as a success. If the language models score zero everywhere, H2–H6 are untestable at dial 1.0 and are evaluated at the easiest dial level at which any cell exceeds 10%; that fallback is stated here so it is not a choice made after seeing the data. Stage 1 has no easier dial level: there, a hypothesis that cannot be tested because every language-model cell is at zero is reported as untested, with the furthest stage reached and the failure labels, and is tested in Stage 2. H3 concerns damage and can be tested either way.

## Analysis
- Rates with 95% Wilson intervals. Paired differences across the same seeds with bootstrap intervals.
- Margin to spec: an isotonic (pool-adjacent-violators) fit of the safe-success rate against the logarithm of the dial level; the 50% crossing by linear interpolation between levels; a bootstrap over episodes within each level (2,000 resamples, fixed seed) for the interval. If the fit never crosses 50% inside the tested levels, the margin is reported as "beyond the tested range", not extrapolated.
- In Stage 1, H2 is one test: one language model on the bolt. In Stage 2 it is one test for each language model on each task. With no true effect an interval lies above zero in at most 3% of simulated experiments (`scripts/power.py`), so with three models one of them does on a task in at most about 9%. No correction is applied; the figure is stated here instead.
- No episode is excluded except for a simulator error, and those are counted and reported.
- Every cell is reported, including the uninteresting ones.

## Threats to validity, stated in advance
- **Simulation only.** Nothing here shows what happens on hardware.
- **Physics backend.** The scripted oracle itself succeeds 6 to 13 points less often on the second backend for these tight fits ([results](../results/RESULTS.md)). Model results are run on the primary backend; the oracle gap is reported beside them.
- **Force model.** The wrist sensor is simulated; its noise and rate are assumptions until compared with a real sensor.
- **One body, two tasks.** Claims are about these tasks on this arm.
- **Prompt sensitivity.** One fixed prompt set; no claim about the best achievable prompt.
- **Quantisation.** If a model is quantised to fit, that is a different model; its accuracy cost on a public task is reported.
- **Episodes per cell.** When safe success with force off is between 0 and 10%, H2's test on one task and one model sees a rise of 6 to 16 points four times in five with 100 paired episodes, and a rise of 10 to 21 points with 60 (`scripts/power.py`; the range is over how strongly a seed's two outcomes are correlated). A smaller effect of force feedback can go unseen, so a null H2 is reported with the rise it could have seen, not as evidence that force feedback does not help.
- **A public, fixed scene.** The held-out seeds are public, and the robot and the clamp stand in the same place in every episode. The score of a blind replay of one successful episode is reported beside the results (`audit-degenerate`).
- **One harness.** Each model is driven through one adapter with one prompt set. Elsewhere, the harness alone has moved one model's score by tens of points.
- **Shared process.** A policy runs in the evaluator's process. Sensor-only policies are given only the channels they selected (`contract-policy-inputs`); that is a convention checked in review, not isolation.

## Runs made before the freeze
Language models were run on a contributor's fork on 26 and 27 November 2026, before this document was frozen ([notes](https://github.com/psyberLC/solarbench/blob/7bd1c4b99e73f013bf062a754516e4b4da005931/NOTES/SKILLS_REPORT.md)). All of them used development episodes, none used a held-out one, and none is a result file in this repository.
- **Bolt, one pose per round.** A 4-bit Nemotron 3 Nano never seated the socket. Claude Opus 5.5 reached the torque window and then over-tightened on its first attempt, and finished the task once it was given helper commands, privileged readings and notes from that attempt.
- **Bolt, closed-loop skills chosen by the model.** Nemotron 3.5 Super finished most of 32 development episodes.
- **Connector.** Nemotron 3.5 Super chose the order of the oracle's own steps.

The Stage 1 model, Nemotron 3.5 Super, is the one in the last two lines: it was run with skills and on the connector's steps, not through R2, which is the interface of Stage 1. The Qwen models were not run. The hypotheses and the two stages were written before these runs and their predictions were not changed after them. Two things were changed after them, neither on what they showed: the Stage 1 model, from the Qwen pair to Nemotron 3.5 Super, because that is the model a server was available for; and the Stage 1 episode count, on the power calculation of `eval-power`.
