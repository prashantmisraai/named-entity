# Named Entity Recognition (NER) - End to End

## 📌 Overview

This project implements an **end-to-end Named Entity Recognition (NER) pipeline** using:

* A **baseline statistical model**
* An **advanced transformer-based BERT model**

The goal is to compare simple heuristics vs deep learning for sequence labeling tasks.

---

## 🧠 What is NER?

Named Entity Recognition is a Natural Language Processing task where we identify entities such as:

* Person (PER)
* Organization (ORG)
* Location (GPE, GEO)
* Time (TIM)
* Events (EVE)

---

## ⚙️ Project Pipeline

### 1. Data Loading

* Dataset loaded using pandas
* Encoding handled with `latin1` to avoid errors

### 2. Preprocessing

* Missing sentence IDs filled using forward fill
* Words grouped into sentences
* Tags grouped into sequences

### 3. Train-Test Split

* 80% training, 20% testing

---

## 📊 Baseline Model

### Approach:

* Assign **most frequent tag per word**

### Why?

* Fast
* Simple benchmark
* Helps understand dataset behavior

### Result:

* F1 Score ≈ **0.70**

### Limitation:

* Cannot generalize to unseen words
* No context awareness

---

## 🤖 BERT Model

### Approach:

* Uses `bert-base-cased` from transformers
* Tokenizes sentences into subword units
* Learns contextual embeddings

### Why BERT?

* Captures **context**
* Handles ambiguity
* State-of-the-art performance in NLP

---

## ⚖️ Trade-offs

| Aspect            | Baseline  | BERT   |
| ----------------- | --------- | ------ |
| Speed             | Very Fast | Slow   |
| Accuracy          | Medium    | High   |
| Context Awareness | ❌ No      | ✅ Yes  |
| Compute Cost      | Low       | High   |
| Generalization    | Poor      | Strong |

---

## 🚧 Challenges Faced

* Handling missing sentence IDs
* Token alignment for BERT
* Windows symlink warning (HuggingFace cache)
* Dependency management

---

## 📦 Tech Stack

* Python
* pandas, numpy
* scikit-learn
* transformers (HuggingFace)
* seqeval (NER metrics)
* PyTorch

---

## 🚀 How to Run

```bash
pip install -r requirements.txt
jupyter notebook
```

---

## 📈 Future Improvements

* Add CRF layer on top of BERT
* Hyperparameter tuning
* Use domain-specific datasets
* Deploy as API

---

## 💡 Why this project?

This project demonstrates:

* Understanding of NLP fundamentals
* Ability to compare models
* Real-world pipeline implementation

---

## 👤 Author

Prashant Misra
