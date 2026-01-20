# Improving Generative AI in Counseling Through Topic-Attention Techniques

This repository provides the official code implementation for the journal publication:

> **Improving Generative AI in Counseling Through Topic-Attention Techniques**

The study proposes a novel **topic-attention mechanism** integrated into generative AI models to improve contextual understanding, topic consistency, and response quality in automated counseling systems.

---

## 🧠 Research Background

Generative AI systems used in counseling often suffer from:
- Topic drift during long conversations
- Inconsistent therapeutic focus
- Reduced contextual coherence across dialogue turns

To address these challenges, this research introduces **Topic-Attention Techniques**, which explicitly incorporate latent topic representations into the attention mechanism of sequence-to-sequence and transformer-based models.

---

## ✨ Key Contributions

- 🔹 Integration of **topic modeling** into neural attention mechanisms  
- 🔹 Enhanced **contextual coherence** in counseling dialogues  
- 🔹 Improved **topic persistence** across multi-turn conversations  
- 🔹 Empirical evaluation on counseling-oriented dialogue datasets  

---

## 🏗️ Model Architecture

The proposed framework combines:
- Generative language models (Seq2Seq / Transformer-based)
- Neural topic modeling (e.g., LDA / Neural Topic Models)
- Topic-guided attention layers

Topic vectors are dynamically injected into the attention computation to guide response generation while preserving therapeutic intent.

---

## 📂 Repository Structure

