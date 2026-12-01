# Human Motion Recognition — Weak Spots (Attack Surface)

Every weakness in the project. See them before interviewers do.

**Same principle as always:** acknowledge honestly, name the tradeoff, describe the fix.

---

## 1. `predict_on_video` has a real bug

**The problem (cell 25):**
```python
if len(frames_queue) == SEQUENCE_LENGTH:
    predicted_labels_probabilities = LRCN_model.predict(np.expand_dims(frames_queue, axis=0))[0]
    predicted_label = np.argmax(predicted_labels_probabilities)
    predicted_class_name = CLASSES_LIST[predicted_label]   # <-- overwrites, doesn't accumulate
```

Every new window overwrites the prediction. For a 60-frame video, you compute 41 predictions and throw away the first 40.

**How to respond:** "Real bug. The fix is to accumulate predictions across windows and aggregate at the end — average the softmax probabilities, or majority-vote the argmax. It's also performance-expensive to call `.predict()` in a tight loop; batching the windows into a single `.predict()` call would be a lot faster. Both fixes together are ~15 lines."

---

## 2. Aggressive input downsampling (64×64) hurts fine-grained classes

**The problem:** UCF50 includes visually similar pairs — HorseRiding vs HorseRace, PlayingGuitar vs PlayingViolin. At 64×64, critical details (instrument shape, pose) get lost in ~4000 pixels total.

**How to respond:** "Memory-driven choice. At 64×64 my training tensor fits in RAM and ConvLSTM doesn't OOM on an 8GB GPU. Bumping to 128×128 would 4× the memory and 2-4× the training time, but likely meaningfully improve accuracy. With a bigger GPU or `tf.data` streaming, 128×128 or 224×224 would be the upgrade."

---

## 3. No data augmentation

**The problem:** No flips, no crops, no brightness jitter, no rotation, no temporal jitter. Standard tools for vision; completely absent here.

**How to respond:** "Standard miss. Random horizontal flips alone would likely close a few points of the overfitting gap. A `tf.keras.Sequential` preprocessing layer or an `ImageDataGenerator` (applied per-frame with consistent seed across the 20 frames of a video) would be the clean fix. I didn't do it because the scope was architecture comparison, not maxing out accuracy — but for absolute performance it's the lowest-hanging fruit."

---

## 4. No transfer learning

**The problem:** Both CNN backbones trained from scratch. A random-init Conv2D(32) is wasting training epochs learning low-level filters (edges, textures) that ImageNet-pretrained models already know.

**How to respond:** "Big missed opportunity. Using a frozen MobileNetV2 or ResNet50 as the LRCN's spatial feature extractor, with TimeDistributed applied to the backbone, would probably push accuracy to 85%+ and cut training time. It's the first thing I'd change if I rebuilt this."

---

## 5. No confusion matrix or per-class accuracy

**The problem:** A single 74.99% accuracy number hides whether the model is strong across all 50 classes or weak on a subset. Without per-class breakdown, you can't tell.

**How to respond:** "I don't have this and it's a real gap for the analysis. `sklearn.metrics.confusion_matrix` on test predictions, visualized as a heatmap, would show which pairs of classes are confused. I'd add it if I returned to this project."

---

## 6. Random train/test split ignores UCF50 groups

**The problem:** UCF50 filenames contain group identifiers like `g01_c01`, `g02_c03` — groups typically correspond to a specific source video / actor. A random 75/25 split likely leaks clips from the same actor into both train and test. Real-world generalization is worse than the reported 74.99%.

**How to respond:** "Methodology gap. The correct evaluation uses group-wise splits where entire groups are held out, not random clips. My 74.99% is probably optimistic by a few points. The research-standard evaluation for UCF50 uses three-fold group-wise splits. If I productionized this, that's the evaluation I'd use."

---

## 7. Tiny test set evaluation — no confidence intervals

**The problem:** Single training run, single evaluation. No error bars. A 13-point gap between LRCN and ConvLSTM might be real, or could partly be run-to-run variance.

**How to respond:** "One seed, one run, single number. For a robust claim, I'd rerun both models with 5 different seeds and report mean ± std. The gap is so large (13 points) that it's almost certainly real, but statistically I should be reporting a confidence interval."

---

## 8. Whole dataset loaded into RAM

**The problem:** `create_dataset` builds a single NumPy array of shape `(N, 20, 64, 64, 3)` which lives entirely in memory. At ~6000 videos this is ~6-12 GB in float32/float64. Doesn't scale to bigger datasets.

**How to respond:** "Prototype-scale design. For UCF101 or Kinetics I'd need `tf.data.Dataset.from_generator` with a Python generator that reads videos lazily from disk, paired with `.batch().prefetch(AUTOTUNE)` to overlap I/O and compute. The current approach is fine for UCF50 on a workstation, but not beyond."

---

## 9. float64 normalization wastes memory

**The problem:** `frame / 255` promotes uint8 to float64 (8 bytes per value). Most training work happens in float32 (4 bytes) with no accuracy loss for CNN training.

**How to respond:** "Easy win. Adding `.astype(np.float32)` after normalization would halve the memory footprint from ~12 GB to ~6 GB. Missed it because Keras silently casts internally, so training works either way — but the in-RAM representation is wasteful."

---

## 10. No learning rate schedule

**The problem:** Fixed LR=0.001 throughout training. Common knowledge: LR decay toward the end of training helps fine-tune the loss surface.

**How to respond:** "Fixed LR. Adding `ReduceLROnPlateau(monitor='val_loss', factor=0.5, patience=5)` or a cosine annealing schedule would probably squeeze another 1-3 points of accuracy. Standard technique, I just didn't do it."

---

## 11. No checkpoint during training

**The problem:** Only the final best-weights-restored model is saved, at the end of training (Cell 13, 21). If training crashes at epoch 40 (power, OOM, notebook disconnects), everything is lost.

**How to respond:** "Missing `ModelCheckpoint` callback. `ModelCheckpoint('best.h5', monitor='val_loss', save_best_only=True)` would save the best model every epoch. Minor but important for long runs on unstable hardware."

---

## 12. No test set for inference demo

**The problem:** The Cell 26 demo picks a random video from the dataset (including training and test). So predicting correctly on it doesn't prove generalization — might be a training sample.

**How to respond:** "Demo bug. It samples from the whole dataset, not just test. Correct demo would use `video_files_paths` filtered to those in the test set split. For the actual evaluation, Cells 12 and 20 use the held-out test set — that's real. The demo is just for show."

---

## 13. Model filename embeds accuracy — fragile

**The problem:** Model files are named like `LRCN_model___Date_Time_..._Loss_1.168..._Accuracy_0.749....h5`. Floats in filenames are ugly and brittle (locale issues, filesystem restrictions on colons). A small rounding would make two runs look different.

**How to respond:** "Quick-and-dirty version of experiment tracking. Works for a notebook; for a real project I'd use MLflow or Weights & Biases to log models with metadata. Or a JSON sidecar file next to a clean-named model."

---

## 14. `plot_metric` hardcodes `plt.plot` but no `plt.show()`

**The problem:** Relies on `%matplotlib inline` behavior — fine in Jupyter, but if someone ports this to a script it won't display or save plots. Also no way to save the plot to a file.

**How to respond:** "Notebook-specific. For a script version, add `plt.savefig(name)` and optionally `plt.show()`. Minor."

---

## 15. No reproducibility of GPU ops

**The problem:** Even with all three seeds set (numpy, random, tf.random), GPU convolutions via cuDNN have nondeterministic algorithms. Exact reproducibility requires `tf.config.experimental.enable_op_determinism()` which isn't set.

**How to respond:** "Seeds are set but not `enable_op_determinism()`. Results are approximately reproducible (±1-2% variance) but not bit-exact across runs. For research-grade reproducibility I'd add the determinism flag and accept a slight speed hit."

---

## 16. No model ensemble

**The problem:** You trained two models and compared them. A simple accuracy win would be to ensemble them — average softmax predictions, take argmax. Often gives a few extra points of accuracy.

**How to respond:** "Not explored. A natural followup. Averaging LRCN's and ConvLSTM's softmax outputs on the test set would probably yield ~76-77%. More interesting ensembles would use diverse architectures (adding a 3D CNN or a pretrained-backbone model), which typically add more ensemble diversity than two similar architectures."

---

## 17. No sanity check for class balance

**The problem:** I assume UCF50 is balanced (~132 clips per class). If it's actually imbalanced, accuracy is a misleading metric — predicting the majority class gives inflated accuracy. No balance check in the notebook.

**How to respond:** "Assumption not verified. UCF50 is approximately balanced but not perfectly. I should be looking at per-class accuracy and macro-F1 as well, not just accuracy. If I were publishing results, I would."

---

## 18. `while video_reader.isOpened()` in predict_on_video never terminates naturally on a closed video

**The problem:** `isOpened()` returns True as long as the video reader object is valid, not whether there are still frames. The loop only exits via the `if not ok: break` check inside. If OpenCV misbehaves and returns ok=True with an empty frame, the loop spins forever.

**How to respond:** "Defensive code gap. Safer pattern: `total = int(video_reader.get(cv2.CAP_PROP_FRAME_COUNT)); for _ in range(total):`. Bounded by frame count, can't infinite-loop."

---

## 19. No GPU utilization monitoring

**The problem:** You set `set_memory_growth(True)` but don't verify the GPU is actually being used during training. Without a nvtop / nvidia-smi check, you can silently train on CPU if something is misconfigured.

**How to respond:** "Not measured. I noticed ConvLSTM epochs were 900s vs LRCN's 48s, which told me both were using the GPU (otherwise ConvLSTM would be 2+ hours per epoch). For rigor, monitoring `nvidia-smi dmon` during training would confirm GPU utilization is high throughout."

---

## 20. No tests at all

**The problem:** Zero tests.

**How to respond:** "Research-notebook scope. For a library version I'd test: (1) frames_extraction on edge cases (zero frames, one frame, corrupted file), (2) create_dataset on empty class dirs, (3) model forward pass shape on a dummy input, (4) predict_on_video on synthetic short/long videos. Maybe 30 lines of pytest."

---

## Pre-interview audit checklist

Before any interview discussing this project:

- [ ] **Open the notebook in VS Code once to make sure it renders.** Old `.ipynb` files sometimes have corrupted JSON.
- [ ] **Re-verify the accuracy numbers** — 61.76% ConvLSTM, 74.99% LRCN. Don't mis-state them.
- [ ] **Memorize the parameter counts** — 870K ConvLSTM, 293K LRCN, and the 19× training time ratio.
- [ ] **Memorize the tensor shapes** — input `(batch, 20, 64, 64, 3)`, output `(batch, 50)`.
- [ ] **Be ready to draw both architectures** on a whiteboard.
- [ ] **Practice the 30-second ConvLSTM vs LRCN explanation** (see interview-qa.md Q5 and Q6).
- [ ] **Know the predict_on_video bug** — it's the #1 trap question on this project.
- [ ] **Have 3 honest weaknesses ready**: (1) no transfer learning, (2) random split not group-wise, (3) predict_on_video bug.
- [ ] **Have 3 "what I'd do next" ready**: (1) ResNet backbone, (2) data augmentation, (3) confusion matrix.

---

## The meta-lesson

This project is your cleanest research narrative: "I hypothesized comparison X vs Y. Here's what I found. Here's why I think so. Here's what I'd investigate next." That's exactly the arc good ML interviews want to hear — not a feature demo, but a *finding*. Lead with the finding ("simpler beat complex") and the details follow naturally.
