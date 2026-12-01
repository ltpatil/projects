 # Human Motion Recognition — Resume Bullets (Old vs. New)

## What's wrong with the original bullets

**Original:**
> - Developed a deep learning-based video classification system using the UCF50 dataset to recognize human activities.
> - Implemented and compared ConvLSTM (61.76% accuracy) and LRCN (74.99% accuracy).

**Problems:**
1. **This is the least bad of your four projects**, actually. The numbers are there, it names the dataset, it specifies both architectures. Compared to the LLM Assemble and Sync-Genie originals, this is much better. But there's still room to improve.
2. **No "what I learned" or insight.** The bullet is a result report, not an engineering narrative. An interviewer asking "tell me about this project" gets no hook.
3. **Missing the key engineering insight** — LRCN has **fewer parameters** (293K vs 870K) and is **19× faster per epoch** (48s vs 900s). The *simpler* architecture won on every axis. That's the real story.
4. **"Deep learning-based video classification system"** is redundant filler. You're classifying video with deep learning — the word "system" adds nothing.
5. **No mention of the training infrastructure** — the pipeline (frames extraction, train/val/test split, early stopping), which is engineering work the accuracy numbers hide.

## Rewritten bullets

### Option A — 3 bullets, detailed (preferred)

**Human Motion Recognition — ConvLSTM vs. LRCN Comparison** | GitHub — Sep 2024 – Dec 2024
*Indian Institute of Information Technology, Pune*

- Built an end-to-end video classification pipeline in **TensorFlow/Keras** to recognize 50 human actions (Basketball, TaiChi, Fencing, etc.) from the UCF50 dataset (~6600 clips): OpenCV-based uniform frame sampling (20 frames per video, 64×64 resize + normalize), train/val/test split, Adam + categorical cross-entropy, `EarlyStopping(patience=15, restore_best_weights=True)` on `val_loss`.
- Implemented and compared two spatio-temporal architectures: **ConvLSTM** (4 × ConvLSTM2D + MaxPooling3D, ~870K params, 61.76% test acc) and **LRCN** (TimeDistributed Conv2D backbone → LSTM(64) → Dense, ~293K params, **74.99% test acc**) — finding the simpler, parameter-shared architecture **wins on every axis**: accuracy, parameter count, and **19× faster per-epoch training** (48s vs 900s).
- Analyzed the generalization gap (ConvLSTM: 98% train / 62% test → severe overfit; LRCN: 95% train / 75% test → moderate), attributed the gap to LRCN's weight sharing across timesteps acting as implicit regularization, and documented concrete improvements — pretrained backbone transfer, data augmentation, LR scheduling — that would push accuracy further.

### Option B — 3 bullets, tighter

**Human Motion Recognition** | GitHub — Sep 2024 – Dec 2024
*IIIT Pune — Deep Learning Course Project*

- Built a TensorFlow/Keras video classification pipeline for 50 human actions on the UCF50 dataset: OpenCV frame extraction (20 uniform samples, 64×64), train/val/test split, Adam + cross-entropy with early stopping on val-loss.
- Designed and compared two spatio-temporal models: **ConvLSTM** (870K params, joint space-time learning, 61.76%) vs. **LRCN** (293K params, CNN-then-LSTM decoupled, **74.99%**), a 13-point accuracy gap that also coincided with LRCN being **19× faster per epoch** (48s vs 900s).
- Diagnosed ConvLSTM's severe overfitting (98% train / 62% test) as a capacity-vs-data mismatch — LRCN's weight sharing across timesteps provides implicit regularization that scales better given the limited dataset.

### Option C — 2 bullets, compressed

- **Human Motion Recognition** (TensorFlow/Keras, UCF50, 50 classes) — Built and compared ConvLSTM (870K params, 61.76% acc) vs. LRCN (**293K params, 74.99% acc**); the simpler architecture won on accuracy AND was **19× faster per epoch** due to CNN weight sharing across timesteps.
- Full pipeline in OpenCV + TensorFlow: uniform frame sampling (20 per video, 64×64), Adam + cross-entropy training with `EarlyStopping(patience=15)`, and end-to-end video-to-class inference on held-out clips.

---

## Why these are better

| Problem in original | Fix in new version |
|---|---|
| Just two unadorned accuracy numbers | Frames the win as "simpler beat complex" with params + speed + accuracy |
| No engineering hook | Calls out the training infrastructure (frame sampling, split, early stopping, optimizer) |
| Missing the insight about overfitting | Explicitly mentions train/test gap and attributes it to parameter sharing / inductive bias |
| No "what next" | Adds concrete improvements the candidate understands (transfer learning, augmentation, LR schedules) — signals ML maturity |

## Words to keep / avoid

**Keep:**
- "ConvLSTM2D" (specific layer name)
- "TimeDistributed Conv2D backbone"
- "weight sharing across timesteps"
- "UCF50" (recognizable dataset name)
- "early stopping on val_loss"
- Exact numbers: 293K, 870K, 74.99%, 61.76%, 19× faster

**Avoid:**
- "Novel" or "state-of-the-art" — it's a comparison of two 2015-era architectures
- "Highly accurate" — 74.99% is moderate for UCF50; SOTA on this dataset is 95%+
- "Production-ready" — there's a real bug in `predict_on_video`
- "Robust pipeline" — generic filler; say what makes it robust or skip

## ATS / keyword coverage

- TensorFlow, Keras, Python
- Computer vision, video classification, action recognition
- Deep learning, LSTM, CNN, recurrent neural networks
- ConvLSTM, LRCN, spatiotemporal modeling
- OpenCV, video processing, frame extraction
- Training pipeline, early stopping, regularization, overfitting
- UCF50 dataset, supervised learning, multi-class classification
- Adam optimizer, categorical cross-entropy, softmax

## Delivery tips for the interview

1. **Lead with the insight, not the result.** "The interesting finding was that the *simpler* architecture — LRCN, with only ~300K parameters — beat the more complex ConvLSTM with 870K parameters on every axis. Accuracy, speed, generalization. That's the story."

2. **Explain the architectural distinction clearly.** This is where most candidates mumble. Practice the 30-second version: "ConvLSTM puts convolutions *inside* the LSTM cell, so one layer learns space and time jointly. LRCN keeps them separate — a regular CNN extracts spatial features per frame, then a single LSTM processes the sequence of feature vectors. LRCN's weight sharing across timesteps is implicit regularization, which mattered given our dataset size."

3. **Volunteer the overfitting observation.** "ConvLSTM hit 98% train accuracy and 62% test — severe overfitting. LRCN was 95% train, 75% test — still overfitting, but much less. That's the parameter count difference showing up."

4. **Have the modern alternatives ready.** If someone says "what would you do now" — pretrained backbone (frozen ResNet50 or MobileNetV2 for the LRCN CNN stack), data augmentation, 3D CNNs like I3D if computing allowed, or if they really push on SOTA — video transformers (TimeSformer, ViViT).

5. **Be honest about the `predict_on_video` bug if asked.** "There's actually a bug in that function — it overwrites the prediction each iteration rather than accumulating, so only the last window's prediction is returned. Real systems average or majority-vote across windows."
