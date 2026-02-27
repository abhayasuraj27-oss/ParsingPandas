# 🐼 ParsingPandas

A deep learning NLP project that explores and compares multiple model architectures — **BERT Base**, **Fine-tuned BERT**, and **LSTM** — for text parsing and classification tasks. Training performance is tracked through loss and accuracy metrics across epochs.

---

## ✨ Features

- 🤗 **BERT Base** — Baseline evaluation using pre-trained BERT embeddings
- ⚙️ **Fine-tuned BERT** — BERT fine-tuned on the target dataset for improved performance
- 🔁 **LSTM** — Classical sequence model used as a comparison baseline
- 📊 **Visual Metrics** — Accuracy and loss curves plotted across training epochs
- 📓 **Jupyter Notebooks** — Clean, readable notebooks for each model

---

## 📁 Project Structure

```
ParsingPandas/
├── Bert-Base.ipynb              # BERT Base model — pre-trained, no fine-tuning
├── Bert.ipynb                   # Fine-tuned BERT model
├── LSTM.ipynb                   # LSTM-based sequence model
├── accuracy_over_epochs.png     # Accuracy comparison plot across epochs
├── avg_loss_over_epochs.png     # Average loss comparison plot across epochs
└── models/                      # Directory to store saved model weights
    └── hello.txt
```

---

## 🛠️ Tech Stack

| Component | Technology |
|-----------|-----------|
| Language | Python 3 |
| Deep Learning | PyTorch / TensorFlow |
| NLP | Hugging Face Transformers |
| Models | BERT Base, Fine-tuned BERT, LSTM |
| Notebooks | Jupyter Notebook |
| Data Handling | Pandas, NumPy |
| Visualization | Matplotlib / Seaborn |

---

## 📊 Results

Training performance was tracked and plotted for all models:

### Accuracy Over Epochs
![Accuracy over Epochs](accuracy_over_epochs.png)

### Average Loss Over Epochs
![Average Loss over Epochs](avg_loss_over_epochs.png)

---

## ⚙️ Getting Started

### Prerequisites

- Python 3.8+
- Jupyter Notebook or JupyterLab
- GPU recommended (CUDA-enabled) for BERT training

### 1. Clone the repository

```bash
git clone https://github.com/abhayasuraj27-oss/ParsingPandas.git
cd ParsingPandas
```

### 2. Create and activate a virtual environment

```bash
python -m venv venv

# On Windows
venv\Scripts\activate

# On Mac/Linux
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install torch transformers pandas numpy matplotlib seaborn jupyter scikit-learn
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

---

## 🧪 Running the Models

Open each notebook in Jupyter and run all cells:

| Notebook | Description |
|----------|-------------|
| `Bert-Base.ipynb` | Runs BERT Base without fine-tuning — good baseline |
| `Bert.ipynb` | Fine-tunes BERT on the dataset — best accuracy |
| `LSTM.ipynb` | Trains an LSTM model — lightweight comparison |

> 💡 Run `LSTM.ipynb` first if you're on a CPU-only machine, as BERT models require significantly more compute.

---

## 🔍 Model Comparison

| Model | Strengths | Weaknesses |
|-------|-----------|------------|
| BERT Base | Strong pre-trained language understanding | No task-specific tuning |
| Fine-tuned BERT | Best performance on target task | Computationally expensive |
| LSTM | Lightweight and fast to train | Less context-aware than BERT |

---
