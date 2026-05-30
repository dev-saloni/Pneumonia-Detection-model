# 🫁 Pneumonia Detection Model

A deep learning-based pneumonia detection system trained on chest X-ray images using **FastAI** and **ResNet** architecture. The model classifies chest X-rays to detect the presence of pneumonia.

---

## 📌 Project Overview

Pneumonia is a life-threatening lung infection that can be detected through chest X-ray analysis. This project automates that detection using a Convolutional Neural Network (CNN), achieving high accuracy on a labeled dataset of chest X-ray images.

---

## 🗂️ Dataset

- **Source:** Chest X-Ray Images (Pneumonia) dataset
- **Format:** ZIP archive extracted from Google Drive (`Mini.zip`)
- **Structure:**
```
chest_xray/
├── train/
│   ├── NORMAL/
│   └── PNEUMONIA/
├── val/
│   ├── NORMAL/
│   └── PNEUMONIA/
└── test/
    ├── NORMAL/
    └── PNEUMONIA/
```

---

## 🧠 Model Architecture

- **Framework:** FastAI (built on PyTorch)
- **Base Model:** ResNet (pretrained on ImageNet)
- **Technique:** Transfer Learning with fine-tuning
- **Task:** Binary Image Classification (NORMAL vs PNEUMONIA)

---

## ⚙️ Tech Stack

| Tool | Purpose |
|------|---------|
| Python 3.12 | Programming language |
| FastAI 2.8.7 | Deep learning framework |
| PyTorch | Backend for FastAI |
| Google Colab (T4 GPU) | Training environment |
| Google Drive | Dataset storage |

---

## 🚀 How to Run

### 1. Clone the Repository
```bash
git clone https://github.com/dev-saloni/Pneumonia-Detection-model.git
cd Pneumonia-Detection-model
```

### 2. Install Dependencies
```bash
pip install fastai
```

### 3. Set Up Dataset
- Upload your `chest_xray` dataset as a ZIP file to Google Drive
- Update the `zip_path` variable in the notebook:
```python
zip_path = "/content/drive/MyDrive/your_dataset.zip"
```

### 4. Run the Notebook
Open `Pneumonia_Detection.ipynb` in **Google Colab** and run all cells.

---

## 📊 Results

The model was trained using FastAI's `vision_learner` with transfer learning on chest X-ray images and evaluated on a held-out test set.

> Training was performed on **Google Colab with T4 GPU** for faster computation.

---

## 📁 Repository Structure

```
Pneumonia-Detection-model/
├── Pneumonia_Detection.ipynb   # Main training notebook
├── pneumonia_model.pkl         # Saved trained model (not tracked in git)
└── README.md                   # Project documentation
```

> **Note:** `pneumonia_model.pkl` is excluded from version control via `.gitignore` due to its large file size.

---

## 🔒 Important Security Note

**Never hardcode credentials or tokens in your notebook.** Use environment variables or GitHub Secrets instead:

```python
import os
token = os.environ.get("GITHUB_TOKEN")
```

---

## 👩‍💻 Author

**Saloni Chakraborty**  
GitHub: [@dev-saloni](https://github.com/dev-saloni)

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).
