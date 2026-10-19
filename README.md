<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:3B82F6,50:6366F1,100:8B5CF6&height=220&section=header&text=Lung%20Image%20Classification&fontSize=46&fontColor=ffffff&fontAlignY=38&desc=Flask%20demo%20app%20and%20Keras%20training%20notebook&descSize=18&descAlignY=60&animation=fadeIn" width="100%" alt="Lung Image Classification banner" />

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-D00000?style=for-the-badge&logo=keras&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

</div>

---

> ## ⚠️ Not a medical tool
> This project is an **educational prototype**. The web app **does not use a trained model**. It labels images from keywords in the filename, or at random, and the confidence value is made up. The notebook's model was trained on a small dataset and has not been clinically validated. **Never use anything in this repository for diagnosis or medical decisions.**

---

## 📌 Overview

The repository has two parts:

| Part | What it is | Status |
|---|---|---|
| 🌐 **Web app** (`App.py`) | Flask app where you upload a lung image and get a `normal` or `abnormal` label | **Demo only**: placeholder logic, no real model |
| 📓 **Notebook** (`main.ipynb`) | Data loading, exploration, CNN training, evaluation and image-segmentation experiments | Working training workflow |

The saved files `model_vgg.json` and `model_vgg.weights.h5` are **not loaded by the web app yet**.

---

## ✨ Features

- Upload an image from the browser and view it next to the result
- Image preprocessing to 224×224 RGB, scaled to [0, 1] (uses TensorFlow if installed, otherwise Pillow and NumPy)
- Notebook workflow: data loading, class-balance charts, sample image grids, training curves, confusion matrix, classification report
- Classical segmentation experiments: multi-level, Otsu and adaptive thresholding, morphology and Canny edges
- Experimental GAN-based anomaly-detection setup (not used by the final classifier)

---

## 🔍 How the Web App Works Today

`App.py` preprocesses the uploaded image, then **ignores the result** and picks a label:

1. If the filename contains `cancer`, `lesion`, `tumor`, `abnormal` or `infected`, the label is `abnormal` with a random "probability" of 85 to 99.
2. Otherwise the label is chosen at random (`normal` or `abnormal`) with a random "probability" of 70 to 98.
3. The random generator is seeded with the filename, so the same filename always gives the same output.

The preprocessing function is kept so a real model can be plugged in later.

---

## 📓 Notebook Pipeline

| Step | Details |
|---|---|
| **Data** | Images from `train/` and `test/`, in `normal/` and `abnormal/` subfolders |
| **Size in the saved run** | 1,118 training images (591 + 527) and 105 test images |
| **Preprocessing** | BGR to RGB, resize to 150×150, scale to [0, 1], shuffle (seed 25) |
| **Model** | Small CNN: 2 × (Conv2D 32 + MaxPool), Flatten, Dense 128, softmax output |
| **Training** | Adam, sparse categorical cross-entropy, 50 epochs, batch size 128, 20% validation split |
| **Evaluation** | Test-set accuracy, confusion matrix, precision / recall / F1 |
| **Extras** | Segmentation experiments and a GAN anomaly-detection experiment |
| **Saved output** | `model.save_weights("model_vgg.weights.h5")` and `model.to_json()` to `model_vgg.json` |

### Results from the saved notebook run

| Metric | Value |
|---|---|
| Test accuracy | about 95 to 96% (105 images) |
| Normal: precision / recall / F1 | 0.98 / 0.97 / 0.97 (91 images) |
| Abnormal: precision / recall / F1 | 0.80 / 0.86 / 0.83 (14 images) |
| Final-epoch training accuracy | about 99% |
| Final-epoch validation accuracy | about 63% |

> **How to read these numbers:** the test set is small and imbalanced (91 normal vs 14 abnormal). Training accuracy is far above validation accuracy, which points to overfitting. Treat the figures as a learning exercise, not as proof of real-world performance.

### 📊 Result Screenshots

<table>
  <tr>
    <td align="center" width="50%">
      <img src="./test/confusion-matrix.png" alt="Confusion matrix on the test set" /><br/>
      <sub><b>Confusion matrix</b> (test set)</sub>
    </td>
    <td align="center" width="50%">
      <img src="./test/training-curves.png" alt="Training versus validation accuracy and loss" /><br/>
      <sub><b>Training vs validation</b> accuracy and loss</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="./test/classification-report.png" alt="Classification report heatmap" /><br/>
      <sub><b>Classification report</b> (precision, recall, F1)</sub>
    </td>
    <td align="center" width="50%">
      <img src="./test/class-distribution.png" alt="Number of images per class in train and test sets" /><br/>
      <sub><b>Class distribution</b> (train vs test)</sub>
    </td>
  </tr>
</table>

<div align="center">
  <img src="./test/segmentation-experiments.png" width="80%" alt="Segmentation experiments: thresholding and edge detection" /><br/>
  <sub><b>Segmentation experiments</b>: thresholding, Otsu, adaptive and Canny edges</sub>
</div>

---

## 🛠️ Tech Stack

| Area | Technology |
|---|---|
| **Web** | Flask, HTML templates, Pillow, NumPy |
| **Deep learning** | TensorFlow / Keras |
| **Image processing** | OpenCV, scikit-image |
| **Analysis and plots** | scikit-learn, pandas, Matplotlib, seaborn, tqdm |
| **Tooling** | Jupyter Notebook, Git LFS |

---

## 📁 Repository Structure

```text
.
├── App.py                   # Flask app and placeholder classifier
├── templates/               # home.html (upload) and classify.html (result)
├── static/                  # Browser script and image assets
├── main.ipynb               # Training and evaluation notebook
├── model_vgg.json           # Saved model architecture
├── model_vgg.weights.h5     # Saved weights (stored with Git LFS)
├── test/                    # Test images (normal/, abnormal/) and result screenshots (.png)
├── train/                   # Local-only training images (not tracked)
├── uploads/                 # Runtime uploads (not tracked)
├── .gitattributes           # Git LFS rule for the weights file
└── .gitignore
```

---

## 🚀 Getting Started

### Run the web app

**Windows (PowerShell)**
```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install Flask numpy Pillow
python App.py
```

**macOS / Linux**
```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install Flask numpy Pillow
python App.py
```

Open <http://127.0.0.1:5000> in your browser. TensorFlow is optional for the app.

> **Security:** `App.py` starts Flask with `debug=True` and `host="0.0.0.0"`. That makes the debugger reachable from other devices on your network. For local use, change it to `app.run(debug=True, host="127.0.0.1", port=5000)`. Never expose the built-in server to the internet.

### Run the notebook

1. Install the libraries (versions must match your Python platform):
   ```bash
   pip install numpy pandas scikit-learn scikit-image seaborn matplotlib opencv-python tensorflow tqdm jupyter
   ```
2. Put your **authorized** images in this layout:
   ```text
   train/
     normal/
     abnormal/
   test/
     normal/
     abnormal/
   ```
3. Run `main.ipynb` from the repository root.

Training images are not included in this repository. `train/` is ignored by Git.

### Model weights (Git LFS)

`model_vgg.weights.h5` is stored with Git LFS. After cloning:
```bash
git lfs install
git lfs pull
```

---

## ⚠️ Known Issues and Limitations

- **No real model in the app:** predictions and probabilities are placeholders.
- **Saved files don't match the notebook:** `model_vgg.json` describes a **VGG16** network (224×224 input, 1000-class ImageNet head), but the notebook trains a small CNN on 150×150 images and writes to the same filenames. Retrain or re-export before wiring a model into `App.py`.
- **Input size mismatch:** the app resizes to 224×224, the notebook to 150×150.
- **Output layer size:** the notebook's final Dense layer has 14 units for a 2-class problem. It runs, but 2 units would be correct.
- **Model defined inside the GAN loop:** the CNN is created inside the `if epoch % 100 == 0` block of the GAN cell, so it only exists because of that condition. Move it into its own cell.
- **Toy metrics cell:** the accuracy / precision / recall cell uses hard-coded sample arrays. Those numbers are not results.
- **Filename-based segmentation demo:** the segmentation demo decides "abnormal" from the file path, not from a model.
- **Upload handling:** `App.py` saves files under the user-supplied filename. Use `werkzeug.utils.secure_filename` and validate file types before any shared use.

---

## 🗺️ Next Steps

- Load the trained model in `App.py` and return real predicted probabilities
- Retrain with a balanced, larger test set and add data augmentation and early stopping
- Use a pretrained backbone (for example VGG16 or ResNet) with transfer learning
- Add Grad-CAM heatmaps to show what the model looks at
- Sanitize uploads and restrict accepted file types

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:3B82F6,50:6366F1,100:8B5CF6&height=120&section=footer" width="100%" alt="Footer banner" />

</div>
