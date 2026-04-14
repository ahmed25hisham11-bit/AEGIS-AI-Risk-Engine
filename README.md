# AEGIS AI Risk Engine

<div align="center">

![Python](https://img.shields.io/badge/Python-3.9%2B-blue?style=for-the-badge&logo=python)
![PyTorch](https://img.shields.io/badge/PyTorch-2.0%2B-EE4C2C?style=for-the-badge&logo=pytorch)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Production--Ready-brightgreen?style=for-the-badge)

**AI-powered cybersecurity risk scoring engine using LSTM-based behavioral analysis for attack chain detection.**

*Trained on the BOTS v3 real-world attack dataset (~43,000 labeled forensic events)*

</div>

---

## Why this project?

Traditional security tools analyze events individually, which often misses the bigger picture of an ongoing attack. 

**AEGIS introduces sequence-aware detection.** By leveraging Long Short-Term Memory (LSTM) neural networks, the engine understands attacker behavior over time, enabling high-fidelity detection of multi-stage attacks and complete kill chains.

---

## Overview

The **AEGIS AI Risk Engine** is a production-grade deep learning module that scores security artifacts in real time. It consumes forensic events (process creation, network connections, file writes, registry changes) and outputs a **0–100 risk score** with a threat classification (`Normal`, `Suspicious`, `Critical`).

The engine supports **three neural architectures**:

| Architecture | File | Best For |
|---|---|---|
| **LSTM (Bidirectional + Attention)** | `sequence_models.py` | Attack-chain detection, kill-chain reconstruction |
| **GRU** | `sequence_models.py` | Faster alternative to LSTM |
| **Supervised MLP** | `models.py` | Static event classification, fast CPU inference |

Both were trained on **BOTS v3** (Splunk Boss of the SOC v3) — a real-world attack dataset containing APT, ransomware, and lateral movement scenarios.

---

## Project Structure

```
AEGIS-AI-Risk-Engine/
│
├── ai_risk_engine/           # Core Deep Learning module
│   ├── __init__.py           # Public API
│   ├── config.py             # Model configs & training presets
│   │
│   ├── models.py             # RiskScoringMLP, RiskAutoencoder
│   ├── sequence_models.py    # LSTMRiskSequenceEncoder, GRURiskSequenceEncoder
│   │
│   ├── preprocessor.py       # Feature encoding & normalization
│   ├── sequence_dataset.py   # BehavioralSequenceBuilder & Dataset
│   │
│   ├── trainer.py            # MLP/Autoencoder training pipeline
│   ├── sequence_trainer.py   # LSTM/GRU training + Focal Loss
│   ├── train_sequence_models.py  # CLI entry point for sequence training
│   ├── rebuild_dataset.py    # Dataset preprocessing & rebalancing
│   ├── botsv3_to_aegis.py    # BOTS v3 → AEGIS format converter
│   │
│   ├── inference.py          # RiskInference — MLP batch scoring
│   ├── lstm_bridge.py        # LSTMSequenceBridge — LSTM scoring API
│   ├── sequence_inference.py # Advanced sequence inference utilities
│   ├── integration.py        # DecisionEngineAIBridge — fusion adapter
│   └── utils.py              # Metrics, AverageMeter, helpers
│
├── models/
│   ├── README.md             # How to download / retrain models
│   └── .gitkeep
│
├── checkpoints/              # Training checkpoints (gitignored)
├── data/                     # Training data (gitignored)
│
├── examples/
│   ├── example.py            # Comprehensive usage examples
│   └── quickstart.py         # Quick start demo
│
├── README.md
├── requirements.txt
├── .gitignore
└── LICENSE
```

---

## Quick Start

### 1. Install Dependencies

```bash
pip install -r requirements.txt
```

### 2. Train the LSTM Model

```bash
# Download BOTS v3 data first — see data/README.md
python -m ai_risk_engine.train_sequence_models --model lstm --epochs 50
```

### 3. Score Events

```python
from ai_risk_engine.lstm_bridge import LSTMSequenceBridge

bridge = LSTMSequenceBridge.from_checkpoint(
    model_path="models/lstm_botsv3_<timestamp>.pt",
    vocab_path="models/vocab.json",
    device="cpu",
)

# Score a sequence of forensic events (attack-chain aware)
events = [login_event, lateral_move_event, privesc_event]
result = bridge.score_sequence(events)

print(result)
# {
#   "ai_risk_score": 88,
#   "ai_class": "Critical",
#   "ai_confidence": 0.91,
#   "ai_probabilities": [0.02, 0.07, 0.91],
#   "ai_sequence_length": 3
# }
```

---

## Neural Architecture

### LSTMRiskSequenceEncoder

```
Event Sequence [T events, T ≤ 50]
    │
    ├── Categorical fields ──► Embedding Layers
    └── Numeric fields ───────┤
                              ▼
                  Projection (→ 64 dims per timestep)
                              │
                  Bidirectional LSTM (hidden=64, L=1)
                  + Dropout(0.5)
                  + Self-Attention mechanism
                              │
                  Attention-weighted pooling
                              │
                  Dense (128 → 64) + ReLU
                              │
                  Output (64 → 3) ──► Softmax
                  [P_Normal, P_Suspicious, P_Critical]
```

**Trained with:**
- Focal Loss (α=0.25, γ=2.0) to handle class imbalance
- Cosine annealing LR scheduler
- Early stopping on validation loss (patience=10)
- Stratified 70/15/15 train/val/test split

---

## Training Commands

```bash
# LSTM — recommended
python -m ai_risk_engine.train_sequence_models --model lstm --epochs 50 --device cpu

# GRU — faster
python -m ai_risk_engine.train_sequence_models --model gru --epochs 50

# Transformer — most powerful (needs GPU)
python -m ai_risk_engine.train_sequence_models --model transformer --device cuda --epochs 30

# MLP for static classification
python -m ai_risk_engine.trainer \
    --data path/to/events.json \
    --output models/risk_models \
    --epochs 20 \
    --mode supervised
```

**Training output:**
```
checkpoints/best_model.pt              ← Best checkpoint (lowest val_loss)
models/lstm_botsv3_<timestamp>.pt      ← Final timestamped model
models/vocab.json                      ← Vocabulary (required for inference)
```

---

## Input Format

Each forensic event is a JSON object:

```json
{
  "event_id":          "4688",
  "process_name":      "powershell.exe",
  "operation":         "process_create",
  "file_type":         "ps1",
  "registry_hive":     "HKLM",
  "frequency_count":   23,
  "process_parent_id": 648,
  "network_port":      4444,
  "file_size":         0,
  "time_delta":        0.3,
  "is_suspicious_ip":  1,
  "is_cmd_shell":      1,
  "mitre_risk":        0.91,
  "label":             2
}
```

**Labels:** `0 = Normal`, `1 = Suspicious`, `2 = Critical`

---

## Dataset

This engine was trained on the **[BOTS v3 Dataset](https://github.com/splunk/botsv3)** by Splunk, containing real-world attack scenarios including:
- APT (Advanced Persistent Threat) lateral movement
- Ransomware execution chains
- LSASS credential dumping
- PowerShell-based C2 communication
- DNS exfiltration

> **Note:** Due to size, the training data is not included in this repository.  
> See [`data/README.md`](data/README.md) for instructions on obtaining and preparing the dataset.

---

## References

- [PyTorch Documentation](https://pytorch.org/docs/)
- [MITRE ATT&CK Framework](https://attack.mitre.org/)
- [BOTS v3 Dataset — Splunk](https://github.com/splunk/botsv3)
- [Focal Loss — Lin et al. 2017](https://arxiv.org/abs/1708.02002)

---

**Version:** 2.0.0 — Sequence-Aware LSTM  
**Status:** Graduation Project — Production Ready  
**Last Updated:** April 2026
