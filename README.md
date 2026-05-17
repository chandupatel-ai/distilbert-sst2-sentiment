# DistilBERT Fine-Tuned — Sentiment Analysis (SST-2)

A fine-tuned DistilBERT model for binary sentiment classification (positive/negative) trained on the SST-2 dataset.

## 🔥 Model Performance
| Metric | Score |
|--------|-------|
| Validation Accuracy | **91.4%** |
| Training Epochs | 1 |
| Training Loss | 0.152 |

## 🛠️ Training Details
- **Base Model:** `distilbert-base-uncased`
- **Dataset:** SST-2 (Stanford Sentiment Treebank)
- **Framework:** HuggingFace Transformers + PyTorch
- **Hardware:** Google Colab T4 GPU
- **Precision:** fp16 mixed precision
- **Batch Size:** 32

## 🚀 Usage
```python
