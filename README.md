<div align="center">

# 🎙️ The First Dravidian Speech Datasets for Transphobic and Homophobic Hate Speech

### Creation, Annotation, and Multimodal Benchmarking

[![Python](https://img.shields.io/badge/Python-3.9+-blue?logo=python)](https://python.org)
[![PyTorch](https://img.shields.io/badge/PyTorch-2.8-red?logo=pytorch)](https://pytorch.org)
[![Hugging Face](https://img.shields.io/badge/HuggingFace-Transformers-yellow?logo=huggingface)](https://huggingface.co)
[![CUDA](https://img.shields.io/badge/CUDA-12.6-green?logo=nvidia)](https://developer.nvidia.com/cuda-zone)
[![Conference](https://img.shields.io/badge/Interspeech-2026-purple)]()

*A Multimodal Deep Learning Framework for LGBTQIA+ Hate Speech Detection in Low-Resource Dravidian Languages*

</div>

---

# 📖 Overview

Hate speech targeting the LGBTQIA+ community remains under-explored in **low-resource Indian languages**, particularly in the speech domain.

This project introduces the **first annotated Dravidian speech datasets** for **homophobic** and **transphobic** hate speech in **Telugu** and **Malayalam**, together with a multimodal benchmark that combines speech and text representations using transformer-based deep learning models.

The project investigates how speech and language cues complement each other and studies the robustness of multimodal systems under domain shift between controlled recordings and real-world social media audio.

---

# ✨ Highlights

- 🎤 First annotated speech datasets for LGBTQIA+ hate speech in Telugu & Malayalam
- 🧠 Transformer-based multimodal architecture
- 🎙️ Wav2Vec 2.0 for speech understanding
- 📝 Whisper + IndicBERT for text understanding
- 🎯 Attention-based multimodal fusion
- 📊 In-domain & Cross-domain evaluation
- 📄 Accepted as a **Short Paper at Interspeech 2026**

---

# 🏗️ Project Architecture

```
                Audio Input
                     │
     ┌───────────────┴───────────────┐
     │                               │
     ▼                               ▼
Speech Preprocessing          Speech Transcription
     │                               │
     ▼                               ▼
 Wav2Vec 2.0                  Whisper ASR
 Speech Embeddings                 │
     │                             ▼
     │                      IndicBERT Encoder
     │                             │
     └──────────────┬──────────────┘
                    ▼
          Attention-Based Fusion
                    │
                    ▼
        Multi-scale Neural Network
                    │
                    ▼
      Homophobic | Transphobic | Neutral
```

---

# 📂 Dataset

## Languages

- Telugu 🇮🇳
- Malayalam 🇮🇳

---

## Dataset Types

### 🎤 Elicited Speech Dataset

Controlled recordings collected from native speakers reading carefully curated prompts.

**Features**

- Clean recordings
- Balanced classes
- Controlled environment
- Standardized recording settings

---

### 🌍 Social Media Speech Dataset

Collected from publicly available YouTube and Instagram videos.

**Features**

- Real-world speech
- Background noise
- Natural emotions
- Informal language
- Domain variability

---

# 🏷️ Classes

| Label | Description |
|--------|-------------|
| 🟥 Homophobic | Hate speech targeting homosexual individuals |
| 🟧 Transphobic | Hate speech targeting transgender individuals |
| 🟩 Neutral | Non-hateful speech |

---

# ⚙️ Preprocessing Pipeline

```
Raw Audio
    │
    ▼
FFmpeg Conversion
    │
    ▼
Mono (16 kHz)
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

- Whisper Automatic Speech Recognition
- IndicBERT
- CLS Token Representation
- 768-dimensional embeddings

---

# 🤖 Model

### Speech Branch

```
Audio
   │
Wav2Vec 2.0
   │
Speech Embeddings
```

---

### Text Branch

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

### Fusion Module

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

# 🔬 Experimental Configurations

| Configuration | Train | Test |
|--------------|-------|------|
| Config 1 | Elicited | Elicited |
| Config 2 | Elicited | Social Media |
| Config 3 | Hybrid | Social Media |

---

# 📊 Results

| Configuration | Malayalam (Macro F1) | Telugu (Macro F1) |
|---------------|---------------------:|------------------:|
| In-Domain | **0.9566** | **0.8652** |
| Cross-Domain | 0.4721 | 0.5907 |
| Hybrid | 0.6080 | 0.7617 |

---

# 💻 Technology Stack

| Category | Technologies |
|----------|--------------|
| Programming | Python |
| Deep Learning | PyTorch |
| NLP | Hugging Face Transformers, IndicBERT |
| Speech | Wav2Vec 2.0, Whisper |
| Audio Processing | Librosa, FFmpeg |
| Machine Learning | Scikit-learn |
| Hardware | NVIDIA RTX 3050 Ti GPU |

---

# 📁 Repository Structure

```
📦 Project
│
├── 📂 Code files
│   ├── Multimodal
│   └── Unimodal
│
├── 📂 Dataset
│
├── 📂 Paper
│
├── requirements.txt
│
└── README.md
```

---

# 🚀 Future Work

- Domain Adaptation
- Noise-Robust Speech Models
- Larger Multilingual Datasets
- Explainable AI
- Real-time Hate Speech Detection
- Advanced Multimodal Fusion Strategies

---

# 🏆 Key Contributions

✅ First annotated Dravidian speech datasets for LGBTQIA+ hate speech

✅ First multimodal benchmark for Telugu and Malayalam speech

✅ Comprehensive evaluation under domain shift

✅ Strong baseline for future speech-based hate speech detection research

---

# 📄 Publication

**The First Dravidian Speech Datasets for Transphobic and Homophobic Hate Speech: Creation, Annotation, and Multimodal Benchmarking**

🎤 **Accepted as a Short Paper at Interspeech 2026**

---

# 📜 Referances

```bibtex
@inbook{Sharma_2023,
   title={Detection of Homophobia &amp; Transphobia in Malayalam and Tamil: Exploring Deep Learning Methods},
   ISBN={9783031281839},
   ISSN={1865-0937},
   url={http://dx.doi.org/10.1007/978-3-031-28183-9_15},
   DOI={10.1007/978-3-031-28183-9_15},
   booktitle={Advanced Network Technologies and Intelligent Computing},
   publisher={Springer Nature Switzerland},
   author={Sharma, Deepawali and Gupta, Vedika and Singh, Vivek Kumar},
   year={2023},
   pages={217–226} }

@article{Walther2022,
  author = {Walther, Joseph B.},
  title = {Social media and online hate},
  journal = {Current Opinion in Psychology},
  volume = {45},
  pages = {101298},
  year = {2022},
  month = jun,
  url = {https://doi.org/10.1016/j.copsyc.2021.12.010}
  }

@mastersthesis{bansod2023hate,
  title={Hate Speech Detection in Hindi},
  author={Bansod, Pranjali Prakash},
  year={2023},
  school={San Jos{\'e} State University},
  number={1265},
  doi={10.31979/etd.yc74-7qas},
  url={https://scholarworks.sjsu.edu/etd_projects/1265},
  note={Master's Projects}
}

@article{Ratcliff2006,
  author = {Ratcliff, Jennifer J. and Lassiter, G. Daniel and Markman, Keith D. and Snyder, Celeste J.},
  title = {Gender differences in attitudes toward gay men and lesbians: the role of motivation to respond without prejudice},
  journal = {Personality \& Social Psychology Bulletin},
  volume = {32},
  number = {10},
  pages = {1325--38},
  year = {2006},
  month = oct
}

@inproceedings{hegde-etal-2023-mucs-lt-edi2023,
    title = "{MUCS}@{LT}-{EDI}2023: Homophobic/Transphobic Content Detection in Social Media Text using m{BERT}",
    author = "Hegde, Asha  and
      G, Kavya  and
      Coelho, Sharal  and
      Shashirekha, Hosahalli Lakshmaiah",
    editor = "Chakravarthi, Bharathi R.  and
      Bharathi, B.  and
      Griffith, Joephine  and
      Bali, Kalika  and
      Buitelaar, Paul",
    booktitle = "Proceedings of the Third Workshop on Language Technology for Equality, Diversity and Inclusion",
    month = sep,
    year = "2023",
    address = "Varna, Bulgaria",
    publisher = "INCOMA Ltd., Shoumen, Bulgaria",
    url = "https://aclanthology.org/2023.ltedi-1.44/",
    pages = "287--294"
    
}

@inproceedings{chakravarthi-etal-2022-overview,
    title = "Overview of The Shared Task on Homophobia and Transphobia Detection in Social Media Comments",
    author = "Chakravarthi, Bharathi Raja  and
      Priyadharshini, Ruba  and
      Thenmozhi, Durairaj  and
      McCrae, John Philip  and
      Buitelaar, Paul  and
      Ponnusamy, Rahul  and
      Kumaresan, Prasanna Kumar",
    editor = "Chakravarthi, Bharathi Raja  and
      Bharathi, B  and
      McCrae, John P  and
      Zarrouk, Manel  and
      Bali, Kalika  and
      Buitelaar, Paul",
    booktitle = "Proceedings of the Second Workshop on Language Technology for Equality, Diversity and Inclusion",
    month = may,
    year = "2022",
    address = "Dublin, Ireland",
    publisher = "Association for Computational Linguistics",
    url = "https://aclanthology.org/2022.ltedi-1.57/",
    doi = "10.18653/v1/2022.ltedi-1.57",
    pages = "369--377"
}

@ARTICLE{6,
    
AUTHOR={Ahmad, Ashraf  and Azzeh, Mohammad  and Alnagi, Eman  and Abu Al-Haija, Qasem  and Halabi, Dana  and Aref, Abdullah  and AbuHour, Yousef },
           
TITLE={Hate speech detection in the Arabic language: corpus design, construction, and evaluation},
          
JOURNAL={Frontiers in Artificial Intelligence},
          
VOLUME={Volume 7 - 2024},
  
YEAR={2024},
  
URL={https://www.frontiersin.org/journals/artificial-intelligence/articles/10.3389/frai.2024.1345445},
  
DOI={10.3389/frai.2024.1345445},
  
ISSN={2624-8212}
  
}

@misc{7,
      title={Code-Mixed Telugu-English Hate Speech Detection}, 
      author={Santhosh Kakarla and Gautama Shastry Bulusu Venkata},
      year={2025},
      eprint={2502.10632},
      archivePrefix={arXiv},
      primaryClass={cs.CL},
      url={https://arxiv.org/abs/2502.10632}, 
}

@inproceedings{9,
    title = "{IDIAP} Submission@{LT}-{EDI}-{ACL}2022: Homophobia/Transphobia Detection in social media comments",
    author = "Singh, Muskaan  and
      Motlicek, Petr",
    editor = "Chakravarthi, Bharathi Raja  and
      Bharathi, B  and
      McCrae, John P  and
      Zarrouk, Manel  and
      Bali, Kalika  and
      Buitelaar, Paul",
    booktitle = "Proceedings of the Second Workshop on Language Technology for Equality, Diversity and Inclusion",
    month = may,
    year = "2022",
    address = "Dublin, Ireland",
    publisher = "Association for Computational Linguistics",
    url = "https://aclanthology.org/2022.ltedi-1.55/",
    doi = "10.18653/v1/2022.ltedi-1.55",
    pages = "356--361"
}

@inproceedings{8,
    title = "Nozza@{LT}-{EDI}-{ACL}2022: Ensemble Modeling for Homophobia and Transphobia Detection",
    author = "Nozza, Debora",
    editor = "Chakravarthi, Bharathi Raja  and
      Bharathi, B  and
      McCrae, John P  and
      Zarrouk, Manel  and
      Bali, Kalika  and
      Buitelaar, Paul",
    booktitle = "Proceedings of the Second Workshop on Language Technology for Equality, Diversity and Inclusion",
    month = may,
    year = "2022",
    address = "Dublin, Ireland",
    publisher = "Association for Computational Linguistics",
    url = "https://aclanthology.org/2022.ltedi-1.37/",
    doi = "10.18653/v1/2022.ltedi-1.37",
    pages = "258--264"
}
@inproceedings{Self3,
  author = {Rakhil, M and Sirohi, Aman and Sriviswa, R and Kumar, S},
  title = {Hate Speech Detection in Telugu Language Using Transformer Models and Machine Learning},
  booktitle = {Proceedings of the International Conference on Machine Learning and Computing},
  year = {2024},
  pages = {334--339},
  doi = {10.1109/ICMACC62921.2024.10894699}
}

@inproceedings{self4,
    title = "{NS}@{LT}-{EDI}-2025 {C}aste{M}igration based hate speech Detection",
    author = "S, Nishanth  and
      Rengarajan, Shruthi  and
      S, Sachin Kumar",
    editor = "Gkirtzou, Katerina  and
      {\v{Z}}itnik, Slavko  and
      Gracia, Jorge  and
      Gromann, Dagmar  and
      di Buono, Maria Pia  and
      Monti, Johanna  and
      Ionov, Maxim",
    booktitle = "Proceedings of the 5th Conference on Language, Data and Knowledge: Fifth Workshop on Language Technology for Equality, Diversity, Inclusion",
    month = sep,
    year = "2025",
    address = "Naples, Italy",
    publisher = "Unior Press",
    url = "https://aclanthology.org/2025.ltedi-1.13/",
    pages = "80--83",
    ISBN = "978-88-6719-334-9"
}
@inproceedings{Nilsson2022LeveragingSD,
  title={Leveraging Sentiment Data for the Detection of Homophobic/Transphobic Content in a Multi-Task, Multi-Lingual Setting Using Transformers},
  author={Filip Nilsson and Sana Sabah Al-Azzawi and Gy{\"o}rgy Kov{\'a}cs},
  booktitle={Fire},
  year={2022},
  url={https://api.semanticscholar.org/CorpusID:259123831}
}
@inproceedings{Self2,
  title={Findings of the Multimodal Abusive Language Detection and Sentiment Analysis in Dravidian Languages@ {DravidianLangTech-RANLP} 2023},
  author={Premjith, B. and Sowmya, V. and Jyothish Lal, G. and Bharathi Raja Chakravarthi, Nandhini K. and Murugappan, Abirami and Rajeswari Natarajan, B. and Bharathi, B. and Kaushik, M. and Prasanth, S. N. and Aswin Raj, R. and Vijai Simmon, S.},
  booktitle={Proceedings of the Third Workshop on Speech and Language Technologies for Dravidian Languages ({DravidianLangTech})},
  year={2023},
  address={Coimbatore, India},
  school={School of Artificial Intelligence - Coimbatore},
  center={Center for Computational Engineering and Networking}
}

@article{cohen1960coefficient,
  author = {Cohen, Jacob},
  title = {A Coefficient of Agreement for Nominal Scales},
  journal = {Educational and Psychological Measurement},
  volume = {20},
  number = {1},
  pages = {37--46},
  year = {1960},
  doi = {10.1177/001316446002000104}
}

@online{17,
  author = {The Click Reader},
  title = {WebRTC Voice Activity Detection using Python},
  year = {2021},
  publisher = {Medium},
  url = {https://medium.com/@theclickreader/webrtc-voice-activity-detection-using-python-the-click-reader-9ee3797adbea},
  urldate = {2026-02-17}
}

@misc{y2mate2026,
  author = {{Y2Mate}},
  title = {Y2Mate - Free YouTube to MP3 Converter},
  year = {2026},
  url = {https://v1.y2mate.nu/},
  urldate = {2026-01-02},
  note = {Accessed: January 02, 2026. Online video download service.}
}

@misc{clideo,
  author = {{Clideo}},
  title = {Cut Audio — Online Audio Cutter — Clideo},
  year = {2026},
  url = {https://clideo.com/cut-audio},
  urldate = {2026-02-21},
  note = {Accessed: February 21, 2026. Free online tool for trimming audio files.}
}

@inproceedings{basile2020,
  author = {Basile, Valerio and others},
  title = {Annotating for Hate Speech: The MaNeCo Corpus},
  booktitle = {Proc. LREC},
  year = {2020},
  url = {https://aclanthology.org/2020.lrec-1.626}
}[web:24]

@misc{novak2024,
  author = {Novak, Marko and others},
  title = {Multilingual Hate Speech Modeling by Leveraging Inter-Annotator Disagreement},
  year = {2024},
  url = {https://aile3.ijs.si/dunja/SiKDD2024/Papers/IS2024_-_SIKDD_2024_paper_7.pdf}
}[web:23]

@article{sanchez2024mapping,
  author = {Sánchez-Sánchez, Ana M. and Ruiz-Muñoz, David and Sánchez-Sánchez, Francisca J.},
  title = {Mapping Homophobia and Transphobia on Social Media},
  journal = {Sexuality Research and Social Policy},
  volume = {21},
  number = {1},
  pages = {210--226},
  year = {2024},
  doi = {10.1007/s13178-023-00879-z}
}












```

---

<div align="center">

## ⭐ If you found this repository useful, please consider giving it a star!

Made with ❤️ for Speech AI, NLP, and Low-Resource Language Research

</div>
