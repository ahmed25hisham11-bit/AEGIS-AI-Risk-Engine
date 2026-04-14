# Model Files

Pre-trained model files are **not included** in this repository due to their size.

## Available Models

| Model | Architecture | Dataset | val F1 | val ROC-AUC |
|-------|-------------|---------|--------|-------------|
| `lstm_botsv3_<timestamp>.pt` | Bidirectional LSTM + Attention | BOTS v3 | ~0.91 | ~0.97 |
| `best_model.pt` (MLP) | 3-layer MLP | BOTS v3 | ~0.90 | ~0.95 |

## How to Get the Model

### Option 1 — Retrain (Recommended)

1. Prepare your dataset in AEGIS format (see [`botsv3_to_aegis.py`](../ai_risk_engine/botsv3_to_aegis.py))
2. Place training data at `data/botsv3_clean.json`
3. Run training:

```bash
# Train LSTM sequence model
python -m ai_risk_engine.train_sequence_models \
    --model lstm \
    --epochs 50 \
    --device cpu \
    --data-file data/botsv3_clean.json

# Export vocabulary for inference
python -m ai_risk_engine.train_sequence_models --dump-vocab
```

4. Output files will be saved to:
   - `checkpoints/best_model.pt` — best checkpoint
   - `models/lstm_botsv3_<YYYYMMDD_HHMMSS>.pt` — final model
   - `models/vocab.json` — vocabulary (required for inference)

### Option 2 — Contact the Authors

Contact the AEGIS development team for access to the pre-trained weights.

---

## Required Files for Inference

To use `LSTMSequenceBridge`, you need **two files**:

```
models/
├── lstm_botsv3_<timestamp>.pt   ← model weights
└── vocab.json                   ← field token vocabulary
```

```python
from ai_risk_engine.lstm_bridge import LSTMSequenceBridge

bridge = LSTMSequenceBridge.from_checkpoint(
    model_path="models/lstm_botsv3_20260412_125556.pt",
    vocab_path="models/vocab.json",
    device="cpu",
)
```

## Architecture Parameters

The model must be loaded with the **same architecture** used during training:

```python
# These must match between training and inference
lstm_hidden_size   = 64
num_lstm_layers    = 1
dropout_rate       = 0.5
use_attention      = True
use_bidirectional  = True
num_classes        = 3   # Normal / Suspicious / Critical
```
