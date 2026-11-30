---
id: paper-prereg
title: Freeze the hypotheses before any model run
track: paper
milestone: v1
priority: core
needs: none
size: small
status: blocked
owner: spartacosan
depends_on: [contract-interface, eval-power]
touches:
  - "paper/hypotheses.md"
done_when:
  - "git tag -l prereg-v1  # exists and predates every language-model result file"
---
## Why
Predictions written after the results are not predictions.

## What
- Review `paper/hypotheses.md` as a team; fix the matrix, the episode counts and the analysis.
- Tag the commit `prereg-v1`. Later changes go in a dated addendum, never an edit.

## Log
<!-- Owner only. Newest last. Date and sign each entry. -->
- 2026-11-30, spartacosan: episode count chosen from `eval-power`'s three options: 100 paired episodes in the Stage 1 language-model cells, at least 60 in Stage 2. With 30, H2 would see only a rise of 18 to 32 points on a task; with 100, 6 to 16. Stage 1 is four language-model cells, so the larger count costs 160 more episodes of model calls than 60 did. The hypotheses now also say that H2 is two tests per task and what that does to its false-positive rate, and list the exploratory runs made on a fork before the freeze.
- 2026-11-30, spartacosan: blocked. Open before the tag: (1) `eval-power` (pull request 19) has to merge, since the hypotheses cite `scripts/power.py`; (2) the design names Qwen3.8-27B and its PEAR variant, and the model server available today serves Nemotron 3.5 Super only. Either the two named models are served, or the brains change here before the freeze. Nemotron 3.5 Super has been run exploratorily on development episodes, the named models have not.
- 2026-11-30, spartacosan: the model question is settled. Stage 1 runs Nemotron 3.5 Super VL, the model served on the cluster the team can use; the Qwen pair moves to Stage 2, where H5 needs it. Stage 1 is now two language-model cells of 100 episodes. Still blocked on `eval-power` (pull request 19) merging. Before the tag, the result settings have to be able to record how the model is served: its quantisation and sampling settings were not recorded in the exploratory runs.

- 2026-11-30, spartacosan: `eval-power` is merged (`ccb9af1`), so `scripts/power.py` exists on `main`. Still blocked, now on two things outside this item: the R2 interface and the adapter that Stage 1 runs through are not on `main` yet (issue 18), and a result file cannot yet record how the model was served (`contract-result-fields`). The tag goes on once both are in, before any held-out run.
