## 🚀 How to run Source Code

<b> Step 1: Setting environments </b>

```
cd c:\Users\admin\Documents\RecSys\NewsRecSys

# Create virtual environment
python -m venv venv

# Activate venv
.\venv\Scripts\Activate.ps1

# Update pip
python -m pip install --upgrade pip

pip install -r requirements.txt
```

<b> Step 2: Download Dataset MIND </b>

```
# Run script-download
cd news-recommendation-llm
python -m dataset.download_mind
```

<b> Step 3: Training Model </b>

```
python -m src.experiments.train
```

<b> Step 4 (Optional): Detail Results </b>

```
# Logs saved at:
# outputs/2025-11-28/HH-MM-SS/

# View metrics from the last training
# Read files in multitun/ or outputs/
```

### Notes: Config

```
batch_size: int = 32              # Tăng lên nếu GPU có đủ VRAM
epochs: int = 3                   # Số epochs training
learning_rate: float = 1e-4       # Learning rate
history_size: int = 50            # Số tin tức user đã xem
npratio: int = 4                  # Số negative samples per positive
pretrained: str = "bert-base-uncased"  # Model BERT base
```

### 📊 Metrics calculated

- NDCG@5, NDCG@10 - Normalized Discounted Cumulative Gain (xếp hạng)
- AUC - Area Under Curve (khả năng phân biệt)
- MRR - Mean Reciprocal Rank (vị trí rank của item đúng)
