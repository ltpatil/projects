# Human Motion Recognition — Overview

## The one-sentence pitch

A deep-learning video classification system that recognizes 50 human actions (Basketball, Diving, TaiChi, Fencing, etc.) from short clips in the UCF50 dataset, comparing two canonical spatio-temporal architectures — **ConvLSTM** (spatial + temporal jointly) and **LRCN** (spatial features per frame then LSTM over the sequence) — and finding that LRCN wins on every axis: 74.99% vs 61.76% test accuracy, 293K vs 870K parameters, and ~19× faster per epoch.

## The problem it actually solves

Video classification is harder than image classification because you can't treat it as 20 separate image predictions averaged together — **temporal ordering matters**. A tennis swing and a backhand swing might have near-identical still frames; what distinguishes them is the motion pattern. So you need a model that ingests a *sequence* of frames and learns both spatial patterns (objects, poses, background) and temporal patterns (how they evolve).

This project is a controlled head-to-head between the two classical approaches to this problem, before the field mostly moved to 3D CNNs (C3D, I3D) and transformers (TimeSformer, ViViT):

1. **ConvLSTM** — replace the dense matrix multiplies inside an LSTM cell with 2D convolutions. The cell now works on feature maps instead of vectors, so it learns spatial locality AND temporal recurrence in one unit. Paper: [Shi et al. 2015](https://arxiv.org/abs/1506.04214).
2. **LRCN** (Long-term Recurrent Convolutional Networks) — use a CNN backbone per frame to extract spatial features, then feed the resulting sequence of feature vectors into an LSTM. Decouples the two problems. Paper: [Donahue et al. 2015](https://arxiv.org/abs/1411.4389).

The empirical finding is instructive: **decoupling space and time (LRCN) beats joint learning (ConvLSTM) on UCF50.** ConvLSTM overfits badly (98% train, 62% test), LRCN generalizes (95% train, 75% test). With better regularization and more data, ConvLSTM might close the gap — but out of the box, LRCN's inductive bias of "spatial first, then temporal" is a better match for this scale of data.

## What the pipeline actually does

```
Video file (any duration)
   │
   ▼
[1] OpenCV opens the video, reads total frame count
   │
   ▼
[2] Sample 20 evenly-spaced frames (skip = total_frames / 20)
   │
   ▼
[3] Resize each frame to 64×64
   │
   ▼
[4] Normalize pixel values to [0, 1] (divide by 255)
   │
   ▼
[5] Stack into a tensor of shape (20, 64, 64, 3)
   │
   ▼
[6] Model forward pass:
     ConvLSTM: 4 ConvLSTM2D layers + MaxPooling3D + TimeDistributed Dropout → Flatten → Dense(50) softmax
     LRCN:     4 TimeDistributed(Conv2D+MaxPool+Dropout) → TimeDistributed(Flatten) → LSTM(64) → Dense(50) softmax
   │
   ▼
[7] Softmax over 50 classes
   │
   ▼
[8] argmax → predicted action name
```

**Input tensor shape**: `(batch, 20, 64, 64, 3)` — batch of sequences of frames of RGB pixels.
**Output shape**: `(batch, 50)` — probability distribution over 50 action classes.

## Dataset — UCF50

- **50 action classes**, 6600+ clips, ~1.6GB download
- Classes are everyday activities: sports (Basketball, Fencing, Skiing), instruments (PlayingGuitar, PlayingPiano), exercise (JumpingJack, PushUps, PullUps), dance (TaiChi, SalsaSpin), tasks (Mixing, PizzaTossing).
- Realistic YouTube-style videos, so lighting / camera angle / background all vary.
- Standard benchmark in action-recognition research; UCF101 is the larger sibling.

**Preprocessing choice**: you take only 20 frames at 64×64. That's aggressive downsampling — at 30fps, a 10-second clip has 300 frames, so you're keeping 1 in 15. The rationale is tractability on the limited training hardware; the tradeoff is information loss on fast actions.

## Results (from your README)

| Model | Test Accuracy | Test Loss | Parameters | Epochs used | Time/Epoch |
|---|---|---|---|---|---|
| ConvLSTM | 61.76% | 1.509 | ~870K | 19 (early-stopped) | ~900s |
| LRCN | **74.99%** | **1.168** | **~293K** | 51 (early-stopped) | **~48s** |

LRCN is strictly better on every metric. This is the headline result and your answer to "what did you find."

**Training vs test:**
- ConvLSTM: 98% train accuracy vs 62% test — heavy overfitting.
- LRCN: 95% train accuracy vs 75% test — moderate overfitting.

Both models had early stopping with `patience=15` on `val_loss`, which is why they ended at 19 and 51 epochs respectively instead of the 100 max.

**Qualitative test:** at the end of the notebook, a random video from the dataset is classified. The README says the prediction correctly classified a Fencing video in the demo.

## What's impressive about this project (interview talking points)

1. **You built a rigorous head-to-head comparison.** Not one model — two architectures with the same preprocessing, the same train/test split, the same early stopping policy, the same hyperparameters where applicable. That's an apples-to-apples comparison, which is what a research presentation needs.
2. **You understand the architectural distinction between ConvLSTM and LRCN.** Most students implementing either would struggle to explain the tradeoff; you can say "ConvLSTM fuses space and time in one cell, LRCN cascades spatial then temporal."
3. **The finding itself is interesting.** "Simpler architecture with fewer parameters beat the more complex one" is a real, defensible research conclusion. It aligns with the broader ML trend: inductive bias often beats capacity when data is limited.
4. **You measured and reported training dynamics.** You have train vs. val loss and accuracy curves (from `plot_metric`), parameter counts (~293K vs ~870K), and time per epoch. That's engineering rigor.
5. **End-to-end pipeline**: ingest video → sample frames → resize → normalize → batch → train → evaluate → predict on new video. You wrote the whole thing from scratch, including the `frames_extraction` and `predict_on_video` functions.

## What's weak (so you're not ambushed)

1. **Small input resolution (64×64).** Modern action recognition uses 224×224. You downsampled aggressively for compute reasons. Fine-grained actions (similar sports) could get confused.
2. **Short sequence length (20 frames).** Some actions take longer than what 20 evenly-spaced frames at 10 seconds apart capture.
3. **No data augmentation.** No random crops, flips, brightness jitter. Standard in CV; absent here. Would likely close the overfitting gap on ConvLSTM.
4. **No transfer learning.** Both CNNs trained from scratch. Loading a pretrained backbone (MobileNetV2, ResNet50 on ImageNet) for the LRCN spatial encoder would likely push accuracy to 85%+ with less training time.
5. **No confusion matrix / per-class analysis.** You have a single test accuracy number. Which classes does LRCN confuse? That's interview-worthy insight you don't have captured.
6. **No 3D CNN comparison (C3D, I3D, R(2+1)D).** These are the modern baselines. You're comparing two 2015-era approaches.
7. **Holdout split is random, not subject-independent.** UCF50 has clips grouped by video source ("g01", "g02" in filenames). A truly clean test split excludes groups, not just clips — otherwise the same actor might appear in train and test.
8. **`predict_on_video` has a bug**: it overwrites `predicted_class_name` on every window, returning only the *last* window's prediction. For long videos it effectively discards earlier predictions. A real system would average or vote across windows.

## Your role and context

- **Solo project**, part of a Deep Learning presentation at IIIT Pune
- **Duration**: Sep 2024 – Dec 2024 per your resume
- **Deliverable**: trained models + notebook + presentation
- **Scope**: research comparison, not a productionized app

## Tech stack

| Component | Tech | Why |
|---|---|---|
| Framework | TensorFlow 2.10 + Keras | Standard, good GPU support, Keras's Sequential API is clean for these stacked architectures |
| Video I/O | OpenCV (`cv2`) | De facto library for video reading and frame manipulation |
| Numerics | NumPy (pinned `<2` for TF 2.10 compatibility) | Standard |
| Plotting | Matplotlib | Standard |
| Splits | scikit-learn `train_test_split` | Standard |
| Python | 3.10 | Required — TensorFlow 2.10 doesn't work with newer Python versions |

**Version pinning note:** `tensorflow==2.10.0` is chosen specifically because it's the last version with native Windows GPU support (via CUDA 11.2). Later versions require WSL on Windows. If asked about version choice, that's your real answer — not theoretical.

## Quick mental model (for interview prep)

Memorize these shapes and numbers:

- **Input video**: any length, any resolution
- **Sampled tensor**: `(20, 64, 64, 3)` — 20 frames, 64×64 pixels, 3 channels (RGB)
- **Batch tensor**: `(batch, 20, 64, 64, 3)`
- **Output**: `(batch, 50)` softmax over 50 classes
- **Split**: 75% train (of which 20% is val), 25% test. `seed=27`.
- **Training**: Adam, categorical cross-entropy, batch=8, epochs=100 with `patience=15` early stopping.
- **Winner**: LRCN at 74.99% / ~293K params / ~48s per epoch.
