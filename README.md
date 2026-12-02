---
title: Wildlife AI Studio
emoji: 🐦
colorFrom: green
colorTo: blue
sdk: docker
app_port: 7860
---
# Wildlife AI Studio

![Wildlife AI Studio, a toucan over a forest canopy and an animated five-second waveform](docs/showcase/forest.svg)

**One upload. One automatic analysis.** Wildlife AI combines specialized research models with the full native Perch taxonomy, then suggests a species or abstains. Explore potential simultaneous callers and their timeline without choosing a model. Model-specific diagnostics stay in Advanced Analysis.

[**Open the public dashboard**](https://wildlife-ai-audio-lab.vercel.app) · [Watch the recorded demo](https://github.com/Tarang06go/Tarang06go/blob/main/wildlife-ai-studio/unified-v1.2.mp4) · [Download v1.2.0](https://github.com/Tarang06go/wildlife-ai-studio/releases/tag/v1.2.0)

![Python](https://img.shields.io/badge/Python-3.12-214a38) ![Perch](https://img.shields.io/badge/Perch-V2-49644c) ![ONNX Runtime](https://img.shields.io/badge/ONNX_Runtime-CPU-334c44) ![FastAPI](https://img.shields.io/badge/FastAPI-inference-36715f) ![React](https://img.shields.io/badge/React-TypeScript-405a52) ![Docker](https://img.shields.io/badge/Docker-Linux-6a6247)

## Automatic recognition in v1.2.0

The decision layer reuses all existing backbone outputs. It uses taxonomy membership, model agreement, separate score margins, sound context and temporal repetition; it never averages incompatible logits, ensemble scores and percentiles. Optional country context adds GBIF occurrence evidence without declaring absent species or increasing confidence. Historical alerts and exploratory candidates keep distinct labels.

The final **43-case HTTPS browser stress test** passed its software checks, but exposed recognition limits. Unified recognition matched **6 of 8 new exact-species recordings**, abstained on Common Myna and field cricket, and withheld a primary on **11 new negative-designated clips**. It missed two of three intended species in a constructed bird/frog/insect overlap. The Peafowl clip now receives a tentative correct suggestion; the French pond still produces a suspect frog alert marked for review. These are small convenience tests with unknown pretraining overlap, **not a general field-accuracy benchmark**. [Complete results, all failures, sources and actual browser evidence](evaluation/final-stress-v1.2/REPORT.md). The earlier four-species reserved check remains available below as historical evidence.

[Complete comparison: accuracy, precision, recall, F1, false identifications and coverage](docs/unified-v1.2.md) · [Frozen policy and evaluation](evaluation/unified-v1.2) · [v1.1.0 rollback](https://github.com/Tarang06go/wildlife-ai-studio/releases/tag/v1.1.0) · [v1.0.2 rollback](https://github.com/Tarang06go/wildlife-ai-studio/releases/tag/v1.0.2)

![Unified automatic recognition on the actual Indian Peafowl recording](docs/showcase/unified-peafowl.png)

The taxonomy remains **14,597 named taxa + 198 sound events**, with verified output indices and searchable names. Historical specialist benchmarks below remain unchanged and do not measure the unified abstention policy. [Native taxonomy details](docs/broad-exploration-v1.1.md).

Search by English or scientific name. The dashboard shows the English name first, with the scientific name underneath. Its offline cache covers **13,319 of 14,597 native taxa** and **232 of 234 specialist classes**. The remaining entries display their scientific names. [Taxonomy sources and reproducible lookup](docs/species-names.md).

## Current unified demonstration

[![Actual v1.2.0 upload, automatic identification, simultaneous historical alerts and uncertainty](docs/showcase/unified-demo.webp)](https://github.com/Tarang06go/Tarang06go/blob/main/wildlife-ai-studio/unified-v1.2.mp4)

The recording uses the actual dashboard. It includes a licensed Nightjar example, a known annotated frog interval, a difficult chorus, silence and an unsupported tone. The video is silent; private source audio is omitted. It demonstrates behavior, not new accuracy. [Shareable audio and credits](docs/demo-audio.md).

## Archived specialist demonstration (v1.0.3)

[![Real dashboard recording showing upload, species identification, overlapping alerts and timeline playback](docs/showcase/dashboard.webp)](docs/showcase/dashboard.mp4)

The first development clip returns *Guyalna cuta*. In the second, the soundscape head flags Lesser Snouted Tree Frog, Chaco Tree Frog, Dwarf Tree Frog and Paraguayan Swimming Frog in the same window. All four alerts match the annotations. A fifth annotated species was missed. The silent recording shows both real inference requests and playback controls. Source audio stays private.

| Single-species recording | Overlapping calls |
| --- | --- |
| ![The focal result identifies Guyalna cuta](docs/showcase/single.png) | ![Four frog species alerted in one interval](docs/showcase/overlap.png) |

## Measurements

![Independent accuracy 76.054 percent, focal macro F1 0.64531, soundscape macro ROC-AUC 0.87190, warm five-second CPU inference 0.74 seconds](docs/showcase/benchmarks.svg)

| Task | Metric | Evaluation unit |
| --- | ---: | --- |
| Independent focal prediction | **76.054%** top-one accuracy | 32,114 five-second windows from 4,269 recordings after duplicate exclusions |
| Independent focal prediction | **0.64531** macro F1 | Class-averaged F1 on the same focal audit |
| Recording-aware focal prediction | **93.153%** accuracy | Window-weighted prediction with access to the recording |
| Recording-level focal prediction | **91.052%** accuracy | One prediction per recording |
| Multi-label soundscapes | **0.87190** calibrated pooled macro ROC-AUC | 739 labeled intervals across 66 recordings and 75 evaluable species |
| Multi-label soundscapes | **0.88675** mean-fold raw macro ROC-AUC | Raw scores averaged across recording-group folds |

The model load took **8.69 s** on Kaggle CPU. A warm five-second request took **0.74 s**, a warm 60-second request **6.90 s**, and the process peaked at **1,251 MiB RSS**. These measurements include decoding and response serialization in the test client. Browser and tunnel latency vary. [Timing evidence](demo/verification.json) · [Focal audit](docs/showcase/focal-audit.json)

### What the scores cover

The 206-class focal head ranks the dominant species. The soundscape head scores **234 classes**, including **15** with evidence for automatic alerts and **219** exploratory candidates. Soundscape scores are reference percentiles. A high AUC measures ranking and does not establish precision at a chosen threshold. All 66 soundscape recordings had historical research exposure, and the focal audit informed earlier decisions. These are historical project evaluations. [Threshold evidence](evaluation/REPORT.md) · [Evaluation limits](FINAL_REPORT.md)

## How the system works

```mermaid
flowchart TD
    Audio["One audio upload"] --> Decode["Bounded decode · mono 32 kHz"]
    Decode --> Perch["Shared Perch V2 outputs"]
    Perch --> Focal["206-class focal ensemble"]
    Perch --> SED["234-class soundscape model · existing thresholds"]
    Perch --> Native["14,795 native outputs"]
    Focal --> Decision["Agreement · membership · separate margins · temporal evidence"]
    SED --> Decision
    Native --> Decision
    Decision --> UI["Suggestion or abstention · multi-species signals · timeline"]
    Focal --> Advanced["Advanced Analysis · unchanged original scores"]
    SED --> Advanced
    Native --> Advanced
```

## The ML journey

| Stage | Engineering decision |
| --- | --- |
| 160-feature baseline | Summarized 40 MFCCs and their first differences using mean and standard deviation. The extraction notebook records a 35,549 × 160 matrix. The classifier notebook specifies linear SVM and random forest but has no saved execution scores. |
| 320-feature experiments | Tarang’s Expanded-320 logistic regression recorded **0.3040 validation Macro F1** on the author-grouped focal recordings. [Grouped experiment notebooks](notebooks/04-recordist-grouped-classification). |
| Perch V2 | Reused 1,039 cached feature shards to train lightweight heads. Native Perch predictions mapped to 202 of the 206 focal species. |
| Neural ensembles | Compared angular-margin and ResMLP-SE heads with probe predictions and native scores. Window and whole-recording aggregation were evaluated separately. |
| Knowledge distillation | Recovered and fine-tuned a distilled RegNetY student. Development selection assigned it zero blend weight. The independent verification slice contained 266 windows and is a different population from the locked focal audit. |
| Multi-label soundscapes | Overlapping windows, temporal scoring and classwise calibration supported simultaneous detections. Attention and a later teacher-agreement pseudo-label trial were investigated. The saved Phase 3 soundscape model retained the strongest supported result. |
| Deployment | A persistent CPU worker serves checked model assets through FastAPI. The React client plays the decoded WAV, displays the spectrogram and exports timestamped scores. Docker keeps the runtime reproducible. |

[Selected experimental evidence](docs/showcase/research.json) · [Inference notebook](notebooks/16-model-evaluation-and-inference/release-inference.ipynb) · [Kaggle implementation](https://www.kaggle.com/code/tarang02agrawal/wildlifeai-college-audio-recognition)

## Quick start

Extract the **v1.2.0-final** ZIP from the [private portable release](https://github.com/Tarang06go/wildlife-ai-studio/releases/tag/v1.2.0). With Docker, Python 3.11+ and authenticated Kaggle CLI available, run these commands from the extracted directory:

```sh
python tools/prepare.py
python tools/prepare.py --check-only
docker compose up -d --build
```

Open [localhost:7861](http://127.0.0.1:7861). Preparation verifies the Perch backbone, model heads, label order and thresholds. To reuse a downloaded backbone, pass `--onnx /path/to/perch_v2.onnx`. A source checkout requires access to the private project artifacts. [Windows setup and dependencies](docs/local-setup.md)

**Inputs:** WAV, OGG, FLAC, MP3, M4A, AAC, OPUS, WMA, AIFF, AMR, MP4, WEBM, MPEG and MPG. The first audio track is analyzed. Limits are 120 seconds and 64 MiB. [Final 14-format verification](evaluation/release-final/browser-formats.json) · [Final HTTPS workflow and restart](evaluation/release-final/README.md)

The public dashboard runs on Vercel Hobby. Visitors can upload a recording up to **4 MiB and 20 seconds** without signing in. The static frontend and private CPU inference container run independently of the owner's PC. The local Docker edition supports 64 MiB and 120 seconds. [Hosting and verification](docs/public-hosting.md).

## Attribution and privacy

Tarang and Amisha’s research supplied the trained heads, private Perch features and calibration. Google Research developed Perch V2. The ONNX file matches the [Apache-2.0 conversion](https://huggingface.co/justinchuby/Perch-onnx/tree/da88bf8c37c0b3068fc706fe509f633b9fbd28c1) byte for byte. BirdCLEF+ 2026 supplied taxonomy and annotations. The release retrieves the backbone separately. Private training audio and feature shards stay outside the portable archive. The illustrated banner is original project artwork.

[User guide](docs/usage.md) · [Technical report and metric equations](docs/technical-report.md) · [Viva preparation](docs/viva-guide.md) · [Final release verification](evaluation/release-final/README.md)

[Model manifest](model-manifest.json) · [License notice](docs/Perch-LICENSE.txt) · [Résumé and portfolio copy](docs/portfolio.md)

## Executed notebooks and experiment sources

Directory 04 documents Tarang’s recordist-grouped experiments. Directories 05–09 document Amisha’s Kaggle experiments. Counts indicate cells with retained output. Zero indicates a source export. Private metadata and embedded audio previews were removed.

| Notebook | Cells with saved output |
|---|---:|
| [ml_bird_eda](notebooks/01-dataset-exploration/ml-bird-eda.ipynb) | 26 |
| [wildlife_ai_phase1_eda](notebooks/01-dataset-exploration/wildlife-ai-phase1-eda.ipynb) | 19 |
| [birdclef_2026_audio_preprocessing](notebooks/02-audio-preprocessing/birdclef-2026-audio-preprocessing.ipynb) | 0 |
| [birdclef_2026_preprocessing_based_on_eda](notebooks/02-audio-preprocessing/birdclef-2026-preprocessing-based-on-eda.ipynb) | 18 |
| [birdclef_experiment_1_mfcc_traditional_ml](notebooks/03-mfcc-logmel-and-classical-models/birdclef-experiment-1-mfcc-traditional-ml.ipynb) | 0 |
| [birdclef_logmel_extraction](notebooks/03-mfcc-logmel-and-classical-models/birdclef-logmel-extraction.ipynb) | 10 |
| [birdclef_mfcc_extraction](notebooks/03-mfcc-logmel-and-classical-models/birdclef-mfcc-extraction.ipynb) | 8 |
| [00_project_setup](notebooks/04-recordist-grouped-classification/00-project-setup.ipynb) | 110 |
| [Perch checkpoint audit](notebooks/04-recordist-grouped-classification/perch-checkpoint-audit.ipynb) | 31 |
| [wildlife_ai_experiment_2_recovery](notebooks/04-recordist-grouped-classification/wildlife-ai-experiment-2-recovery.ipynb) | 64 |
| [wildlife_ai_project_recovery_audit](notebooks/04-recordist-grouped-classification/wildlife-ai-project-recovery-audit.ipynb) | 20 |
| [wildlife_ai_winning_solution_adaptation](notebooks/04-recordist-grouped-classification/wildlife-ai-winning-solution-adaptation.ipynb) | 9 |
| [birdclef-01-perchv2-embedding-extraction](notebooks/05-perch-v2-embedding-extraction/birdclef-01-perchv2-embedding-extraction.ipynb) | 32 |
| [birdclef-02-perchv2-teacher-training](notebooks/06-perch-embedding-teacher-training/birdclef-02-perchv2-teacher-training.ipynb) | 28 |
| [data-audit-and-validation-pipeline](notebooks/07-feature-validation-and-arcface-training/data-audit-and-validation-pipeline.ipynb) | 27 |
| [birdclef-experiment-02-resmlp-se](notebooks/08-resmlp-se-and-arcface-ensembling/birdclef-experiment-02-resmlp-se.ipynb) | 54 |
| [birdclef-2026-winner-approach-reproduction](notebooks/09-regnety-knowledge-distillation/birdclef-2026-winner-approach-reproduction.ipynb) | 26 |
| [research](notebooks/10-bioacoustic-model-development/research.ipynb) | 0 |
| [wildlifeai-v3-autonomous-optimization](notebooks/10-bioacoustic-model-development/wildlifeai-v3-autonomous-optimization.ipynb) | 0 |
| [wildlifeai-v3-phase2](notebooks/11-temporal-soundscape-modeling-and-regnety/wildlifeai-v3-phase2.ipynb) | 0 |
| [wildlifeai-v3-phase-3-hard-negatives-prototypes](notebooks/12-hard-negative-mining-and-sound-event-detection/wildlifeai-v3-phase-3-hard-negatives-prototypes.ipynb) | 0 |
| [wildlifeai-v3-phase-3-sed-recovery](notebooks/12-hard-negative-mining-and-sound-event-detection/wildlifeai-v3-phase-3-sed-recovery.ipynb) | 0 |
| [wildlifeai-v3-phase-4-genus-calibration](notebooks/13-genus-level-error-analysis-and-calibration/wildlifeai-v3-phase-4-genus-calibration.ipynb) | 0 |
| [wildlifeai-v3-phase-5-soundscape-expansion](notebooks/14-soundscape-training-set-expansion/wildlifeai-v3-phase-5-soundscape-expansion.ipynb) | 0 |
| [wildlifeai-v3-phase-6-scaled-noisy-student](notebooks/15-noisy-student-self-training/wildlifeai-v3-phase-6-scaled-noisy-student.ipynb) | 0 |
| [wildlifeai-college-audio-recognition](notebooks/16-model-evaluation-and-inference/wildlifeai-college-audio-recognition.ipynb) | 2 |

Tarang’s grouped baseline reached 0.3040 validation Macro F1. Amisha’s ArcFace and ResMLP ensemble reached 0.6954 across 194 validation-supported classes on a different split. Phase 6 scored 0.84347 pooled calibrated soundscape Macro AUC against 0.87190 for Phase 3. The noisy student was declined. [Original Phase 6 results](notebooks/15-noisy-student-self-training/phase6_final_metrics.json).

[Release inference notebook](notebooks/16-model-evaluation-and-inference/release-inference.ipynb) accepts an uploaded recording. The [independent waveform evaluation](notebooks/16-model-evaluation-and-inference/independent_waveform_metrics.json) recorded 232 correct predictions in 320 examples from 302 recordings. A separate executed final-evaluation notebook was not located.

## Kaggle version history and saved results

The Kaggle API returned 23 versioned sources across eight notebooks. All 23 had zero cells with embedded output. The parent optimization run (v1–v5) also listed a virtual source file in v5 containing plain code. The following JSON files were downloaded from the indicated Kaggle runs.

| Kaggle notebook | Source versions checked | Downloaded output |
|---|---|---|
| [wildlifeai-college-research-system](https://www.kaggle.com/code/tarang02agrawal/wildlifeai-college-research-system) | v1–v2 | [benchmark](notebooks/16-model-evaluation-and-inference/benchmark.json) (v2) |
| [wildlifeai-v3-phase-2-winner-extensions](https://www.kaggle.com/code/tarang02agrawal/wildlifeai-v3-phase-2-winner-extensions) | v1–v4 | [phase2_final_metrics](notebooks/11-temporal-soundscape-modeling-and-regnety/phase2_final_metrics.json) (v4) |
| [wildlifeai-v3-phase-3-hard-negatives-prototypes](https://www.kaggle.com/code/tarang02agrawal/wildlifeai-v3-phase-3-hard-negatives-prototypes) | v1–v1 | [phase3_independent_metrics](notebooks/12-hard-negative-mining-and-sound-event-detection/phase3_independent_metrics.json) (v1) |
| [wildlifeai-v3-phase-3-sed-recovery](https://www.kaggle.com/code/tarang02agrawal/wildlifeai-v3-phase-3-sed-recovery) | v1–v5 | [phase3_final_metrics](notebooks/12-hard-negative-mining-and-sound-event-detection/phase3_final_metrics.json) (v5) |
| [wildlifeai-v3-phase-4-genus-error-analysis](https://www.kaggle.com/code/tarang02agrawal/wildlifeai-v3-phase-4-genus-error-analysis) | v1–v1 | [phase4_final_metrics](notebooks/13-genus-level-error-analysis-and-calibration/phase4_final_metrics.json) (v1) |
| [wildlifeai-v3-phase-4-genus-error-analysis](https://www.kaggle.com/code/tarang02agrawal/wildlifeai-v3-phase-4-genus-error-analysis) | v1–v1 | [phase4_locked_metrics](notebooks/13-genus-level-error-analysis-and-calibration/phase4_locked_metrics.json) (v1) |
| [wildlifeai-v3-phase-5-soundscape-expansion](https://www.kaggle.com/code/tarang02agrawal/wildlifeai-v3-phase-5-soundscape-expansion) | v1–v3 | [phase5_final_metrics](notebooks/14-soundscape-training-set-expansion/phase5_final_metrics.json) (v3) |
| [wildlifeai-v3-phase-6-scaled-noisy-student](https://www.kaggle.com/code/tarang02agrawal/wildlifeai-v3-phase-6-scaled-noisy-student) | v1–v2 | [phase6_final_metrics](notebooks/15-noisy-student-self-training/phase6_final_metrics.json) (v2) |

The final research benchmark compares RegNetY (0.75267 AUC) with the champion (0.90788 AUC) on 47 shared evaluable classes. This comparison uses a different evaluation protocol from the independent waveform accuracy audit above.
