# Human Motion Recognition — Architecture & Key Decisions

This doc is your whiteboard-ready reference for both models and the pipeline. Know the tensor shapes cold — they're the most common drill-down in ML interviews.

## High-level pipeline

```
┌─────────────────────────────────────────────────────────────────┐
│                      UCF50.zip (download manually)              │
│                 6600+ videos, 50 action classes                  │
└─────────────────────────┬───────────────────────────────────────┘
                          ▼
             [Cell 1] unzip to dataset/UCF50/
                          │
                          ▼
             [Cell 3] CLASSES_LIST = sorted(os.listdir(DATASET_DIR))
                          │
                          ▼
             [Cell 4] frames_extraction(video_path):
                        • cv2.VideoCapture(path)
                        • total_frames = video.get(CAP_PROP_FRAME_COUNT)
                        • skip = max(total // 20, 1)
                        • Loop 20 times:
                            - video.set(CAP_PROP_POS_FRAMES, i * skip)
                            - read frame
                            - resize to 64×64
                            - normalize /255
                        • return [20 frames]
                          │
                          ▼
             [Cell 5] create_dataset(): iterate every class, every video
                        • Only keep videos where we got exactly 20 frames
                        • features: (N, 20, 64, 64, 3)
                        • labels:   (N,) integer class indices
                          │
                          ▼
             [Cell 7] one_hot_encoded_labels = to_categorical(labels)
                        • labels: (N, 50)
                          │
                          ▼
             [Cell 8] train_test_split(test_size=0.25, shuffle=True, random_state=27)
                        • features_train: (0.75N, 20, 64, 64, 3)
                        • features_test:  (0.25N, 20, 64, 64, 3)
                          │
         ┌────────────────┴────────────────┐
         ▼                                 ▼
   [Cells 9-16] ConvLSTM                 [Cells 17-23] LRCN
   create_convlstm_model()               create_LRCN_model()
         │                                 │
         ▼                                 ▼
   compile(Adam, ce, acc)                compile(Adam, ce, acc)
   fit(                                  fit(
     epochs=100,                           epochs=100,
     batch_size=8,                         batch_size=8,
     val_split=0.2,                        val_split=0.2,
     callbacks=[                           callbacks=[
       EarlyStopping(                       EarlyStopping(
         patience=15,                         patience=15,
         restore_best                         restore_best
       )                                    )
     ]                                     ]
   )                                     )
         │                                 │
         ▼                                 ▼
   evaluate(test_set)                    evaluate(test_set)
   → 61.76% accuracy                     → 74.99% accuracy
         │                                 │
         ▼                                 ▼
   save convlstm_model_*.h5              save LRCN_model_*.h5
                          │
                          ▼
             [Cell 25] predict_on_video(video_path, 20):
                        • Sliding window of 20 frames
                        • For each complete window: LRCN.predict
                        • Keep last prediction (see weak-spots.md #8)
                          │
                          ▼
             [Cell 26] Random class, random video, print (actual, predicted)
```

## ConvLSTM architecture — layer-by-layer

**Tensor shapes at every step.** This is what interviewers ask you to walk through.

```
Input: (batch, 20, 64, 64, 3)   ← (batch, time, height, width, channels)
  │
  ▼
ConvLSTM2D(filters=8, kernel=3×3, return_sequences=True)
Output: (batch, 20, 64, 64, 8)   ← same spatial dims (padding='valid' default with kernel=3 would reduce;
                                   this uses 'valid' so really 62×62, but the max-pool after doesn't care)
Wait — default padding is 'valid' so kernel 3 would make it 62×62. Let's note: output is 62×62 with default.
  │
  ▼
MaxPooling3D(pool=(1, 2, 2))     ← pool only spatial, not temporal
Output: (batch, 20, 31, 31, 8)
  │
  ▼
TimeDistributed(Dropout(0.2))     ← drop 20% on each frame independently
  │
  ▼
ConvLSTM2D(filters=16, kernel=3×3)
Output: (batch, 20, ~29, ~29, 16)
  │
  ▼
MaxPooling3D(pool=(1, 2, 2))
Output: (batch, 20, ~14, ~14, 16)
  │
  ▼
TimeDistributed(Dropout(0.2))
  │
  ▼
ConvLSTM2D(filters=32, kernel=3×3)
Output: (batch, 20, ~12, ~12, 32)
  │
  ▼
MaxPooling3D(pool=(1, 2, 2))
Output: (batch, 20, ~6, ~6, 32)
  │
  ▼
TimeDistributed(Dropout(0.2))
  │
  ▼
ConvLSTM2D(filters=64, kernel=3×3)
Output: (batch, 20, ~4, ~4, 64)
  │
  ▼
MaxPooling3D(pool=(1, 2, 2))
Output: (batch, 20, ~2, ~2, 64)
  │
  ▼
Flatten()
Output: (batch, 20 * 2 * 2 * 64) = (batch, 5120)
  │
  ▼
Dense(50, softmax)
Output: (batch, 50)
```

**Key technical notes:**
- `return_sequences=True` is set on every ConvLSTM2D — so we preserve the time axis through the network, and Flatten collapses both time and space at the end.
- `recurrent_dropout=0.2` inside each ConvLSTM cell — this is dropout applied to the recurrent connections, different from standard dropout on inputs.
- `activation='tanh'` is used (the classical LSTM activation).
- `data_format='channels_last'` (which is Keras default on TF backend) — channels dimension comes last.
- Total parameters: ~870K.
- **Why this is slow:** each ConvLSTM cell does 8 convolutions internally (input gate, forget gate, cell candidate, output gate × W_x and W_h). Doing that for 20 timesteps × 4 layers = 640 convolutions per forward pass, per sample.

## LRCN architecture — layer-by-layer

```
Input: (batch, 20, 64, 64, 3)
  │
  ▼
TimeDistributed(Conv2D(32, 3×3, padding='same', relu))
Output: (batch, 20, 64, 64, 32)
  │
  ▼
TimeDistributed(MaxPooling2D(4×4))
Output: (batch, 20, 16, 16, 32)
  │
  ▼
TimeDistributed(Dropout(0.25))
  │
  ▼
TimeDistributed(Conv2D(64, 3×3, padding='same', relu))
Output: (batch, 20, 16, 16, 64)
  │
  ▼
TimeDistributed(MaxPooling2D(4×4))
Output: (batch, 20, 4, 4, 64)
  │
  ▼
TimeDistributed(Dropout(0.25))
  │
  ▼
TimeDistributed(Conv2D(128, 3×3, padding='same', relu))
Output: (batch, 20, 4, 4, 128)
  │
  ▼
TimeDistributed(MaxPooling2D(2×2))
Output: (batch, 20, 2, 2, 128)
  │
  ▼
TimeDistributed(Dropout(0.25))
  │
  ▼
TimeDistributed(Conv2D(128, 3×3, padding='same', relu))
Output: (batch, 20, 2, 2, 128)
  │
  ▼
TimeDistributed(MaxPooling2D(2×2))
Output: (batch, 20, 1, 1, 128)
  │
  ▼
TimeDistributed(Flatten())
Output: (batch, 20, 128)
  │
  ▼
LSTM(64)                          ← NO return_sequences → collapses time
Output: (batch, 64)
  │
  ▼
Dense(50, softmax)
Output: (batch, 50)
```

**Key technical notes:**
- `TimeDistributed(layer)` applies `layer` to every timestep independently. The Conv2D sees each frame as an independent image.
- The CNN backbone processes each of the 20 frames identically, producing a 128-dim feature vector per frame.
- After `TimeDistributed(Flatten())`, the tensor is `(batch, 20, 128)` — a sequence of 128-dim vectors, one per frame.
- The LSTM then processes this sequence with its own memory, outputting a single 64-dim vector (since `return_sequences=False` by default, only the last timestep's hidden state is returned).
- **Padding='same'** on all convs — preserves spatial dimensions so max-pools do all the downsampling. Cleaner shape math.
- Only ~293K parameters — much less than ConvLSTM. The CNN sharing weights across timesteps is the efficiency win.

## The 10 key architectural decisions

### Decision 1: 20 evenly-spaced frames per video

**What:** `skip_frames_window = max(total_frames // 20, 1)`. Sample frames at `[0, skip, 2*skip, ..., 19*skip]`.

**Why even spacing over other strategies:**
- **Alternative 1 — first 20 frames**: misses the rest of the video for long clips.
- **Alternative 2 — random 20 frames**: introduces training noise; different sample each epoch.
- **Alternative 3 — all frames, pad/truncate**: memory-prohibitive at 300+ frames per video × 6600 videos.
- **Even spacing**: deterministic, covers the whole video, same output every time.

**Tradeoff:** a fast action (0.5s of punching) at 30fps has 15 frames; evenly-spacing 20 across it still catches them all. A slow action (10s of TaiChi) gets 20 samples at 0.5s intervals, which might miss fast transitions.

### Decision 2: 64×64 input resolution

**What:** `IMAGE_HEIGHT = IMAGE_WIDTH = 64`.

**Why:**
- Dramatically smaller memory footprint — `(N, 20, 64, 64, 3)` at N≈6000 is ~1.5GB in memory, manageable on a typical ML workstation.
- Training time drops by ~4× vs 128×128.
- ConvLSTM's memory usage grows with spatial size × time × filters; 64×64 was the biggest size that fit.

**Tradeoff:** lose fine-grained details. Distinguishing PlayingGuitar from PlayingViolin requires seeing the instrument shape — at 64×64 it's ~800 pixels of instrument, which might not be enough.

### Decision 3: Normalization by /255 (no mean-subtraction)

**What:** `normalized_frame = resized_frame / 255`. Pixel values now in `[0, 1]`.

**Why not ImageNet mean-subtraction?** Because you trained from scratch (no pretrained backbone). Mean-subtraction is specifically useful when fine-tuning a model pretrained on ImageNet's mean, because the model expects centered inputs.

**Could be improved to:** `frame = (frame - mean) / std` with per-channel mean/std computed over the training set. Might help ConvLSTM stability.

### Decision 4: One-hot encoding for labels

**What:** `to_categorical(labels)` → `(N, 50)` boolean matrix where row i has 1 in column `label[i]`.

**Why:** required by `categorical_crossentropy` loss. If you used `sparse_categorical_crossentropy` you could skip this step — labels stay as integers. Both work; one-hot is more explicit.

### Decision 5: 75/25 train/test, then 80/20 train/val inside fit

**What:**
- `train_test_split(test_size=0.25)` — holdout test set.
- `model.fit(..., validation_split=0.2)` — further split training into 80% train / 20% val.

So final split is: 60% train, 15% val, 25% test.

**Why:** Val is used for early stopping + monitoring. Test is the final unseen evaluation. Keeping them separate is standard ML hygiene.

**Weak point:** `validation_split=0.2` inside Keras takes the *last* 20% of the training set, not a random 20%. Since `train_test_split` already shuffles, this is fine — but the chained split could bite you in a different setup.

### Decision 6: Early stopping with `patience=15`, `restore_best_weights=True`

**What:** Train for up to 100 epochs, stop if `val_loss` doesn't improve for 15 consecutive epochs. Restore the weights from the epoch with the best val_loss.

**Why 15?** Long enough to ride through temporary plateaus (a few epochs where val_loss ticks up before resuming descent). Short enough to save compute. 10–20 is the common range.

**`restore_best_weights`**: after training stops, the model's weights are set back to the best epoch's. Otherwise you'd have the weights from the last (worse) epoch.

**Monitor `val_loss`, not `val_accuracy`**: loss is more sensitive — accuracy can plateau for many epochs while loss is still improving. Standard practice.

### Decision 7: Batch size = 8

**What:** `batch_size = 8`.

**Why small?** Video tensors are huge — each sample is `20×64×64×3 = 245,760` values × 4 bytes = ~1MB in float32. Batch of 8 = ~8MB per batch. Bigger batches risk GPU OOM on midrange cards (especially for ConvLSTM which has large intermediate activations).

**Tradeoff:** small batch = more gradient noise = slower convergence per-epoch but sometimes better generalization (since noise acts as regularization). For video models, batch=8 is typical.

### Decision 8: Adam optimizer with default learning rate

**What:** `optimizer='Adam'` — which uses LR=0.001 by default.

**Why:** Adam is the safe default. Adaptive learning rates per-parameter, converges reasonably on most problems without tuning.

**Could be improved to:** schedule a learning rate decay (CosineAnnealing or ReduceLROnPlateau). Would probably squeeze out another 1-3% accuracy.

### Decision 9: Categorical cross-entropy loss

**What:** `loss='categorical_crossentropy'` pairs with softmax output and one-hot labels.

**Why:** Standard multi-class classification loss. Directly penalizes confident-wrong predictions more than mildly-wrong ones.

### Decision 10: Seed=27 for reproducibility

**What:** `seed_constant = 27` set on numpy, random, tf.

**Why:** Reproducible splits and initialization. You can re-run the notebook and get nearly identical results (modulo GPU nondeterminism).

**Weak point:** even with seeds, GPU operations like ConvLSTM2D aren't fully deterministic — cudNN kernels have small randomness. For fully deterministic training you'd need `tf.config.experimental.enable_op_determinism()`.

## ConvLSTM vs LRCN — the comparison table for interviews

| Aspect | ConvLSTM | LRCN |
|---|---|---|
| Spatial and temporal | Jointly learned (ConvLSTM cells) | Decoupled (CNN then LSTM) |
| Parameter count | ~870K | ~293K |
| Time per epoch | ~900s | ~48s |
| Test accuracy | 61.76% | **74.99%** |
| Train accuracy | 98% | 95% |
| Overfitting | Severe | Moderate |
| Epochs to early stop | 19 | 51 |
| Activation | tanh (LSTM-native) | ReLU on CNN, tanh on LSTM |
| Recurrent dropout | 0.2 | None |
| Standard dropout | 0.2 (TimeDistributed) | 0.25 (TimeDistributed) |
| Max pooling | 3D (keeps time axis) | 2D (per frame via TimeDistributed) |
| Final classification | Flatten all time×space → Dense | LSTM final hidden state → Dense |

## Why LRCN won — three reasons

**1. Inductive bias match.** LRCN's "extract spatial features, then model temporal" is closer to how vision works biologically (retina → V1 → higher cortex → temporal integration). ConvLSTM's joint learning is more general but requires more data to converge.

**2. Parameter efficiency.** Each TimeDistributed Conv2D layer shares its weights across all 20 timesteps. That's implicit regularization — it forces the network to learn a *single* spatial feature extractor that works for all frames. ConvLSTM doesn't have this sharing — each ConvLSTM cell's recurrent-weights are separate from its input-weights.

**3. LSTM's final hidden state carries everything.** LRCN's `LSTM(64)` squeezes the whole sequence into a 64-dim bottleneck before classification. That bottleneck forces the model to keep only the temporally-relevant information, which is generalization-friendly. ConvLSTM's Flatten preserves everything, which is overfitting-friendly.

## Complete `predict_on_video` flow (with bug noted)

```
predict_on_video(video_path, SEQUENCE_LENGTH=20):
  open video
  frames_queue = deque(maxlen=20)
  predicted_class_name = ''
  while video has frames:
     resize + normalize
     append to frames_queue
     if len(queue) == 20:
        predict on current 20-frame window
        predicted_class_name = CLASSES_LIST[argmax]
  return predicted_class_name
```

**The bug (cell 25):** The prediction updates a single variable every time the queue is full. So for a 30-frame video, the prediction is based on frames 11-30 (overwriting the frames 1-20 prediction). For a 60-frame video, it's only frames 41-60. The earlier predictions are discarded — they're silently computed and thrown away.

**Fix:** collect predictions, then either:
- Average the softmax probabilities across windows and argmax
- Majority-vote the argmax across windows
- Return predictions at each timestep for a more informative output

This is the #1 thing I'd flag in a code review — and it's also #1 on the "what you would do differently" interview answer.

## Modern alternatives (for scaling / "what would you do next")

Don't list these proactively — but if asked "what modern approach would you take":

1. **3D CNN (C3D, I3D, R(2+1)D)**: true 3D convolutions over (time, height, width). Works well when pretrained on large video datasets like Kinetics.
2. **Two-stream networks**: one CNN sees RGB frames, another sees optical flow. Concatenated features. Historical strong baseline.
3. **SlowFast**: two parallel CNNs, one processing at low frame-rate for coarse semantics, one at high frame-rate for motion. A common go-to now.
4. **Video Transformer (TimeSformer, ViViT, MViT)**: attention over space and time. State-of-the-art in 2024+ on Kinetics and similar benchmarks.
5. **Pretrained backbone + temporal head**: MobileNetV2 or ResNet50 pretrained on ImageNet as the per-frame feature extractor, then a lightweight temporal module (transformer, LSTM, or TSM) on top. Practical and fast-training.

For this project, the closest win without rewriting: **transfer-learned LRCN** (replace the Conv2D stack with a frozen ImageNet ResNet50, train only the LSTM head). Would likely push accuracy to 85%+ in half the epochs.
