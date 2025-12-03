# 🧠 Token-Level Multi-Class Classification for NER

This project evaluates four recurrent neural network (RNN) architectures — **Simple RNN, LSTM, GRU, and BiLSTM** — for the task of Named Entity Recognition (NER). The goal is to classify tokens into entity categories using a news dataset annotated with the BIO tagging scheme.

---

## 📌 Project Overview

* **Task**: Token-level multi-class classification for NER
* **Models**: RNN, LSTM, GRU, BiLSTM
* **Dataset**: News dataset with 18 entity tags (BIO scheme)
* **Preprocessing**: Tokenization, padding, one-hot encoding, outlier removal
* **Evaluation Metrics**: Accuracy, Macro F1, Weighted F1, Confusion Matrix

---

## 📊 Dataset

* **Train set**: 19,183 sentences
* **Test set**: 4,796 sentences
* **Max sentence length**: 104 tokens
* **Vocabulary size**: ~22,800 unique tokens
* **Entity Types**: Person (per), Organization (org), Location (geo), Time (tim), and others

---

## 🏗️ Model Architectures

All models include:

* Embedding layer (dim = 64)
* Time-distributed dense layer with Softmax

### Architectures Tested:

* **Simple RNN**: 64-unit SimpleRNN, dropout=0.3
* **LSTM**: 64-unit LSTM, dropout=0.3, recurrent_dropout=0.3
* **GRU**: 64-unit GRU, dropout=0.3, recurrent_dropout=0.3
* **BiLSTM**: 64-unit Bidirectional LSTM, dropout=0.3

---

## ⚙️ Training & Hyperparameters

* Loss: **Categorical Cross-Entropy**
* Optimizer: **Adam**
* Batch size: 32
* Early stopping & learning rate reduction
* Hyperparameters tested:

  * Embedding dims: 32, 64, 128
  * Hidden units: 32, 64, 128
  * Dropout: 0.2, 0.3, 0.5
  * Learning rates: 0.01, 0.001, 0.0001

---

## 📈 Results

* **BiLSTM** achieved the best performance:

  * Accuracy: **94.52%**
  * Weighted F1: **95.44%**
  * Macro F1: **45.12%**
* GRU was the second-best, followed by LSTM and then Simple RNN.
* All models struggled with rare entity types due to class imbalance.

---

## 🔍 Error Analysis

* Models performed best on frequent entities like **Person, Organization, and Location**.
* Rare entities showed poor recall and precision.
* Dominant 'O' tag achieved the highest performance across all models.
* Dropout and L2 regularization were crucial for preventing overfitting.

---

## ✅ Conclusion

* **BiLSTM** is the most effective architecture for token-level NER due to its ability to capture bidirectional context.
* **GRU** provides a good balance between performance and efficiency.
* Limitations: single dataset, no pre-trained embeddings, imbalance not fully addressed.

---

## 🚀 Future Work

* Incorporate **transformer-based models** (e.g., BERT)
* Use **focal loss** or other imbalance-handling techniques
* Experiment with **hybrid architectures**
* Evaluate across multiple datasets for generalizability

---


