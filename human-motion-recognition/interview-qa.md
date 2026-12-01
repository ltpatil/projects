# Human Motion Recognition — Interview Q&A

Three tiers of questions with first-person answers.

---

## TIER 1 — Surface questions (everyone asks)

### Q1. "Walk me through this project."

**A.** "It's a video-classification comparison study. I trained two different deep learning architectures to recognize 50 human actions — like Basketball, TaiChi, Fencing, Diving — from the UCF50 dataset. The interesting finding is that the *simpler* architecture, LRCN, with about a third of the parameters, beat the more complex ConvLSTM on every axis: accuracy, generalization, and training speed. 74.99% vs 61.76% test accuracy, 293K vs 870K params, and 19× faster per epoch."

### Q2. "What was your role?"

**A.** "Solo project as part of my Deep Learning course at IIIT Pune, September to December 2024. I built the entire pipeline end-to-end — data loading with OpenCV, the two model architectures in Keras, the training loop with early stopping, evaluation, plus a `predict_on_video` helper for inference on new clips."

### Q3. "What's the dataset?"

**A.** "UCF50 — 50 action classes, around 6600 YouTube-style clips. Common classes include Basketball, Fencing, HorseRiding, TaiChi, Drumming. Standard benchmark for action recognition. Its bigger sibling is UCF101."

### Q4. "What's the tech stack?"

**A.** "TensorFlow 2.10 with the Keras API, OpenCV for video reading and frame preprocessing, NumPy for arrays, sklearn for the train/test split, matplotlib for training curves. Python 3.10 specifically, because TensorFlow 2.10 is the last version with native Windows GPU support — later versions need WSL on Windows."

### Q5. "What are the two architectures?"

**A.** "ConvLSTM and LRCN. They represent two different philosophies for handling video.

**ConvLSTM** puts 2D convolutions *inside* the LSTM cell — so each cell operates on a feature map instead of a flat vector. One layer learns space and time jointly. My model has four stacked ConvLSTM2D layers with 8, 16, 32, 64 filters, interspersed with MaxPooling3D and TimeDistributed Dropout.

**LRCN** — Long-term Recurrent Convolutional Networks — decouples the two problems. A regular CNN extracts spatial features from each frame independently using `TimeDistributed(Conv2D(...))`. Then you have a sequence of per-frame feature vectors, which you feed to an LSTM. My implementation has four TimeDistributed Conv2D blocks followed by `LSTM(64)` and a Dense softmax."

### Q6. "Why did LRCN win?"

**A.** "Three reasons. First, parameter sharing — LRCN's TimeDistributed Conv2D applies the same filters to every frame, so the CNN has to learn features that generalize across all frames. That's implicit regularization. Second, LRCN's LSTM takes only its final hidden state (a 64-dim vector) into the classifier, which forces a bottleneck that discards noise. ConvLSTM's Flatten preserves the whole spatio-temporal tensor, which is easier to overfit. Third, LRCN simply has fewer parameters — 293K vs 870K. Given the UCF50 data size, the lower capacity was a better match."

### Q7. "What's the pipeline — end to end?"

**A.** "Five steps. One, I read each video with OpenCV and sample 20 evenly-spaced frames using `CAP_PROP_POS_FRAMES`. Two, each frame is resized to 64×64 and normalized to [0,1]. Three, I build a big tensor of shape `(N, 20, 64, 64, 3)` by iterating all class folders. Four, 75/25 train/test split with sklearn, then Keras's `validation_split=0.2` carves out an additional 20% of training data for validation. Five, train with Adam and categorical cross-entropy for up to 100 epochs, with `EarlyStopping(patience=15, restore_best_weights=True)` on val_loss. After training I evaluate on the held-out test set and save the model with the accuracy in the filename."

---

## TIER 2 — Technical deep-dive

### Q8. "Walk me through a ConvLSTM cell."

**A.** "A regular LSTM cell has four gates — input, forget, cell-candidate, output — and each gate computes `sigma(W_x @ x_t + W_h @ h_{t-1} + b)`. Two matrix multiplies plus a bias, per gate, per timestep.

ConvLSTM replaces those matrix multiplies with 2D convolutions. So the input x_t is now a feature map (H × W × C), not a flat vector. The hidden state h_{t-1} is also a feature map. Each gate's W_x and W_h become convolution kernels. The operation becomes `sigma(conv(W_x, x_t) + conv(W_h, h_{t-1}) + b)`.

What you get is a recurrent cell that preserves spatial structure through time. In a regular LSTM, you'd have to flatten the image first, losing spatial locality. ConvLSTM keeps it."

### Q9. "What's `TimeDistributed` and why do you need it?"

**A.** "`TimeDistributed(layer)` applies `layer` independently to every timestep of a sequence input. So `TimeDistributed(Conv2D(32, 3))` takes a tensor of shape `(batch, T, H, W, C)` and applies the same Conv2D to each of T timesteps, producing `(batch, T, H', W', 32)`.

You need it because Keras's regular layers assume the tensor has shape `(batch, H, W, C)` — no time axis. `TimeDistributed` is the adapter that lets you stack normal Keras layers into a temporal pipeline.

In LRCN, every layer in the CNN backbone is wrapped with `TimeDistributed`. This is what makes LRCN efficient — the weights are shared across all 20 timesteps, so training a good spatial feature extractor benefits from 20× more effective data."

### Q10. "Why 20 frames per video, and why evenly spaced?"

**A.** "Three alternatives I considered:
- **First 20 frames**: misses the rest of a long video.
- **Random sampling**: introduces epoch-to-epoch noise that makes training less stable.
- **All frames**: memory-prohibitive — 6000 videos × 300 frames × 64×64×3 is terabytes.

**Even spacing** (at interval `total_frames / 20`) covers the whole video deterministically. Same output every epoch for the same video. 20 is big enough to capture most action patterns but small enough to fit in GPU memory."

### Q11. "Why 64×64 resolution?"

**A.** "Memory. Video tensors are enormous — at 224×224 (typical for image classification), each sample is `20 × 224 × 224 × 3 × 4 bytes = 12 MB`. A batch of 8 is 96 MB just for inputs, before any activations. On a mid-range GPU, ConvLSTM2D's activation footprint would OOM quickly.

64×64 brings each sample down to about 1 MB. The tradeoff is loss of fine-grained detail — distinguishing PlayingGuitar from PlayingViolin based on instrument shape gets harder. But for coarse action classification it's acceptable."

### Q12. "What's the train/val/test split?"

**A.** "I use sklearn's `train_test_split` with `test_size=0.25` and `shuffle=True` — so 75% train, 25% test. Then inside `model.fit`, I pass `validation_split=0.2` which takes the last 20% of training data as validation. Final split: 60% train, 15% val, 25% test.

Test set is strict hold-out — only used once after training for the final evaluation. Val set drives early stopping."

### Q13. "How does early stopping work here?"

**A.** "I use Keras's `EarlyStopping(monitor='val_loss', patience=15, mode='min', restore_best_weights=True)`. What that means: track the validation loss every epoch. If it doesn't improve for 15 consecutive epochs, stop training. When stopping, restore the model's weights to the best epoch's values — so you end up with the best model, not the last.

I monitor val_loss, not val_accuracy, because loss is a smoother signal. Accuracy can plateau for several epochs while loss is still meaningfully improving. Patience of 15 rides through short-term noise."

### Q14. "Why Adam optimizer, and why the default learning rate?"

**A.** "Adam is the safe default — per-parameter adaptive learning rates, good convergence on most problems without tuning. The default LR=0.001 worked well enough for this project.

If I were pushing for another 2-3% accuracy, I'd add a learning rate schedule — `ReduceLROnPlateau` to cut LR by a factor of 2 when val_loss plateaus, or a cosine annealing schedule. But for a comparison study, defaults are fine because they're applied identically to both models — the comparison is fair."

### Q15. "Why batch size 8?"

**A.** "Memory constraints. Each video tensor is ~1 MB in float32. Batch of 8 is ~8 MB per batch of inputs, plus ConvLSTM2D's intermediate activations multiply that by several times. At batch size 32 or 64, ConvLSTM OOMs. 8 is the largest batch both models can handle on my GPU.

Small batch sizes also have a regularization effect — noisier gradients act like a form of SGD noise, which can help generalization. It's a happy byproduct of the memory constraint."

### Q16. "What's the output shape of each layer?"

**A.** (Walk through the shapes for one model — use architecture.md for reference.)

"For LRCN:
- Input: `(batch, 20, 64, 64, 3)`
- After first TimeDistributed Conv2D(32) with padding='same': `(batch, 20, 64, 64, 32)`
- After MaxPool(4×4): `(batch, 20, 16, 16, 32)`
- After second block (Conv2D(64), MaxPool(4×4)): `(batch, 20, 4, 4, 64)`
- After third block (Conv2D(128), MaxPool(2×2)): `(batch, 20, 2, 2, 128)`
- After fourth block (Conv2D(128), MaxPool(2×2)): `(batch, 20, 1, 1, 128)`
- TimeDistributed Flatten: `(batch, 20, 128)` — sequence of 128-dim vectors
- LSTM(64) without return_sequences: `(batch, 64)` — just the final hidden state
- Dense(50, softmax): `(batch, 50)`"

### Q17. "Why softmax and categorical cross-entropy?"

**A.** "Multi-class single-label classification. Softmax turns logits into a probability distribution over the 50 classes that sums to 1. Categorical cross-entropy is the negative log-likelihood of the true class under that distribution — it directly penalizes confident-wrong predictions more than slightly-wrong ones.

If I was using integer labels instead of one-hot, I'd use `sparse_categorical_crossentropy` — same math, different input format."

### Q18. "Why does ConvLSTM overfit so badly?"

**A.** "Three reasons I diagnosed. First, the parameter count — 870K parameters on ~4000 training samples (after train/val split) is a capacity-to-data ratio that's hard to regularize out. Second, no weight sharing across timesteps — unlike LRCN's TimeDistributed Conv2D, ConvLSTM's cells have separate recurrent-weight matrices that all grow with the problem size. Third, Flatten at the end preserves the full spatio-temporal tensor, which is a lot of representational capacity to project to 50 classes via a single Dense layer — easy to memorize training data."

### Q19. "How would you close the gap for ConvLSTM?"

**A.** "Five things in rough order of impact:
1. Data augmentation — random horizontal flips, mild brightness jitter, random crops. Standard and effective for video.
2. Stronger dropout — bump recurrent_dropout and regular dropout higher, maybe 0.4-0.5.
3. Regularize with L2 on the ConvLSTM kernels.
4. Use a larger and more diverse dataset — the true bottleneck is data volume at this capacity.
5. Reduce model capacity — fewer filters per ConvLSTM layer."

### Q20. "What would you do if you restarted this project today?"

**A.** "Four big things:

First, transfer learning. I'd use a pretrained ImageNet backbone — MobileNetV2 or EfficientNet — as the LRCN spatial extractor, with frozen or partially-frozen weights. That would likely push accuracy to 85%+.

Second, use a 3D CNN baseline like I3D or R(2+1)D. These are modern standards for action recognition and would provide a stronger reference than the 2015-era ConvLSTM.

Third, data augmentation and a `tf.data.Dataset` pipeline that streams from disk instead of loading all videos into RAM — would let me scale to the full UCF101 or Kinetics datasets.

Fourth, a confusion matrix and per-class accuracy. Which classes are confused for which? That's where real insight comes from, and I don't have it in this project."

### Q21. "How would you productionize this?"

**A.** "Several steps beyond the notebook. Strip training out into `train.py` and inference into `infer.py`. Move hyperparameters into a YAML config. Add proper logging, ideally with MLflow or Weights & Biases for experiment tracking. Use `tf.data.Dataset.from_tensor_slices` with `.cache().prefetch(AUTOTUNE)` for training data pipelining instead of in-memory tensors. Save model checkpoints every epoch, not just at the end. Wrap the inference function with a FastAPI endpoint, containerize with Docker, deploy to a GPU-backed server for real-time video prediction. Add model versioning — current filename-embedded metrics are a toy version of that."

### Q22. "What's the difference between 'predict on a video' and 'predict on a clip'?"

**A.** "Training uses 20-frame clips — fixed-size inputs. The `predict_on_video` function extends this to arbitrary-length videos by sliding a 20-frame window through the video and predicting on each window. The right way to aggregate is either to average the softmax probabilities across windows or majority-vote the class predictions. My current implementation has a bug here — it overwrites the prediction on every window and returns only the last one, which is wrong. A real fix would accumulate predictions and aggregate."

### Q23. "How do you know the model isn't just memorizing?"

**A.** "Three signals. First, I have a held-out test set — 25% of the data the model never trained on. LRCN's test accuracy is 74.99%, which is real generalization, not memorization. Second, train/val gap: LRCN is 95%/75% — overfitting-ish but bounded. Third, the demo on a random video correctly predicted Fencing — though to be fair, that video was from the training data, so it's not a true generalization test.

A cleaner evaluation would use UCF50's subject-independent split — the `g01`, `g02` group identifiers in filenames indicate different video sources. Splitting by group rather than random would prevent the same actor appearing in both train and test."

### Q24. "Why TensorFlow 2.10 specifically?"

**A.** "It's the last TensorFlow version with native Windows GPU support through CUDA. TF 2.11 and later require WSL (Windows Subsystem for Linux) for GPU acceleration. Pinning 2.10 meant my training actually used the GPU without setup friction. Also forced Python 3.10, since TF 2.10 was built against that."

### Q25. "What's the single biggest thing you learned?"

**A.** "That the number of parameters isn't a proxy for model quality. ConvLSTM has 3× the parameters and 19× the training cost per epoch, and it performed *worse*. LRCN's architecture — weight-shared CNN then recurrent aggregation — has better inductive bias for the problem, and that beat raw capacity. It's a reminder that architecture matters more than size at smaller data scales."

---

## TIER 3 — Trap questions

### Q26. "Your `predict_on_video` function seems to only return the last window's prediction — is that intentional?"

**A.** "Good catch — it's a bug. The assignment `predicted_class_name = CLASSES_LIST[...]` overwrites every iteration, so only the last sliding-window prediction is returned. For short videos (20-40 frames) this is fine — only one or two windows. For longer videos it's actively misleading because earlier windows' predictions are discarded. The fix is to accumulate predictions in a list, then average the probabilities or majority-vote the argmax at the end."

### Q27. "Your features array is loaded entirely into RAM — what if the dataset were 10× larger?"

**A.** "It would OOM. Current approach holds ~12 GB of float64 data in memory for 6000 videos. At 60,000 videos that's 120 GB — impossible. The right solution is `tf.data.Dataset.from_generator` or a custom `keras.utils.Sequence` that loads batches lazily from disk. You pair it with `.prefetch(AUTOTUNE)` to overlap I/O with compute."

### Q28. "You call `/255` on a uint8 frame — you end up with float64. Wasteful?"

**A.** "Yes. The division promotes to float64 by default. Casting to float32 with `.astype(np.float32)` after normalization halves memory. For a large dataset this is significant. Small change, worth doing."

### Q29. "You don't pass `random_state` to the inner `validation_split` — is the val set reproducible?"

**A.** "Keras's `validation_split` takes the *last* 20% of the training data — it's deterministic given a fixed training order. Since `train_test_split` already shuffled with `random_state=seed_constant`, the training set is reproducible, and therefore the last 20% is reproducible. It works but relies on that chain — if someone reshuffles training data elsewhere, the val set changes silently. Cleaner would be an explicit second `train_test_split`."

### Q30. "UCF50 clips are grouped by video source — are you checking for group-level data leakage?"

**A.** "No — my split is random across all clips. UCF50 filenames include a group identifier like `g01`, `g02`, which usually corresponds to a specific source video. Same group = likely same actor, same environment. A random split means the same actor can appear in both train and test, which inflates test accuracy.

The research-grade evaluation is the subject-independent split: holdout entire groups, not random clips. My 74.99% might be optimistic by a few points because of this. It's a meaningful methodology critique."

### Q31. "Your frames are BGR because OpenCV, not RGB. Is the model training on the right colors?"

**A.** "The model only ever sees the output of `frames_extraction`, which returns BGR. So as long as inference uses the same function, it's internally consistent. The failure mode is someone loading a video with PIL (which gives RGB) and running inference — that would swap the R and B channels and confuse the model. A robust implementation would have a single canonical color order enforced at both training and inference boundaries."

### Q32. "You don't seem to have a confusion matrix — how do you know LRCN's 75% is balanced across classes?"

**A.** "I don't. With 50 balanced classes, random chance is 2%, so 75% is well above random — but it might be uneven. Some classes like HorseRace vs HorseRiding are visually similar; others like YoYo vs Diving are distinct. Without a confusion matrix, I don't know which are confused. If I were rebuilding this, adding `sklearn.metrics.confusion_matrix` and a heatmap would be the first debugging step."

### Q33. "Your `.gitignore` has 3 entries but the `.h5` files are committed — intentional?"

**A.** "The trained models are committed on purpose so someone cloning the repo can use the pretrained weights without running training. For a bigger codebase I'd use Git LFS or host the models separately, but 3.4MB + 1.5MB is small enough to commit directly."

### Q34. "Your ConvLSTM uses `padding='valid'` by default — shouldn't that shrink the spatial dims?"

**A.** "Yes, the default padding in ConvLSTM2D is 'valid', which shrinks height and width by (kernel-1) each layer. The MaxPooling3D then downsamples 2×2 on top of that. My architecture diagrams approximate this — the exact shapes are slightly smaller than the 'same' padding case. For a presentation I'd do the math precisely. Not a bug, just imprecise documentation in my own notes."

### Q35. "You hard-coded `'Adam'` as a string — what's happening under the hood?"

**A.** "Keras accepts optimizer names as strings or objects. Passing `'Adam'` instantiates `keras.optimizers.Adam()` with default hyperparameters — LR=0.001, beta_1=0.9, beta_2=0.999, epsilon=1e-7. For a comparison study where I want both models to use the same settings, the string is fine. For tuning, I'd instantiate `Adam(learning_rate=...)` to control it."

### Q36. "If you had a GPU with more memory, what's the first thing you'd change?"

**A.** "Resolution. 64×64 is aggressive. 128×128 would preserve more detail and likely boost accuracy. Second, batch size — bumping from 8 to 32 or 64 would stabilize gradients and speed up training. Third, deeper CNN backbones — adding more Conv layers to LRCN would be cheap with more memory."

### Q37. "You evaluate on test once and report 74.99%. What's the error bar?"

**A.** "I don't have one. A single evaluation gives a point estimate. For reported research, you'd rerun training with different random seeds (say 5 runs) and report mean ± std. That tells you whether LRCN beating ConvLSTM by 13 points is robust or could be luck. For a course project, one run is standard. For research publication, multiple seeds are expected."

### Q38. "Could your LSTM remember 20 timesteps reliably? Or are you hitting vanishing gradient issues?"

**A.** "20 timesteps is within LSTM's comfortable range — LSTMs were designed to capture sequences of hundreds of steps. The gated architecture solves the vanishing gradient problem that afflicted plain RNNs. So no, 20 is short. If I were working with longer videos (300+ frames), I'd consider a hierarchical approach — segment-level embeddings then a top-level sequence model — or a transformer with sinusoidal time encoding."

### Q39. "Why not just use a 3D CNN?"

**A.** "Fair question. 3D CNNs (C3D, I3D, R(2+1)D) are the modern standard for action recognition — they learn spatio-temporal kernels directly. My project scoped to comparing the two 2015-era recurrent approaches specifically. A 3D CNN comparison is the natural extension — I mentioned it in the 'what's next' section of my analysis."

### Q40. "Show me the tests."

**A.** "No tests — it's a research notebook, not a library. If I were productizing, I'd test: (1) `frames_extraction` on edge cases (corrupted video, short video, different codecs), (2) `create_dataset` on an empty class directory, (3) the model output shape matches expectations, (4) a small end-to-end smoke test that loads a model and runs inference on a single video."

---

## Quick-fire cheat sheet

- **Dataset**: UCF50, 50 action classes, ~6600 clips
- **Sampling**: 20 evenly-spaced frames per video, `skip = total_frames / 20`
- **Resolution**: 64×64, normalized `/255`
- **Split**: 75/25 train/test, then 80/20 train/val inside fit → **60% train, 15% val, 25% test**
- **Seeds**: 27, set on numpy + random + tensorflow
- **Optimizer**: Adam with default LR=0.001
- **Loss**: categorical_crossentropy
- **Batch size**: 8, epochs: 100 max
- **Early stopping**: `patience=15`, `monitor='val_loss'`, `restore_best_weights=True`
- **ConvLSTM**: 4 × ConvLSTM2D (8, 16, 32, 64 filters) + MaxPool3D + TimeDistributed Dropout → Flatten → Dense(50) | 870K params | 61.76% | ~900s/epoch
- **LRCN**: 4 × TimeDistributed Conv2D (32, 64, 128, 128) + MaxPool2D + Dropout → TimeDistributed Flatten → LSTM(64) → Dense(50) | 293K params | **74.99%** | ~48s/epoch
- **Key insight**: parameter sharing across timesteps (LRCN) > joint space-time learning (ConvLSTM) at this data scale
- **Known bug**: `predict_on_video` overwrites prediction each iteration; should aggregate across windows
