<div align="center">

# 🎙️ The First Dravidian Speech Datasets for Homophobic and Transphobic Hate Speech
### Creation, Annotation, and Multimodal Benchmarking

[![Python](https://img.shields.io/badge/Python-3.9-blue?logo=python)](https://www.python.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-2.8-red?logo=pytorch)](https://pytorch.org/)
[![Transformers](https://img.shields.io/badge/HuggingFace-Transformers-yellow?logo=huggingface)](https://huggingface.co/)
[![License](https://img.shields.io/badge/License-Academic-green)]()
[![Research](https://img.shields.io/badge/Research-Interspeech%202026-purple)]()

*A Multimodal Deep Learning Framework for LGBTQIA+ Hate Speech Detection in Low-Resource Dravidian Languages*

</div>

---

# 📖 Overview

Hate speech targeting the LGBTQIA+ community is an emerging concern across online platforms. Existing research has primarily focused on text-based detection in high-resource languages, while speech-based hate speech detection remains largely unexplored for low-resource Indian languages.

This project introduces the **first annotated Dravidian speech datasets** for **homophobic** and **transphobic** hate speech in **Telugu** and **Malayalam**, together with a multimodal benchmark that combines speech and text representations for robust hate speech detection.

---

# ✨ Highlights

- 🎤 First annotated speech datasets for LGBTQIA+ hate speech in Telugu & Malayalam
- 📚 Two complementary datasets
  - Controlled Elicited Speech
  - Real-world Social Media Speech
- 🧠 Multimodal Deep Learning Framework
- 🎙️ Speech + Text Fusion
- 📊 Cross-domain Benchmarking
- 📈 In-domain and Cross-domain Evaluation
- 📄 Accepted as a Short Paper at **Interspeech 2026**

---

# 🏗 Project Architecture

```
                Audio Input
                     │
      ┌──────────────┴──────────────┐
      │                             │
      ▼                             ▼
 Speech Preprocessing        Speech Transcription
      │                             │
      ▼                             ▼
 Wav2Vec 2.0 Embeddings      IndicBERT Embeddings
      │                             │
      └──────────────┬──────────────┘
                     ▼
         Attention-Based Fusion
                     │
                     ▼
          Multi-scale Classifier
                     │
                     ▼
      Homophobic | Transphobic | Neutral
```

---

# 📂 Dataset

## Languages

- Telugu
- Malayalam

---

## Categories

- 🟥 Homophobic
- 🟨 Transphobic
- 🟩 Neutral

---

## Dataset Types

### 1️⃣ Elicited Speech Dataset

Controlled recordings collected from native speakers reading curated prompts.

Features

- Clean audio
- Balanced classes
- Controlled environment
- High-quality recordings

---

### 2️⃣ Social Media Dataset

Collected from publicly available social media sources.

Features

- Natural conversations
- Background noise
- Emotional speech
- Real-world variability

---

# ⚙️ Preprocessing Pipeline

```
Raw Audio
    │
    ▼
FFmpeg Conversion
    │
    ▼
Mono + 16 kHz Standardization
    │
    ▼
Voice Activity Detection
(WebRTC VAD)
    │
    ▼
Silence Removal
    │
    ▼
Feature Extraction
```

---

# 🧠 Feature Extraction

## Speech Features

- Wav2Vec 2.0
- Mean Pooling
- 1024-dimensional embeddings

---

## Text Features

- Whisper ASR
- IndicBERT
- CLS Token Representation
- 768-dimensional embeddings

---

# 🤖 Model

## Speech Branch

```
Audio
   │
Wav2Vec 2.0
   │
Speech Embeddings
```

---

## Text Branch

```
Audio
   │
Whisper
   │
Transcript
   │
IndicBERT
   │
Text Embeddings
```

---

## Fusion

```
Speech Embeddings
          │
          ▼
Attention Fusion
          ▲
          │
Text Embeddings
```

---

## Classifier

```
Attention Fusion
        │
        ▼
Multi-scale Dense Network
        │
        ▼
Softmax
        │
        ▼
Prediction
```

---

# 🔬 Experimental Configurations

## Configuration 1

✅ Train: Elicited

✅ Test: Elicited

---

## Configuration 2

✅ Train: Elicited

✅ Test: Social Media

---

## Configuration 3

✅ Hybrid

Train on mixed data

Test on Social Media

---

# 📊 Results

| Configuration | Malayalam F1 | Telugu F1 |
|---------------|-------------:|----------:|
| In-domain | **0.9566** | **0.8652** |
| Cross-domain | 0.4721 | 0.5907 |
| Hybrid | 0.6080 | 0.7617 |

---

# 💻 Technologies Used

- Python
- PyTorch
- Hugging Face Transformers
- Wav2Vec 2.0
- Whisper
- IndicBERT
- NumPy
- Scikit-learn
- Librosa
- FFmpeg
- CUDA

---

# 📁 Project Structure

```
project/
│
├── Dataset/
│   ├── Telugu/
│   └── Malayalam/
│
├── Preprocessing/
│
├── Feature_Extraction/
│
├── Models/
│   ├── Speech/
│   ├── Text/
│   └── Multimodal/
│
├── Training/
│
├── Evaluation/
│
├── Results/
│
├── notebooks/
│
├── README.md
│
└── requirements.txt
```

---

# 🚀 Future Work

- Larger multilingual datasets
- Domain adaptation
- Noise-robust speech models
- Better multimodal fusion
- Explainable AI
- Real-time hate speech detection

---

# 📈 Key Contributions

✅ First annotated Dravidian speech datasets

✅ Speech + Text multimodal benchmark

✅ Cross-domain evaluation

✅ Baseline for future research

✅ Resource for low-resource speech processing

---

# 📚 Publication

**The First Dravidian Speech Datasets for Transphobic and Homophobic Hate Speech: Creation, Annotation, and Multimodal Benchmarking**

🎤 **Accepted as a Short Paper at Interspeech 2026**

---


