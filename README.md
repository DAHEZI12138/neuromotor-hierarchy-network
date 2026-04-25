# Neuromotor Hierarchy Network (NHN)

> Anonymous repository for the NeurIPS 2026 submission
> *"Neuromotor Hierarchy Network: A Physiologically Structured Encoder
> for Surface EMG Decoding."*
> All identifying information has been removed for double-blind review.

## Status

This repository will host the full implementation, training
configurations, pretrained checkpoints, and data-preprocessing scripts
under the **MIT license** upon paper acceptance. The README below
summarises what the submission contains; the codebase itself is held
back during review to avoid premature public release before
de-anonymisation.

## Method

NHN is a single shared encoder whose successive stages each implement
one operator of the human motor-control hierarchy. The full chain is
$\,S_1\!\to\!S_2\!\to\!S_3\!\to\!S_4\!\to\!S_5$ (CNS intent →
size-principle recruitment → fibre activation → biomechanics → volume
conduction); the encoder analytically inverts the two linear stages
$S_5\!\circ\!S_3$ and re-imposes the non-invertible recruitment stage
$S_2$ as a forward structural prior:

| Encoder stage | Physiological role |
|---|---|
| Volume-conduction unmixing (linear $S_5$ inversion) | spatial demixing across electrodes |
| Fibre delay whitening (linear $S_3$ inversion) | per-channel temporal whitening |
| Synergy projection (1×1 conv + SE gate) | overcomplete activation → synergy coordinates |
| Henneman-ordered K-WTA (forward $S_2$) | size-principle motor-unit recruitment |
| Multi-scale FIR (forward $S_3$) | mixed slow/fast twitch dynamics |

The same trained encoder is paired with two task-specific emission
heads:
- **emg2pose**: LSTM integrator → 20-joint hand kinematics.
- **emg2qwerty**: TDS-CTC head → keystroke streams.

## Theoretical guarantees

Four claims, all proved in the paper appendix:

- **P1**: bandlimited + low-rank exact recovery for the linear
  inversion stages.
- **P2**: zero-initialisation safe stacking for the SE-gated synergy
  block.
- **C3**: $\beta$-regulated sparse recruitment under K-WTA.
- **P4**: Polyak–Łojasiewicz inequality for K-WTA in the
  $\delta$-margin regime, yielding linear convergence in the terminal
  phase.

## Datasets

- **emg2pose** (Salter et al., 2024): 193 users, 20-joint hand pose
  from wristband sEMG.
- **emg2qwerty** (Sivakumar et al., 2024): 108 users, QWERTY keystrokes
  from wristband sEMG.

Both datasets are publicly released. NHN is evaluated on the official
user-, stage-, and long-horizon generalisation splits.

## Headline results

| Benchmark | Metric | NHN | Best public prior |
|---|---|---|---|
| emg2pose Regression (avg) | joint-angle error (°) | **13.27** | 14.36 (vemg2pose) |
| emg2qwerty zero-shot TDT | greedy CER (%) | **32.71** | 31.90 (Transformer-tiny, $\approx\!550\times$ compute) / 34.00 (S4-large, beam+LM) |
| emg2qwerty fine-tuned TDT | greedy CER (%) | **6.62** | 6.97 (S4-large) |

Full ablations, mechanism probes, and long-horizon results are in the
paper.

## What will be released upon acceptance

- All training configurations (Hydra YAMLs for pre-training and
  fine-tuning on both benchmarks)
- Pretrained encoder checkpoints (pose and CTC variants)
- Inference and evaluation scripts on both benchmarks
- Mechanism-probe scripts (SE-gate saliency, K-WTA temperature,
  recruitment spectrum)
- Per-user fine-tuning curriculum recipe

License: **MIT**.

## Citation

```
@inproceedings{anonymous2026nhn,
  title     = {Neuromotor Hierarchy Network: A Physiologically
               Structured Encoder for Surface EMG Decoding},
  author    = {Anonymous Authors},
  booktitle = {Advances in Neural Information Processing Systems},
  year      = {2026},
  note      = {Under double-blind review at NeurIPS 2026}
}
```
