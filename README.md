---
license: cc-by-nc-sa-4.0
configs:
  - config_name: default
    data_files:
    - split: train
      path: model_metrics_summary.jsonl
tags:
  - bioacoustics
  - provenance
  - benchmark
  - audio-classification
  - open-science
---

# The Vortex Project — Bioacoustics Public Provenance & Evaluation Manifest

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25640433.svg)](https://doi.org/10.5281/zenodo.25640433)

The Vortex Project builds non-invasive, edge-first bioacoustic monitoring tools for animal sanctuaries, shelters, homesteads, and companion-pet environments — not industrial or factory-farm setups. All models run locally on Raspberry Pi 4 hardware as human-in-the-loop review aids over frozen Google Perch 2.0 embeddings.

This dataset is a **public provenance and evaluation-protocol reference** for the four current Perch 2 bioacoustics research releases (with PigNet V4 active and InsectNet 0.4.0 + FrogNet 0.2.0 + ChickenNet 0.3.0 selected as spring candidates, not yet deployed) and three research prototypes (DogNet, DuckNet, GoatNet). The three prototypes were trialed as review-routing field probes on 2026-12-28 and withdrawn the same day; they are not currently deployed. It is not a redistribution of private field audio or private local training manifests.

## What is here

- `model_index.json` — current release identities, bundle IDs, thresholds, hashes, licenses, and public source repositories.
- `sources.json` — source-family counts, rights lanes, split audits, and the PigNet dataset-citation ledger as published in the model repositories.
- `release_summaries/` — exact copies of small public release summaries and release manifests from the four current model repositories (plus historical PigNet V3), plus the three research prototype repositories.
- `continuous-activation-report.json` — aggregate field telemetry for the review-only heads, including the withdrawn 2026-12-28 prototype trial: all-window activation load, deterministic 1-in-240 control activation rates, and reviewed-negative candidate rates with explicit limitations.
- `evaluation-protocol.json` — required split, metric, threshold, and privacy semantics for evaluating these heads.
- `model_metrics_summary.jsonl` — tidy one-row-per-metric table for the Hub dataset viewer (current heads, historical FrogNet 0.1.0 note, FrogNet 0.2.0 benchmark rows, and prototype rows; not a cross-model leaderboard).
- `sample_vectors.npz` — two fixed 5 s Perch 2 vectors derived from CC BY 4.0 audio, with expected raw logits and scores for all four original deployed research heads (`numpy.load(..., allow_pickle=False)`). The three research prototype bundles are verified separately and are not included in this smoke vector set.
- `sample_vectors_manifest.json` — source/license attribution, source SHA-256 values, model order, thresholds, and expected-score manifest for the smoke vectors.

## PigNet V4 active field probe

PigNet V4 (`pignet-research-0.4.0-perch2`, bundle `4cd1baba7425354e5e65d43a9707fa556354aa93eaa5ac59b75b6b701c15d517`) is the current active review-routing PigNet field probe at threshold 0.80, replacing V3. It adds 3,208 new local rows (774 positive, 227 dog hard negative, 2,207 other local negative) to the V3 base. Local date-grouped OOF: precision 0.961 / recall 0.915 at 0.80, dog FPR 4.4%; open test AP 0.974. Prior `pignet-research-0.3.0-perch2` remains historical. Release summaries and citation ledger: `release_summaries/pignet-v4/`; model card: https://huggingface.co/TheVortexProject/pignet-research-0.4.0-perch2. Known caveats: candidate-enriched local labels, provisional uncalibrated 0.80 threshold, mixed pig+dog recall lower, other open-negative FPR 6.2% test / 9.9% validation.

## FrogNet 0.2.0 spring candidate (not deployed)

FrogNet Research 0.2.0 (`frognet-research-0.2.0-perch2`, bundle `ba30c573e36de63be1989149f6c16b929ada2c17459f1b8485fa0b8afeaabc28`, threshold 0.90) is the selected spring field candidate and is **NOT deployed**; the live listener includes PigNet V4 only; the DogNet/DuckNet/GoatNet field probe trial was withdrawn on 2026-12-28; FrogNet is inactive. It adds 705 local frog-absent/insect-present negatives, 2,152 other local frog-absent negatives, and 240 global iNaturalist Anura positives (120 species) to the 0.1.0 base. Local date-grouped OOF at 0.90: precision 0.982 / recall 0.956 / FPR 0.95%; local insect-only FPR 1.22% (6/491); global species-disjoint frog recall 66.7% (80/120). Prior `frognet-research-0.1.0-perch2` remains a historical release. Release summaries and citation ledger: `release_summaries/frognet-0.2.0/`; model card: https://huggingface.co/TheVortexProject/frognet-research-0.2.0-perch2. Caveats: local labels candidate-enriched; threshold 0.90 selected from local/OOF and open-lane sweep with no prospective field validation; open InsectSet FPR 1.0% validation / 0.8% test; local frog-without-insect recall 94.0%.

## InsectNet 0.4.0 spring candidate (not deployed)

InsectNet Research 0.4.0 (`insectnet-research-0.4.0-perch2`, bundle `c83642d342cc7f8993172c0a24067601e653bb4b92c1a209cf1b569e5440dfa0`, threshold 0.85) is the selected spring field candidate and is **NOT deployed**; the live listener includes PigNet V4 only; the DogNet/DuckNet/GoatNet field probe trial was withdrawn on 2026-12-28; this bundle is not installed. It adds 4,431 confirmed local rows (1,426 insect-positive; frog/chicken/other-animal/no-other hard negatives) and 239 global iNaturalist Insecta positives (120 training species) plus expanded open negatives (SmartEars, laying-hen, poultry-health, Zenodo other-animal) to the public base. Local date-grouped OOF at 0.85: precision 0.942 / recall 0.628 / FPR 1.83%; local insect+frog recall 58.1% vs 0.3.0 local 9.5%; open InsectSet459 test recall 0.839; Oxfordshire locked recall 0.611; iNaturalist Insecta held-out validation recall 0.867. Prior `insectnet-research-0.3.0-perch2` historical. Release summaries and citations: `release_summaries/insectnet-0.4.0/`; model card: https://huggingface.co/TheVortexProject/insectnet-research-0.4.0-perch2. Caveats: local labels candidate-enriched, local positives Jul–Oct only, threshold selected from frozen local/open sweeps, no prospective field validation.

## ChickenNet 0.3.0 spring candidate (not deployed)

ChickenNet Research 0.3.0 (`chickennet-research-0.3.0-perch2`, bundle `4532c9a2e6ce4677322abb97f2bd86028ee8c6f81798f0707086a0d101dc5f9c`, threshold 0.60) is the selected spring field candidate and is **NOT deployed**; the live listener includes PigNet V4 only; the DogNet/DuckNet/GoatNet field probe trial was withdrawn on 2026-12-28; this bundle is not installed. It adds 4,435 confirmed local rows (1,245 chicken-positive; 1,564 frog-negative, 528 insect-negative, 962 other-animal, 136 no-other-head) and 199 Zenodo other-animal negatives to the public base. Local date-grouped OOF at 0.60: precision 0.953 / recall 0.851 / FPR 1.63%; open SmartEars test recall 0.695, ESC-50 test 0.909, Ross test 1.000. Prior `chickennet-research-0.2.0-perch2` historical. Release summaries and citations: `release_summaries/chickennet-0.3.0/`; model card: https://huggingface.co/TheVortexProject/chickennet-research-0.3.0-perch2. Caveats: local labels candidate-enriched, no prospective field validation, open lanes include farm/poultry audio.

## Research prototype releases (2026-12-28 field probe trial withdrawn)

DogNet, DuckNet, and GoatNet 0.1.0 are public, noncommercial research prototypes. All three were trialed as event-mode review-routing field probes alongside PigNet V4 on 2026-12-28 and withdrawn the same day after unsatisfactory field precision; they are **not currently deployed**. They use frozen Perch 2 embeddings, public open/permissive or research-noncommercial data, and local positives from the 2026-12-24 human tag backfill. They have **no explicit local negatives**, so local specificity is unmeasured. Their thresholds were selected on validation only and remain provisional.

- **DogNet 0.1.0** — 2,933 training windows; 262 local positive spans across 218 recordings; test AP 0.9573, local held-out positive recall 44/48; https://huggingface.co/TheVortexProject/dognet-research-0.1.0-perch2
- **DuckNet 0.1.0** — 2,994 training windows; 61 local positive spans across 48 recordings; test AP 0.9872, local held-out positive recall 9/9; 2026-12-28 withdrawn field probe trial used derivative `ducknet-0.1.0-field-probe` at threshold 0.70 with the same weights (public research bundle threshold 0.63); https://huggingface.co/TheVortexProject/ducknet-research-0.1.0-perch2
- **GoatNet 0.1.0** — 3,617 training windows; 7 local positive spans across 7 recordings and 3 dates; test AP 0.9994, local held-out positive recall 2/2; public Goat Bleatings is a four-dairy-farm dataset, not sanctuary/free-range acoustics; https://huggingface.co/TheVortexProject/goatnet-research-0.1.0-perch2

Release summaries and dataset citation ledgers for these prototypes are in `release_summaries/{dognet,ducknet,goatnet}/`; their model cards live in the linked Hugging Face repositories. Treat all prototype metrics as small-sample diagnostics, not field performance.

## Dataset citation ledgers

All four current model heads (InsectNet 0.3.0, ChickenNet 0.2.0, PigNet 0.4.0, FrogNet 0.2.0) and the three research prototypes include a machine-readable `release/dataset-citations.json` ledger and a corresponding `## Dataset citations` section in their model cards. Historical cards retain their original provenance and in-repository provenance files where available; the benchmark registry mirrors the ledgers under `release_summaries/`.

## What is deliberately not here

No private field audio, no exact local training-manifest rows, no coordinates or private paths, no uploader identities, no raw field embeddings or field audio, and no unverified local absence labels. The only vectors are the two public-audio smoke vectors described below.

The local deployment is a **review-routing system**, not an autonomous ecological detector. Scores are uncalibrated case/control ranking scores. A threshold crossing is not a species occurrence, welfare, emotion, health, or abundance claim.

## Tabular metric summary

The Hub viewer is configured against `model_metrics_summary.jsonl` rather than the heterogeneous release JSON. It includes FrogNet 0.2.0 local OOF and global species-holdout rows (threshold 0.90) alongside the historical 0.1.0 note and current head/prototype rows. Columns: `model_family`, `release_id`, `hub_repository`, `evaluation_split`, `label_name`, `average_precision`, `f1`, `precision`, `recall`, `support`, `evaluated_samples`, `metric_scope`, `notes`. It includes the public per-label rows available in the release summaries; FrogNet has no AP/F1 table and is represented by an explicit `field_smoke_activation_diagnostic` row. Rows are not comparable without `evaluation-protocol.json`; subtype labels are summary-only unless listed in `model_index.json.downloadable_npz_weights.labels`.

## Smoke vectors

`sample_vectors.npz` contains two 1536-d `float64` Perch 2 embeddings derived from the first 5 s of two University of Salford DroneNoise Database recordings under **CC BY 4.0** (Ramos-Romero, Green, Asensio, Torija Martinez, 2024; https://salford.figshare.com/articles/dataset/DroneNoise_Database/22133411). The NPZ stores the vectors, source SHA-256 values, model labels/repositories, thresholds, expected raw logits and expected scores in deterministic order `chicken`, `insect`, `pig`, `frog`; no raw audio is included. Both windows are below all four published thresholds in this smoke check; this only verifies vector extraction and score arithmetic, not absence of animals or field performance.

```python
import numpy as np
z = np.load("sample_vectors.npz", allow_pickle=False)
raw = z["expected_raw_logits"]
score = 1.0 / (1.0 + np.exp(-np.clip(raw, -60, 60)))
assert np.allclose(score, z["expected_scores"])
```

## How to check claims

1. Verify each model bundle with its repository `SHA256SUMS` and load NPZ weights with `numpy.load(..., allow_pickle=False)`.
2. Compare `release_summaries/` files with the live Hugging Face repositories named in `model_index.json`; verify the three research prototype bundles separately from the four current research heads.
3. Use `evaluation-protocol.json` before comparing any metric across models.
4. Treat DogNet/DuckNet/GoatNet metrics as research prototype diagnostics: local positives are tag-backfilled, no explicit local negatives exist, and local specificity is unmeasured.
5. Treat the continuous-activation report as an aggregate snapshot: field activation load is unlabelled; random-control results are an unbiased activation sample, not confirmed false positives; reviewed-negative-style candidate rates come from decision-form `absent` states with certainty confirmed; non-target/pre-filled absences may not be independently adjudicated; they are candidate-enriched convenience sets, not continuous FPR.

## Citation

**Concept DOI:** [10.5281/zenodo.25640433](https://doi.org/10.5281/zenodo.25640433)  
**Version DOI:** [10.5281/zenodo.25640434](https://doi.org/10.5281/zenodo.25640434)  
**Zenodo record:** <https://zenodo.org/record/25640434>

The Vortex Project (2026). *Bioacoustics Public Provenance & Evaluation Manifest* [Data set]. Hugging Face. Include the model release IDs and the dataset citations in `sources.json` / model repositories when using the underlying datasets.

## Ross-308 attribution

Ross-308 broiler audio is reused under CC BY 4.0. Source attribution: **Aleix Ibars Minguella and Enric Bonay Giner**, as listed in the CORA record; DOI `10.34810/DATA3437`.

See `sources.json` and the model repositories for the full citation ledger.
