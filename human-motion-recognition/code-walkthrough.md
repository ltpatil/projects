# Human Motion Recognition — Code Walkthrough

The entire project is one Jupyter notebook: `code.ipynb`. 27 cells. This walks each cell and tells you what matters.

## Project layout

```
code/
├── code.ipynb                           # the whole project, 27 cells
├── requirements.txt                      # tensorflow==2.10.0, opencv, sklearn, numpy<2
├── README.md
├── convlstm_model___...h5                # saved ConvLSTM (61.76% test acc, 1.5MB)
└── LRCN_model___...h5                    # saved LRCN (74.99% test acc, 3.4MB)
```

---

## Cell 0 — Imports

```python
import os, cv2, math, random, numpy as np, datetime as dt
import tensorflow as tf
from collections import deque
import matplotlib.pyplot as plt
from sklearn.model_selection import train_test_split
from tensorflow.keras.layers import *
from tensorflow.keras.models import Sequential
from tensorflow.keras.utils import to_categorical
from tensorflow.keras.callbacks import EarlyStopping
from tensorflow.keras.utils import plot_model
```

**What to say**: "Standard ML stack. OpenCV for video, TF/Keras for models, sklearn for splits, matplotlib for plots."

**Interview note**: `from tensorflow.keras.layers import *` is a star-import (generally frowned upon), but here it's fine — it's what the Keras docs encourage for notebooks because you need `ConvLSTM2D`, `TimeDistributed`, `Conv2D`, `LSTM`, `Dense`, `Flatten`, `MaxPooling2D`, `MaxPooling3D`, `Dropout` all in one file.

---

## Cell 1 — Unzip dataset

```python
if not os.path.exists("dataset/UCF50"):
    with zipfile.ZipFile("UCF50.zip", 'r') as zip_ref:
        zip_ref.extractall("dataset/")
```

**What to say**: "Idempotent — only unzips if not already extracted. Saves time on subsequent notebook runs."

---

## Cell 2 — Seeds + GPU config

```python
seed_constant = 27
np.random.seed(seed_constant)
random.seed(seed_constant)
tf.random.set_seed(seed_constant)

gpus = tf.config.list_physical_devices('GPU')
if gpus:
    for gpu in gpus:
        tf.config.experimental.set_memory_growth(gpu, True)
```

**Two things worth explaining:**

1. **Three seeds, not one**: numpy's RNG (used by sklearn's `train_test_split`), Python's random (used by `random.choice` during visualization), and TensorFlow's RNG (used for weight initialization and dropout). Missing any one breaks reproducibility.

2. **`set_memory_growth`**: by default, TensorFlow grabs ALL GPU memory at startup (aggressive but simple). `set_memory_growth(True)` tells it to allocate lazily as tensors are created. Essential when sharing a GPU with other processes (VS Code, browser, etc.).

---

## Cell 3 — Constants + sample frame visualization

```python
IMAGE_HEIGHT, IMAGE_WIDTH = 64, 64
SEQUENCE_LENGTH = 20
DATASET_DIR = "dataset/UCF50"
CLASSES_LIST = sorted(os.listdir(DATASET_DIR))
```

**The `sorted()` matters.** Without it, `os.listdir` returns filesystem order, which is not portable (different OSes, different filesystems give different orders). Sorting means class indices `0..49` are deterministic across machines — critical for reproducibility AND for using the saved `.h5` models later.

The rest of the cell renders 20 sample frames from 20 random classes with class labels overlaid — a sanity check that data loaded correctly.

---

## Cell 4 — `frames_extraction(video_path)` ★ core preprocessing

```python
def frames_extraction(video_path):
    frames_list = []
    video_reader = cv2.VideoCapture(video_path)
    video_frames_count = int(video_reader.get(cv2.CAP_PROP_FRAME_COUNT))
    skip_frames_window = max(int(video_frames_count/SEQUENCE_LENGTH), 1)

    for frame_counter in range(SEQUENCE_LENGTH):
        video_reader.set(cv2.CAP_PROP_POS_FRAMES, frame_counter * skip_frames_window)
        success, frame = video_reader.read()
        if not success:
            break
        resized_frame = cv2.resize(frame, (IMAGE_HEIGHT, IMAGE_WIDTH))
        normalized_frame = resized_frame / 255
        frames_list.append(normalized_frame)

    video_reader.release()
    return frames_list
```

**The four steps per frame:**
1. Seek to the `i * skip`'th frame using `cv2.CAP_PROP_POS_FRAMES`.
2. Read it — if it fails (short video, corrupt file), break early.
3. Resize to 64×64 with OpenCV's default bilinear interpolation.
4. Normalize pixel values to [0, 1] by dividing by 255.

**Two subtleties:**

- **`max(..., 1)`** on skip_frames_window: if a video has fewer than 20 frames, this prevents division to zero and just reads the first frames. The video would then return fewer than 20 frames and be dropped by the caller.
- **OpenCV returns BGR, not RGB.** The frames stored here are BGR. The models are trained on BGR (since they only ever see the output of this function), so this is internally consistent. If you later load an image with PIL (which gives RGB), the model would see wrong colors. **Mention this if asked about edge cases.**

---

## Cell 5 — `create_dataset()` ★ builds the training tensor

```python
def create_dataset():
    features = []
    labels = []
    video_files_paths = []

    for class_index, class_name in enumerate(CLASSES_LIST):
        files_list = os.listdir(os.path.join(DATASET_DIR, class_name))
        for file_name in files_list:
            video_file_path = os.path.join(DATASET_DIR, class_name, file_name)
            frames = frames_extraction(video_file_path)
            if len(frames) == SEQUENCE_LENGTH:
                features.append(frames)
                labels.append(class_index)
                video_files_paths.append(video_file_path)

    features = np.asarray(features)
    labels = np.array(labels)
    return features, labels, video_files_paths
```

**Critical filter**: `if len(frames) == SEQUENCE_LENGTH`. Only keep videos where we successfully extracted 20 frames. Short videos (< 20 frames) or corrupted videos get silently dropped.

**Memory footprint**: assuming 6000 valid videos, `features` is `(6000, 20, 64, 64, 3)` in float64 = `6000 * 20 * 64 * 64 * 3 * 8 = 11.8 GB`. This is the hidden reason behind Python 3.10 + limited RAM struggles. **In production you'd use a data generator (`tf.data.Dataset`) that streams from disk per batch, not loads all at once.**

**Actually** — since `/255` returns float64, the array is float64. Casting to float32 after would halve this to ~6GB. Worth noting as an optimization.

---

## Cell 6 — Run `create_dataset()`

```python
features, labels, video_files_paths = create_dataset()
```

**This is the longest cell.** For 6600 videos, reading + decoding + resizing takes ~15-30 minutes depending on disk speed.

---

## Cell 7 — One-hot encode labels

```python
one_hot_encoded_labels = to_categorical(labels)
```

Input `(N,)` integer class indices → output `(N, 50)` where each row is a one-hot vector.

---

## Cell 8 — Train/test split

```python
features_train, features_test, labels_train, labels_test = train_test_split(
    features, one_hot_encoded_labels,
    test_size=0.25, shuffle=True, random_state=seed_constant
)
```

**`shuffle=True`** is critical because `create_dataset` iterates classes in order — without shuffling, the first 75% of data would be the first ~37 classes (missing 13 classes entirely in train), and the test set would be classes 37-50 (which the model never saw in training).

**`random_state=seed_constant`** makes the split reproducible. Rerun the notebook, same split.

---

## Cell 9 — `create_convlstm_model()` ★

```python
def create_convlstm_model():
    model = Sequential()
    model.add(ConvLSTM2D(filters=8, kernel_size=(3,3), activation='tanh',
                         data_format="channels_last",
                         recurrent_dropout=0.2, return_sequences=True,
                         input_shape=(SEQUENCE_LENGTH, IMAGE_HEIGHT, IMAGE_WIDTH, 3)))
    model.add(MaxPooling3D(pool_size=(1,2,2), padding='same', data_format='channels_last'))
    model.add(TimeDistributed(Dropout(0.2)))
    # repeat with filters 16, 32, 64
    ...
    model.add(Flatten())
    model.add(Dense(len(CLASSES_LIST), activation="softmax"))
    return model
```

**Walk the interviewer through four concepts:**

1. **ConvLSTM2D = LSTM with convolutions inside.** A regular LSTM has 4 gates (input, forget, cell-candidate, output) — each with W_x (input → hidden) and W_h (hidden → hidden) matrices. ConvLSTM replaces these matrix multiplications with 2D convolutions. Result: the cell operates on feature maps instead of flat vectors.

2. **`return_sequences=True`** — outputs a sequence of feature maps (one per timestep), not just the last one. Needed because we want to keep the time axis for subsequent layers.

3. **`MaxPooling3D(pool_size=(1,2,2))`** — pools only spatial dimensions, keeps time axis intact. The (1,2,2) tuple means "1 for time (no pooling), 2 for height, 2 for width."

4. **`TimeDistributed(Dropout(0.2))`** — applies a regular Dropout layer to each timestep independently. Without `TimeDistributed`, Dropout would drop elements across the sequence axis, which is wrong.

**Interview trap**: "Why `recurrent_dropout=0.2` AND `TimeDistributed(Dropout(0.2))`?" Answer: `recurrent_dropout` drops connections on the *recurrent* path (h_{t-1} → h_t) inside the cell. `Dropout` drops on the *output* feature maps. They target different overfitting paths — input vs. memory.

---

## Cells 10–11 — Instantiate + train ConvLSTM

```python
convlstm_model = create_convlstm_model()

early_stopping_callback = EarlyStopping(monitor='val_loss', patience=15, mode='min', restore_best_weights=True)
convlstm_model.compile(loss='categorical_crossentropy', optimizer='Adam', metrics=["accuracy"])
convlstm_model_training_history = convlstm_model.fit(
    x=features_train, y=labels_train,
    epochs=100, batch_size=8, shuffle=True,
    validation_split=0.2,
    callbacks=[early_stopping_callback]
)
```

**The fit pattern is classic:**
- Adam optimizer (default LR=0.001)
- Categorical cross-entropy loss (pairs with softmax + one-hot)
- Accuracy metric (just for display)
- batch_size=8 (small, due to video tensor memory)
- 100 epochs max, early stops at 19 due to patience
- validation_split=0.2 carves out a val set from training data

---

## Cell 12 — Evaluate ConvLSTM

```python
model_evaluation_history = convlstm_model.evaluate(features_test, labels_test)
# Returns [loss, accuracy] = [1.509, 0.6176]
```

---

## Cell 13 — Save ConvLSTM

```python
model_file_name = f'convlstm_model___Date_Time_{current_date_time_string}___Loss_{loss}___Accuracy_{acc}.h5'
convlstm_model.save(model_file_name)
```

**The filename encodes metrics**, which is your poor-man's model registry. Sort by filename and you know which run is best. Minor pattern but useful when running multiple experiments.

---

## Cell 14 — `plot_metric` helper

```python
def plot_metric(model_training_history, metric_name_1, metric_name_2, plot_name):
    metric_value_1 = model_training_history.history[metric_name_1]
    metric_value_2 = model_training_history.history[metric_name_2]
    epochs = range(len(metric_value_1))
    plt.plot(epochs, metric_value_1, 'blue', label=metric_name_1)
    plt.plot(epochs, metric_value_2, 'red', label=metric_name_2)
    plt.title(str(plot_name))
    plt.legend()
```

Plots training vs validation metrics on the same axes. The characteristic overfitting plot shows train curve continuing to improve while val curve plateaus or worsens. For ConvLSTM, val_loss diverges dramatically — visible evidence of overfitting.

---

## Cells 15–16 — Plot ConvLSTM curves

```python
plot_metric(convlstm_model_training_history, 'loss', 'val_loss', 'Total Loss vs Total Validation Loss')
plot_metric(convlstm_model_training_history, 'accuracy', 'val_accuracy', 'Total Accuracy vs Total Validation Accuracy')
```

---

## Cell 17 — `create_LRCN_model()` ★

```python
def create_LRCN_model():
    model = Sequential()
    model.add(TimeDistributed(Conv2D(32, (3,3), padding='same', activation='relu'),
                              input_shape=(SEQUENCE_LENGTH, IMAGE_HEIGHT, IMAGE_WIDTH, 3)))
    model.add(TimeDistributed(MaxPooling2D((4,4))))
    model.add(TimeDistributed(Dropout(0.25)))
    # repeat with 64, 128, 128 filters
    ...
    model.add(TimeDistributed(Flatten()))
    model.add(LSTM(64))
    model.add(Dense(len(CLASSES_LIST), activation='softmax'))
    return model
```

**Three concepts to explain:**

1. **`TimeDistributed(Conv2D(...))`** — applies Conv2D independently to each of the 20 timesteps. The CNN weights are *shared* across timesteps — same filter extracts features from every frame.

2. **`TimeDistributed(Flatten())`** — flattens per-frame. Converts `(batch, 20, 1, 1, 128)` to `(batch, 20, 128)`. Each timestep is now a 128-dim feature vector.

3. **`LSTM(64)` without `return_sequences`** — processes the 20-frame sequence of 128-dim vectors, outputs only the final hidden state (a single 64-dim vector summarizing the whole sequence). That goes into `Dense(50)` for classification.

**The big aggressive MaxPools**: `pool_size=(4,4)` twice. That's 16× downsampling per dim. 64→16→4. Harsh but effective — forces the CNN to compress quickly, reducing parameter count in deeper layers.

---

## Cells 18–21 — Train + evaluate + save LRCN

Same pattern as ConvLSTM. LRCN trains for 51 epochs before early stopping (vs ConvLSTM's 19), but each epoch is only ~48s instead of ~900s, so total training time is still an order of magnitude less.

---

## Cells 22–23 — Plot LRCN curves

Shows LRCN training is smoother — train and val curves track each other for longer, indicating better generalization.

---

## Cell 24 — Markdown header

Just `### Function To Perform Action Recognition on Videos`.

---

## Cell 25 — `predict_on_video(video_file_path, SEQUENCE_LENGTH)` ★ with bug

```python
def predict_on_video(video_file_path, SEQUENCE_LENGTH):
    video_reader = cv2.VideoCapture(video_file_path)
    frames_queue = deque(maxlen=SEQUENCE_LENGTH)
    predicted_class_name = ''

    while video_reader.isOpened():
        ok, frame = video_reader.read()
        if not ok:
            break
        resized_frame = cv2.resize(frame, (IMAGE_HEIGHT, IMAGE_WIDTH))
        normalized_frame = resized_frame / 255
        frames_queue.append(normalized_frame)

        if len(frames_queue) == SEQUENCE_LENGTH:
            predicted_labels_probabilities = LRCN_model.predict(np.expand_dims(frames_queue, axis=0))[0]
            predicted_label = np.argmax(predicted_labels_probabilities)
            predicted_class_name = CLASSES_LIST[predicted_label]

    video_reader.release()
    return predicted_class_name
```

**How it works:**
1. Open the video.
2. Loop through frames, resize + normalize each.
3. Use a `deque(maxlen=20)` — a fixed-size queue that automatically drops the oldest when you append past the limit. So the deque always contains the *last 20 frames*.
4. Once the deque is full, run a prediction on those 20 frames.
5. Keep looping — the deque slides forward by one frame each iteration. Each iteration triggers a fresh prediction.

**The bug (mentioned in overview.md and architecture.md):**

> `predicted_class_name = CLASSES_LIST[predicted_label]`
>
> This is assignment, not accumulation. Each new window overwrites the previous prediction. For a video with 100 frames, we compute 81 predictions (frames 1-20, 2-21, ..., 81-100) and return only the *last* one.

**Fix would be:**
```python
predictions = []
...
if len(frames_queue) == 20:
    probs = LRCN_model.predict(np.expand_dims(frames_queue, axis=0))[0]
    predictions.append(probs)

# After the loop:
avg_probs = np.mean(predictions, axis=0)
return CLASSES_LIST[np.argmax(avg_probs)]
```

Or majority-vote the argmax across windows instead of averaging probabilities.

**Also a performance issue**: `model.predict` has significant per-call overhead. You're calling it ~(total_frames - 19) times in a hot loop. Batching — send 10 windows at once — would be much faster. Or even better, use `model(input, training=False)` which skips the Keras predict overhead for single-pass inference.

---

## Cell 26 — Demo prediction

```python
test_class = random.choice(CLASSES_LIST)
test_video = random.choice(os.listdir(os.path.join(DATASET_DIR, test_class)))
input_video_file_path = os.path.join(DATASET_DIR, test_class, test_video)

print(f"Actual class: {test_class}")
pre = predict_on_video(input_video_file_path, SEQUENCE_LENGTH)
print(f"Predicted class: {pre}")
```

**This is the demo.** Pick a random class, pick a random video from that class, predict, compare.

**Interview critique:** testing on a video from the *training dataset* is not a real test. The demo is meant to show the inference pipeline works, but it's NOT a measurement of generalization. Real validation already happened on the held-out test set (Cells 12, 20).

---

## Things this codebase doesn't do (be honest)

- **No data augmentation.** No `ImageDataGenerator`, no random crops, no flips.
- **No pretrained backbone.** Both CNNs trained from scratch. Huge missed opportunity for a quick accuracy bump.
- **No confusion matrix.** Single accuracy number — doesn't show which classes confuse which.
- **No test-time ensembling.** Even for LRCN alone, averaging predictions over multiple 20-frame windows would boost accuracy. `predict_on_video` doesn't do it (and does it wrong when it tries).
- **No proper config file.** All hyperparameters (SEQUENCE_LENGTH, IMAGE_*, seed, weights) are scattered across cells. A real ML project would have a `config.py` or a YAML.
- **No tf.data.Dataset.** All data loaded into RAM at once. Doesn't scale.
- **No checkpoint callbacks.** Only the final best-weights model is saved. No intermediate checkpoints means if training crashes at epoch 40, you lose everything.
- **No tests, no type hints, no docstrings on most functions.**

These aren't "bugs" — they're scope decisions. The project was a comparison study, not a production system. **Say so honestly in interviews.**
