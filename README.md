# Who Drew It Matters: Disentangling Intrinsic Lesion Ambiguity from Annotation Style in Skin Lesion Segmentation

**DisAmb** · official code for our ISBI 2027 paper (submitted, under review)

> **Diponkor Bala**<sup>1,†</sup>, **Santanu Misra**<sup>1,†</sup>, **Byullee Park**<sup>1,2,3,⋆</sup><br>
> Departments of <sup>1</sup>Biophysics, <sup>2</sup>Metabiohealth and <sup>3</sup>Biopharmaceutical Convergence, Sungkyunkwan University, Suwon, Republic of Korea<br>
> [Intelligent Optical and Acoustic System Laboratory (IOAS Lab)](https://www.byulleelab.com/)<br>
> <sup>†</sup>Equal contribution · <sup>⋆</sup>Corresponding author<br>
> IEEE International Symposium on Biomedical Imaging (ISBI) 2027 · paper link added after review

![DisAmb overview](assets/fig1_disamb.png)

---

## Overview

Inter-annotator agreement (IAA), the mean pairwise Dice between expert masks of the same lesion, is increasingly used as a measure of how ambiguous a lesion is. Recent work predicts it from the image and links low agreement to malignancy. But every Dice value is measured between **two specific annotators**, each with their own delineation tool, skill level and drawing style.

Using the multi-annotator **IMA++** dataset (2,394 dermoscopic images, 3,103 annotator pairs, 15 annotators, 3 tools, 2 skill levels), we show that:

1. **Agreement is driven largely by annotation conditions.** Accounting for annotator, tool and skill attenuates the malignancy effect on agreement by 72% (β −0.214 → −0.059; p 0.005 → 0.38), so it is no longer significant. Same-annotator (+0.93) and same-tool (+0.79) effects dominate, and annotation conditions alone predict agreement with Spearman ρ = 0.37.
2. **DisAmb separates the lesion's own ambiguity from annotation style.** Each annotator pair's Dice is modelled with a robust Beta mixture whose mean combines an image-dependent **lesion term** μ(x) and a symmetric **annotation-condition term** δ(c). Averaging over the training conditions gives the **intrinsic agreement** A(x), which needs no annotation metadata at test time.
3. **Raw-agreement benchmarks reward learning annotator habits.** A model-free **within-condition** evaluation (comparing images annotated by the same annotators with the same tools and skill levels) changes the ranking of methods.

---

## Main results

Official IMA++ test split (479 images), ResNet-18, mean ± SD over 3 seeds (8888, 1234, 42). ρ = Spearman rank correlation.

| Method | MAE ↓ | ρ observed ↑ | ρ image only ↑ | ρ adjusted ↑ | ρ within-condition ↑ |
|---|---|---|---|---|---|
| Constant (train median) | 0.129 | – | – | – | – |
| M1 (skin-IAV protocol) | 0.112 ± .004 | 0.554 ± .037 | 0.554 ± .037 | 0.458 ± .040 | 0.429 ± .048 |
| M1 (retrained, our protocol) | 0.115 ± .006 | 0.569 ± .012 | 0.569 ± .012 | 0.472 ± .011 | 0.459 ± .013 |
| Beta regression | 0.108 ± .003 | 0.596 ± .012 | 0.596 ± .012 | 0.485 ± .032 | 0.477 ± .013 |
| Ranking only | n/a | 0.632 ± .012 | **0.632 ± .012** | 0.527 ± .012 | 0.503 ± .024 |
| Pair-level Beta | 0.106 ± .005 | 0.606 ± .012 | 0.606 ± .012 | 0.507 ± .024 | 0.493 ± .031 |
| **DisAmb (ours)** | **0.095 ± .002** | **0.690 ± .009** | 0.616 ± .013 | **0.552 ± .009** | **0.523 ± .008** |

- **ρ observed:** against observed agreement, given the test pairs' annotation conditions.
- **ρ image only:** no annotation metadata; DisAmb is scored by A(x).
- **ρ adjusted:** against condition-adjusted agreement, from a regression fitted on training pairs only.
- **ρ within-condition:** model-free; Spearman inside groups of test pairs drawn under identical conditions (497 pairs in 20 groups of ≥ 8), averaged with pair weights.

Paired bootstrap over test images (2,000 resamples, on seed-averaged predictions): DisAmb vs. ranking +0.061 on observed agreement (p = 0.002); vs. M1 +0.092 (p = 0.001) and +0.065 on adjusted agreement (p = 0.009). From the image alone DisAmb ties the ranking model (p = 0.75). The margins over ranking on the two intrinsic targets point the same way but are not individually significant.

### Generalisation

| Setting | M1 | Ranking | DisAmb |
|---|---|---|---|
| EfficientNet-B0 backbone, ρ observed / within | 0.538 / 0.424 | – | **0.652 / 0.489** |
| MobileNetV2 backbone, ρ observed / within | 0.516 / 0.442 | – | **0.668 / 0.483** |
| Unseen annotators (A02/A04/A06 held out), image-only ρ | 0.333 | **0.431** | 0.416 |
| Unseen annotators, pair ρ (with tool and skill) | 0.322 | 0.399 | **0.529** |

Leave-annotators-out: one seed, mean over the 3 folds. An annotator unseen during training receives the average annotator effect (0).

### Downstream: flagging segmentation failures

AUROC for detecting the worst 20% of a U-Net (ResNet-18 encoder, trained on IMA++) from image-only predicted agreement, with 95% bootstrap CIs. ISIC 2018 excludes all 1,420 images that belong to IMA++.

| Dataset | U-Net entropy | M1 | Ranking | DisAmb A(x) |
|---|---|---|---|---|
| IMA++ test (479) | 0.660 [0.586, 0.727] | 0.834 [0.783, 0.881] | **0.842** [0.799, 0.883] | 0.830 [0.782, 0.876] |
| ISIC 2018 Task 1 (2,274) | 0.613 [0.580, 0.646] | 0.810 [0.789, 0.831] | 0.825 [0.803, 0.846] | **0.836** [0.816, 0.856] |
| PH2 (200) | 0.581 [0.474, 0.681] | **0.741** [0.650, 0.827] | 0.724 [0.637, 0.803] | 0.714 [0.624, 0.794] |

On ISIC 2018, A(x) is best (+0.026 [0.011, 0.041] vs. M1; +0.012 [0.001, 0.023] vs. ranking). On IMA++ and PH2 the agreement predictors are statistically comparable, and all of them are far better than the segmenter's own uncertainty.

![Fig. 2](assets/fig2.png)

---

## Repository structure

```
├── ambiguity/                    DisAmb (this work)
│   ├── amb_config.yaml           default configuration
│   ├── amb_data.py               image + all-pairs dataset, condition encoding, leave-annotators-out split
│   ├── amb_model.py              backbones, lesion/precision heads, symmetric condition model
│   ├── amb_losses.py             robust Beta-mixture NLL, pairwise ranking loss
│   ├── amb_train.py              train/evaluate one method x backbone x seed
│   ├── amb_stats.py              confounding analysis (OLS, image-clustered SE), adjusted targets
│   ├── amb_seg.py                IMA++ masks, U-Net (ResNet-18) segmentation baseline
│   ├── amb_evaluate.py           result tables, bootstrap CIs, within-condition evaluation, figures
│   ├── amb_generalization.py     leave-annotators-out report, external ISIC 2018 / PH2 check
│   └── make_fig2.py              paper Fig. 2
├── figures/fig1/                 paper Fig. 1
│   ├── fig1_disamb.tex           TikZ source
│   └── make_fig1_assets.py       exports a real IMA++ example (lesion + 3 expert masks + labels)
├── scripts/                      PowerShell pipeline (Windows); paths.ps1 = configuration
│   ├── 00_setup.ps1 … 07_fig3b.ps1   reproduction of skin-IAV
│   ├── 08_disamb.ps1             all DisAmb experiments
│   └── 09_generalization.ps1     leave-annotators-out + external datasets
├── predict_IAA/, predict_finetune_diag/, networks.py   original skin-IAV code (patched)
├── repro/                        data preparation and aggregation for the skin-IAV reproduction
├── assets/                       images used in this README
├── README_REPRODUCE.md           reproducing the skin-IAV paper
└── README_skinIAV.md             original skin-IAV README
```

---

## Installation

Tested on Windows (PowerShell, conda base Python) with a CUDA 12.8 build of PyTorch on an NVIDIA RTX 5090.

```powershell
pip install torch torchvision --index-url https://download.pytorch.org/whl/cu128
powershell -ExecutionPolicy Bypass -File scripts\00_setup.ps1
pip install statsmodels
```

`00_setup.ps1` installs the remaining dependencies (accelerate, monai, omegaconf, scikit-learn, scipy, pandas, matplotlib, …) and runs the network unit tests.

---

## Data

| Dataset | Used for | Source | Needed files |
|---|---|---|---|
| **IMA++** | everything | Zenodo release of IMA++ (see the [skin-IAV repository](https://github.com/sfu-mial/skin-IAV)) | images, annotator masks (`segs/`), metric CSVs, official `splits/` |
| **ISIC 2018 Task 1** | external check | [ISIC Challenge 2018](https://challenge.isic-archive.com/data/#2018) | `ISIC2018_Task1-2_*_Input`, `ISIC2018_Task1_*_GroundTruth` |
| **PH2** | external check | [PH2 database](https://www.fc.up.pt/addi/ph2%20database.html) | `PH2Dataset/` |

Recommended layout:

```
datasets/
├── IMAplusplus/                 IMA++ metric/metadata CSVs (GitHub layout)
├── prepared/                    created by the scripts
└── raw/
    ├── IMApp_images/            IMA++ images
    ├── ISIC2018/                ISIC2018_Task1-2_*_Input, ISIC2018_Task1_*_GroundTruth
    └── PH2Dataset/              "PH2 Dataset images", PH2_dataset.txt
```

All ISIC 2018 Task 1 images that also belong to the IMA++ multi-annotator subset (1,420 of 3,694) are removed automatically by ISIC ID before the external check. ISIC 2018 comes from the same ISIC archive as IMA++, so annotators may overlap even though images do not; PH2 is a fully separate cohort.

---

## Configuration

Edit `scripts/paths.ps1`: dataset folders, the output folder, the IMA++ `splits/` folder (`$IMAPP_SPLITS_DIR`) and, if the IMA++ masks are not next to the images, `$IMAPP_SEGS_DIR`. Use forward slashes. Seeds default to `8888, 1234, 42`.

---

## Running

All commands run from the repository root in PowerShell. Finished runs are skipped, so any script can be stopped and restarted.

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass

# 1. Prepare IMA++ (official split)
.\scripts\01_prepare_imapp.ps1

# 2. All DisAmb experiments: mask preparation, confounding statistics, 5 methods, 10 ablations/controls,
#    2 extra backbones, U-Net segmentation baseline, tables and figures (~4-5 h on an RTX 5090)
.\scripts\08_disamb.ps1

# 3. Generalisation: leave-annotators-out (12 runs) + external ISIC 2018 / PH2 check (~45-60 min)
.\scripts\09_generalization.ps1

# 4. Paper Fig. 2 (AUROC values and bootstrap CIs are also written to fig2_auroc.csv)
python ambiguity\make_fig2.py --amb_out outputs/ambiguity --data_root datasets/prepared
```

Useful options:

```powershell
.\scripts\08_disamb.ps1 -Stage stats                       # confounding analysis only (CPU, ~1 min)
.\scripts\08_disamb.ps1 -Stage evaluate                    # rebuild tables from finished runs
.\scripts\08_disamb.ps1 -SkipAblations -SkipBackbones      # main comparison only
.\scripts\09_generalization.ps1 -Stage lao -LaoSeeds 8888,1234,42
```

<details>
<summary><b>Linux / direct Python commands</b></summary>

The PowerShell scripts call the following. Set `SKINIAV_DATA` (prepared data) and `SKINIAV_OUT` (outputs) first:

```bash
export SKINIAV_DATA=datasets/prepared SKINIAV_OUT=outputs
python ambiguity/amb_seg.py prepare --imapp_repo datasets/IMAplusplus --segs_dir <IMA++ segs> --data_root $SKINIAV_DATA
python ambiguity/amb_stats.py --data_root $SKINIAV_DATA --imapp_repo datasets/IMAplusplus --out $SKINIAV_OUT/ambiguity/stats
python ambiguity/amb_train.py --method disamb --backbone resnet18 --seed 8888 --set imapp_repo=datasets/IMAplusplus
python ambiguity/amb_train.py --method disamb --backbone resnet18 --seed 8888 --holdout A04 --set imapp_repo=datasets/IMAplusplus
python ambiguity/amb_seg.py train --data_root $SKINIAV_DATA --out $SKINIAV_OUT/ambiguity --seed 8888
python ambiguity/amb_evaluate.py --amb_out $SKINIAV_OUT/ambiguity --data_root $SKINIAV_DATA \
    --skiniav_out $SKINIAV_OUT --backbone resnet18 --imapp_repo datasets/IMAplusplus
python ambiguity/amb_generalization.py lao-report --amb_out $SKINIAV_OUT/ambiguity --data_root $SKINIAV_DATA --imapp_repo datasets/IMAplusplus
python ambiguity/amb_generalization.py prepare-external --dataset isic2018 --root datasets/raw/ISIC2018 --data_root $SKINIAV_DATA --imapp_repo datasets/IMAplusplus
python ambiguity/amb_generalization.py prepare-external --dataset ph2 --root datasets/raw/PH2Dataset --data_root $SKINIAV_DATA --imapp_repo datasets/IMAplusplus
python ambiguity/amb_generalization.py external --datasets isic2018 ph2 --amb_out $SKINIAV_OUT/ambiguity --data_root $SKINIAV_DATA --imapp_repo datasets/IMAplusplus
python ambiguity/make_fig2.py --amb_out $SKINIAV_OUT/ambiguity --data_root $SKINIAV_DATA
```

Methods: `m1, beta_img, rank_img, pair_beta, disamb, no_cond, no_ann, no_tool, no_skill, no_same, homo_phi, no_outlier, no_rank, shuffle_cond, shuffle_target`.
</details>

### Paper Fig. 1

Fig. 1 is a TikZ drawing filled with a real IMA++ example (the paper uses `ISIC_0015479.JPG`). Run from `figures/fig1/`:

```powershell
# list images with >= 3 masks from different annotators and 3 different tools
python make_fig1_assets.py --data_root <path>/datasets/prepared --list
# export one example (masks a/b = the pair that disagrees most; Dice shown in the figure)
python make_fig1_assets.py --data_root <path>/datasets/prepared --image ISIC_0015479.JPG
# compile (pdflatex, or: conda install -c conda-forge tectonic; tectonic fig1_disamb.tex)
pdflatex fig1_disamb.tex
```

Use the image name exactly as listed, including the `.JPG` extension.

---

## Methods implemented

| Key | Role | Description |
|---|---|---|
| `m1` | baseline | skin-IAV regressor (image → mean pairwise Dice, SmoothL1), retrained with our protocol |
| `beta_img` | baseline | Beta regression on the image-level mean |
| `rank_img` | baseline | pairwise ranking loss only |
| `pair_beta` | baseline | pair-level Beta likelihood, no annotation conditions |
| `disamb` | **proposed** | robust pair-level Beta mixture, lesion term + condition term, heteroscedastic precision, ranking term |
| `no_cond`, `no_ann`, `no_tool`, `no_skill`, `no_same` | ablation | remove (parts of) the condition model |
| `homo_phi`, `no_outlier`, `no_rank` | ablation | remove the per-image precision / outlier component / ranking loss |
| `shuffle_cond` | control | annotation metadata permuted across pairs |
| `shuffle_target` | control | "conditions only": agreement permuted across images, conditions kept with their pairs |

Every method uses the same backbone, augmentation, schedule (50 epochs, AdamW, learning rates 10⁻⁴ encoder / 10⁻³ heads, cosine) and **model selection on validation Spearman only**. DisAmb uses λ_rank = 0.1 and λ_α = 0.01.

---

## Outputs

`outputs/ambiguity/`

| Path | Content |
|---|---|
| `stats/stats_summary.txt` | confounding analysis (malignancy β, condition effects, Cohen's d) |
| `runs/<method>_<backbone>_s<seed>/` | `best.pth`, `test_images.csv`, `test_pairs.csv`, `cond_effects.json`, `metrics.jsonl` |
| `runs_lao/<annotator>/…` | leave-annotators-out runs |
| `seg/unet_r18_s<seed>/` | U-Net checkpoints and per-image segmentation Dice |
| `results/tables.md`, `tables.tex` | main results, ablations, confounding, segmentation failure and backbones, with bootstrap CIs |
| `results/lao.md`, `external.md` | generalisation results |
| `results/fig2.pdf`, `fig2_auroc.csv` | paper Fig. 2 and its AUROC values with 95% CIs |

---

## Reproducing the skin-IAV paper

`scripts/00_setup.ps1` … `07_fig3b.ps1` reproduce every result of the original skin-IAV paper on the official IMA++ split; see [`README_REPRODUCE.md`](README_REPRODUCE.md). To make the original code run end to end, we patched:
- offline experiment logging in place of Comet;
- the test scripts' tracker initialisation;
- per-seed result aggregation;
- validation handling during ISIC 2019 fine-tuning;
- dataset preparation helpers.

Two further notes:
- **Cohen's d:** the effect sizes in the released analysis code use `var**2` instead of `var` in the pooled SD. Our analysis (`ambiguity/amb_stats.py`) uses the standard formula.
- **Split:** the official split shipped with IMA++ is 70:10:20 (1675/240/479).

---

## Citation

If you use this code, please cite our paper:

```bibtex
@inproceedings{bala2027whodrewit,
  title     = {Who Drew It Matters: Disentangling Intrinsic Lesion Ambiguity from Annotation Style in Skin Lesion Segmentation},
  author    = {Bala, Diponkor and Misra, Santanu and Park, Byullee},
  booktitle = {IEEE International Symposium on Biomedical Imaging (ISBI)},
  year      = {2027},
  note      = {Under review}
}
```

and the skin-IAV paper, which introduced IMA++:

```bibtex
@inproceedings{abhishek2025what,
  title     = {What Can We Learn from Inter-Annotator Variability in Skin Lesion Segmentation?},
  author    = {Abhishek, Kumar and Kawahara, Jeremy and Hamarneh, Ghassan},
  booktitle = {Medical Image Computing and Computer-Assisted Intervention (MICCAI) ISIC Skin Image Analysis Workshop},
  series    = {LNCS},
  volume    = {16149},
  pages     = {23--33},
  year      = {2025},
  doi       = {10.1007/978-3-032-05825-6_3}
}
```

Please also cite the ISIC 2018 challenge (Codella et al., 2019) and the PH2 database (Mendonça et al., 2013) if you use the external evaluation.

---

## License and acknowledgements

This repository builds on the official [skin-IAV](https://github.com/sfu-mial/skin-IAV) code by the SFU Medical Image Analysis Lab, released under the MIT License. Our additions (`ambiguity/`, `figures/`, `repro/`, `scripts/`) are released under the same license; see [`LICENSE`](LICENSE).

This work was supported by National Research Foundation of Korea (NRF) grants RS-2023-00210682, RS-2024-00462912, RS-2026-25522080 and RS-2026-25520892 funded by the Ministry of Science and ICT (MSIT), Korea, and by the BK21 FOUR program. We thank the IMA++, ISIC and PH2 teams for making their data publicly available.

For questions, please open a GitHub issue or contact the corresponding author.
