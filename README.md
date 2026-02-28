# Audio Spectrogram Transformer (AST) Baseline for Respiratory-Sound Classification

This repository contains the **Audio Spectrogram Transformer (AST)** baseline model for **respiratory-sound disease classification**. Audio recordings are converted into **log-Mel spectrograms**, which are processed by a pretrained AST encoder to extract high-level acoustic features. A simple classification head maps these features to the target disease classes.

The AST baseline is evaluated in two modes:
1. **Feature extraction:** AST encoder frozen  
2. **Fine-tuning:** Full model updated during training  

This serves as a **transformer-based reference point** for comparing the performance of other baselines and the proposed **Audio Mamba architecture**.

---

## 📂 Repository Contents

- `notebooks/` — Jupyter/Colab notebooks for preprocessing, training, and evaluation  
- `utils/` — Helper functions (dataset loaders, preprocessing, metrics)  
- `checkpoints/` — Saved model checkpoints  
- `confusion_matrix.png` — Example visualization of model performance  

---

## 🧪 Datasets

We used the following publicly available respiratory-sound datasets:

- **ICBHI**: [ICBHI Challenge Dataset](https://www.icbhi.org/)
- **COUGHVID v3**: [COUGHVID Dataset](https://zenodo.org/record/4270197)
- **Balanced_ICBHI**: Preprocessed dataset on Hugging Face  
[Balanced_ICBHI on Hugging Face](https://huggingface.co/datasets/CoughMamba/Balanced_ICBHI)

> ⚠️ Dataset files are **too large to include directly**. Download them and place in a folder accessible from your notebook.

---

## ⚙️ Installation

Clone the repository and install dependencies:

```bash
git clone https://github.com/dinabelay-hub/AST-Respiratory-Baseline.git
cd AST-Respiratory-Baseline
pip install -r requirements.txt
