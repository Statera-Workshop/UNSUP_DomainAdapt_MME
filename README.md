# UNSUP_DomainAdapt_MME

<!-- registry:begin (Physical AI Model Taxonomy & Registry v1.3, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `perception.observed_attribute` |
| Learning paradigm (method) | supervised (source + few target) + unsupervised (target) |
| weights_origin | workshop (trained here) |
| evidence_level | smoke |
| S verdict | **pass**, seed repeats 4/4 pass (see table below) |
| Training / inference / checkpoint / functional validation | S check only / not_tested / not published / not_tested |
<!-- registry:end -->

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 3).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | trained here (short fixed budget) |
| Data | Crop36 -> Crop36-C, 3 labelled target per class |
| Verdict | **pass** - converged, above the reference |
| Metric | target test accuracy (Crop36-C) = **0.8003** (reference: chance / trivial baseline = 0.7062) |
| Training loss, first 10 % → last 10 % | 0.82417 → 0.0546 |
| Compute | 0.011 GPU-h on one RTX 4090, seed 777 |
| Seed repeats (778-781) | 4/4 pass |

![training loss](results/curve.png)

## Notes

MME (Saito et al. 2019): cosine classifier (T 0.05) on the shared features; CE on source + labelled target; minimax entropy on unlabelled target crops (classifier maximises, features minimise via gradient reversal, lambda 0.1); 3 labelled target crops per class (108), 4000 steps; logged loss = CE - 0.1 H; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/b8.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/b8.py --model mme
python - <<'EOF'
import json; print(json.load(open("runs/uab_mme/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
