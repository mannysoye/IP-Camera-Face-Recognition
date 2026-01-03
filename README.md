# Face Detection & Recognition

Simple face detection and recognition project using OpenCV and a Keras model.

**Contents**
- `collect_data.py` — capture face images from an IP camera and save to `images/`.
- `consolidated_data.py` — resize/convert images to grayscale and save dataset to `clean data/images.p` and `clean data/labels.p`.
- `recognize.py` — real-time recognition using `final_model.h5` and `haarcascade_frontalface_default.xml`.
- `final_model.h5` — trained Keras model (included).
- `haarcascade_frontalface_default.xml` — OpenCV Haar cascade for face detection.
- `images/` — collected raw face images.
- `clean data/` — produced `images.p` and `labels.p` after running `consolidated_data.py`.

**Requirements**
- Python 3.8+ recommended
- pip packages: `opencv-python`, `numpy`, `matplotlib`, `tensorflow` (for Keras)

Install dependencies:

```bash
pip install opencv-python numpy matplotlib tensorflow
```

**Setup & Notes**
- Place the provided `haarcascade_frontalface_default.xml` in the project root (already included).
- `final_model.h5` should also be in the project root if you want to run recognition without training.
- The scripts use an IP camera URL (from Android IP Webcam or similar). Update the `url` / `URL` variables in `collect_data.py` and `recognize.py` to match your device (e.g. `http://<IP>:8080/shot.jpg`).

**Usage**

- Capture face images (creates files in `images/`):

```bash
python collect_data.py
```

- Consolidate and preprocess images into pickled datasets (`clean data/images.p`, `clean data/labels.p`):

```bash
python consolidated_data.py
```

- Run recognition (uses `final_model.h5`):

```bash
python recognize.py
```

In `recognize.py` the function `get_pred_label` maps model class indices to names. Update the `labels` list there if your trained model uses a different class order.

**Training**
- A training script is not included in this repository. If you want to train your own model:
  - Use the pickled arrays from `clean data/images.p` and `clean data/labels.p` (created by `consolidated_data.py`).
  - Build a Keras model that accepts (100,100,1) grayscale images and save it as `final_model.h5`.

**Troubleshooting**
- If faces are not detected reliably, try adjusting the `detectMultiScale` parameters in `collect_data.py` and `recognize.py` (scaleFactor and minNeighbors).
- Ensure the IP camera URL is reachable from the machine running the scripts.

**Credits & License**
- Haar cascade provided by OpenCV (Intel license in `haarcascade_frontalface_default.xml`).
- This repository is intended for educational use — no license file included.

