# Tarang's grouped recording experiments

Predict one primary species per focal recording. The fixed author-grouped split contains 24,263 training, 4,998 validation and 6,288 test recordings. Validation represents 185 of 206 classes. Unknown authors received individual groups, so shared provenance among them remains possible.

| Notebook | Evidence from original Colab outputs |
|---|---|
| [00_project_setup_eda_and_splits](../04-tarang-grouped/00-project-setup.ipynb) | Dataset exploration, final author groups and MFCC-160 logistic regression. Recorded validation Macro F1 0.2588. |
| [01_experiment_2_recovery_and_expanded_baselines](../04-tarang-grouped/wildlife-ai-experiment-2-recovery.ipynb) | Expanded-320 logistic regression recorded validation Macro F1 0.3040 and accuracy 0.3792. Four long training recordings lacked features. |
| [02_mfcc_cnn_pilot_and_recovery_audit](../04-tarang-grouped/wildlife-ai-project-recovery-audit.ipynb) | Scratch MFCC CNN pilot recorded Macro F1 0.0727 on 849 validation recordings. |
| [03_perch_checkpoint_audit](../04-tarang-grouped/perch-checkpoint-audit.ipynb) | Checkpoint audit recovered 2,400 training recordings across 52 species. |
| [04_distillation_work_in_progress](../04-tarang-grouped/wildlife-ai-winning-solution-adaptation.ipynb) | Later snapshot recovered 3,398 training embeddings and zero validation embeddings. Decoding errors interrupted extraction. Distillation is work in progress. |

The public copies omit runtime outputs and interactive metadata. Original runs used Colab, Drive and the BirdCLEF+ 2026 dataset. Restore the original grouped split CSVs and feature paths before running individual sections.

## Next experiment

Align the existing Kaggle frozen Perch window embeddings by filename to Tarang's saved splits. Verify encoder version, window offsets, label agreement and coverage. Average embeddings per recording and fit a train-standardized logistic regression on grouped training recordings. Compare against Expanded-320 on the same validation recordings using an explicit list of 185 supported species. Preserve all 206 prediction choices. Report per-species support and F1 and a paired bootstrap interval by author. Use the test split once after freezing model selection.

Amisha's Kaggle ArcFace and ResMLP ensemble reports 0.6954 Macro F1 over 194 supported classes on 52,134 validation windows from 7,105 recordings grouped by filename. Its 206-class score is 0.6549. These results use a different split and prediction unit.
