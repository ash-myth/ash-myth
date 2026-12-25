<p align="center">
  <img src="assets/banner.svg" width="100%" alt="Ashmit Chatterjee // Production Machine Learning &amp; Precision Systems" />
</p>

<p align="center">
  <a href="https://linkedin.com/in/ashmit-chatterjee"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://ashmit-chatterjee.netlify.app"><img src="https://img.shields.io/badge/Portfolio-E8A020?style=flat-square&logo=googlechrome&logoColor=black" alt="Portfolio" /></a>
  <a href="https://leetcode.com/u/ash-myth/"><img src="https://img.shields.io/badge/LeetCode-FFA116?style=flat-square&logo=leetcode&logoColor=black" alt="LeetCode" /></a>
  <a href="mailto:ashmit.chatterjee@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://drive.google.com/file/d/1EoN5iK2W9LIhbxiA475SmR4dkvYoP_Na/view?usp=sharing"><img src="https://img.shields.io/badge/Resume-10B981?style=flat-square&logo=googledrive&logoColor=white" alt="Resume" /></a>
  <a href="https://huggingface.co/ash-myth"><img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black" alt="Hugging Face" /></a>
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=ash-myth&label=Profile%20Views&color=e8a020&style=flat-square" alt="Profile Views" />
</p>

---

### Overview

> *"A 0.5mm miss turns a 10.9 into an 8. I treat retrieval the same way: measure it, then tune it."*

- **Engineering:** Machine Learning Engineer focusing on NLP, dense retrieval (FAISS, Cross-Encoders), speech processing (Whisper), and clinical data systems (FHIR R4, ABDM).
- **Academics:** B.Tech in Computer Science (Data Science) @ Manav Rachna International Institute of Research and Studies (CGPA: **8.95**, 2023–2027).
- **Athletics:** National gold medalist in 10m Air Rifle (6th Khelo India Youth Games) with 7 national championship medals.

---

### Experience

#### NLP Intern · Miimansa AI Systems `(Jun 2026 — Present)`
- **ABDM Consent Lifecycle:** Built the webhook consumer and Redis pub/sub queue for NHA HIP/HIU milestone events (M1–M3 sandbox exit); implemented consent request workers, ephemeral ECDH key exchange, and scheduled crypto-shredding sweepers for post-expiry artifact purges.
- **Inpatient OCR Parser:** Built a `pdfplumber` + `PyMuPDF` extraction pipeline for 455+ hospital billing layouts; wrote custom font de-duplication heuristics (`de_quadruple()` / `de_double()`) and schema classifiers mapping variable invoice layouts to unified NHCX schemas.
- **FHIR R4 Attribution:** Handled FHIR bundle attribution, clinical document serialization, and care-context linking for live ABHA accounts during national sandbox testing.

#### Data Science Intern · ShadowFox `(Jun 2025 — Jul 2025)`
- **AQI Regression:** Built a time-series forecasting pipeline over 2,081 daily records using lag features and rolling averages; achieved **$R^2 = 0.87$** and **MAE = 22.14** with XGBoost (tuned via 5-fold TimeSeriesSplit).
- **Classification:** Categorized Delhi air quality into 6 AQI severity bands (**83% test accuracy**), identifying that 96% of historical readings exceeded PM2.5 hazard thresholds.

#### Data Analytics Intern · IBM SkillsBuild / CSRBOX `(Jun 2024 — Aug 2024)`
- Built Power BI dashboards analyzing 100,000+ UK road accident records to identify high-density spatial risk zones.

---

### Selected Systems

| System | Architecture & Implementation | Measured Benchmarks | Stack | Links |
|:---|:---|:---|:---|:---:|
| **[ReadUndo & FreqUndo](https://github.com/ash-myth/readundo)** | Exact unlearning of retrieval events in adaptive agent memory. `ReadUndo` (Theorem 1) indexes overwrite-reset rules in $O(Tk)$ time / $O(1)$ lookup; `FreqUndo` (Theorem 2) handles cumulative frequency rules via vulnerable-winner inverted postings, with a tight $\Theta(T^2)$ worst-case proof (Prop. 2b). | **55,068 / 55,068** exact checks (0 mismatches)<br>**1.53×–4.34×** speedup (`ReadUndo`) · **3.25×–4.33×** (`FreqUndo`)<br>**156×–175×** RAM cut (`207 MB → 1.18 MB`)<br>Evaluated on `BEIR`, `LoCoMo`, `LongMemEval` | `Python` `FAISS` `sqlite-vec` `Qdrant` `BEIR` | [Repo](https://github.com/ash-myth/readundo) |
| **[ResumeIQ](https://github.com/ash-myth/AI_Resume_Ranker)** | Domain-agnostic resume intelligence & two-stage hybrid IR engine (`v4.1`). Hybrid `PyMuPDF` + `NVIDIA NIM` Vision-OCR ingestion, zero-shot `GLiNER` extraction, proof-weighted BM25+, fine-tuned `bge-small-v2` + `bge-reranker-base` + `Qwen2.5-3B` QLoRA reranker, and a 22.7M distilled CPU student. | **0.8214 ROC-AUC** (`1,315` leak-free pairs)<br>**0.5089** 3-class ρ · **+0.7657** Netsol ρ<br>**3.1× NDCG@5** (`0.3985` hard `1v15` pools)<br>**34** pytest passing · 4 HF checkpoints | `FastAPI` `PyTorch` `GLiNER` `QLoRA` `Streamlit` | [Repo](https://github.com/ash-myth/AI_Resume_Ranker) · [Live](https://resume-ranker-ashmitchatterjee.streamlit.app/) |
| **[Multilingual ML Lecture RAG](https://github.com/ash-myth/ml-course-assistant)** | Cross-lingual video-lecture RAG over 107 ML & STEM lectures (5 instructors, 31.88 hrs, 7,646 `hier20_90` chunks + 90s `parent_text`) in EN, Hinglish & Hindi — zero translation LLM. Fine-tuned `e5-small` (118M), script-gated BM25 RRF, windowed `mmarco` reranking (`-10/+35s`, 45s dedup, rel-gate div), verbatim citation verification & ONNX INT8 export. | **72.5% ML H@3** (`n=603` v2.1; 72.1% raw top-3)<br>**5.3% → 78.9%** native HI H@3 (15×, `n=38`)<br>**73.3%** blind human rel · **100%** verbatim cites<br>**5.8× faster** ONNX INT8 (5.13 ms p50) | `FastAPI` `FAISS` `BM25` `PyTorch` `ONNX` `Whisper` | [Repo](https://github.com/ash-myth/ml-course-assistant) · [Live](https://ash-myth.github.io/ml-course-assistant) · [Dataset](https://huggingface.co/datasets/ash-myth/multilingual-ml-lecture-rag-bench) |
| **[AdaptLearn AI](https://github.com/ash-myth/adaptive-learning-ai)** | Multi-stage course recommendation engine indexing 13,618 courses across 6 platforms. SBERT + BM25 dual candidate retrieval, continuous 5-step α-ramp NMF collaborative filtering, HistGBM + MLP difficulty ensemble (94,804 interactions), and topological prerequisite DAG gating. | **64.6% CV Acc** (5-class difficulty)<br>**71.8% Acc** (Dropout risk)<br>**0.5761** CF RMSE<br>**13,618** Courses indexed | `FastAPI` `SBERT` `NMF` `HistGBM` `PyTorch` | [Repo](https://github.com/ash-myth/adaptive-learning-ai) |
| **[AutoEDA Pro](https://github.com/ash-myth/autoeda-pro)** | Automated EDA & AutoML pipeline benchmarking 5 Scikit-learn models with auto task routing. Passes pre-computed Pearson & Spearman correlation suspect pairs as grounded context to a Groq LLM analyst layer with ReportLab PDF export. | **0–100** Quality score<br>Auto regression / classification routing<br>ReportLab PDF export | `Streamlit` `Scikit-learn` `Groq API` `ReportLab` | [Repo](https://github.com/ash-myth/autoeda-pro) · [Live](https://autoeda-pro.onrender.com/) |
| **[SCATT Analyser](https://github.com/ash-myth/scatt_analyser)** | Session intelligence tool for 10m rifle athletes. Reverse-engineered proprietary zlib-compressed `.scatt-expert` SQLite binary blobs; extracted scorecards and hold stability metrics with OpenCV and Tesseract OCR. | **35+ Sessions** parsed<br>Shot archetype clustering<br>Fatigue-delta tracking | `OpenCV` `Tesseract` `Streamlit` `SQLite` | [Repo](https://github.com/ash-myth/scatt_analyser) · [Live](https://scattanalyser-ashmit.streamlit.app/) |
| **[Air Quality Prediction](https://github.com/ash-myth/AQI_Analysis)** | Time-series forecasting pipeline over 2,081 daily AQI records with lag features, rolling windows, and 5-fold TimeSeriesSplit benchmarking. | **$R^2 = 0.87$**<br>**MAE = 22.14** (XGBoost)<br>**83%** 6-class AQI Acc | `XGBoost` `Scikit-learn` `Pandas` `Seaborn` | [Repo](https://github.com/ash-myth/AQI_Analysis/blob/main/AQI_Prediction.ipynb) |

**More Repositories:** [`MediBot`](https://github.com/ash-myth/MediBot) (TypeScript medical AI assistant · [Live](https://medi-bot-woad.vercel.app)) · [`clinical-nlp-basics`](https://github.com/ash-myth/clinical-nlp-basics) · [`rag-basics`](https://github.com/ash-myth/rag-basics) · [`fam-history-extractor`](https://github.com/ash-myth/fam-history-extractor) (LLM structured clinical extraction)

---

### Technical Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=py,cpp,fastapi,docker,pytorch,scikitlearn,azure,postgres,redis,linux&theme=dark" alt="Technical Stack" />
</p>

- **Languages & Core:** Python, C++, SQL, Bash, Git, Linux
- **ML, NLP & Retrieval:** PyTorch, Scikit-learn, Sentence-Transformers, FAISS, BM25, Cross-Encoders, GLiNER, QLoRA, ONNX Runtime, MLflow, `sqlite-vec`, Qdrant, Hugging Face, Whisper
- **Backend & Cloud:** FastAPI, Docker, Redis (Pub/Sub), Microsoft Azure (DP-100), PostgreSQL, Streamlit

---

### Research & Certifications

- **IEEE Publication:** *"Bridging Drug Discovery and Public Health: AI-Driven Web Platform with Symptom-Aware Chatbot"* — **ICAICCIT 2025** ([IEEE Xplore #11434437](https://ieeexplore.ieee.org/document/11434437)).
- **Microsoft Certified:** Azure Data Scientist Associate (**DP-100**)
- **Microsoft Certified:** Azure AI Fundamentals (**AI-900**)
- **Oracle Certified:** Oracle AI Vector Search Certified Professional
- **Oracle Certified:** OCI 2024 Certified AI Foundations Associate
- **DataCamp Certified:** AI Engineer for Data Scientists Associate
- **GDG Cloud Kochi:** Code Vipassana S14 Top 100 & S15 Exceptional (Serverless Data Agents & Agentic Cloud)

---

### Athletics: 10m Air Rifle

Dual-career athlete competing at national and international levels in Olympic 10m Air Rifle:

| Competition | Stage / Event | Year | Result |
|:---|:---|:---:|:---|
| **6th Khelo India Youth Games** | Chennai, Tamil Nadu | 2024 | 🥇 **Gold Medal (First Place)** |
| **FISU World University Trials** | India Selection Trials | 2024 | 🏅 **4th Rank Nationally** |
| **National Shooting Championships** | National Governing Body | 2023–2025 | 🥇 **3 Gold**, 🥉 **4 Bronze Medals** |
| **SportsForAll Sponsorship Program** | New Delhi | 2024 | 🥇 **Winner (Champion of Champions ISSF Men)** · 🥇 1st Junior · 🥉 3rd Senior |
| **Indonesian Open Championship** | International Championship | 2020 | 🥉 **Bronze Medal** |
| **All India University Games** | Haryana | 2024 | 🥉 **Bronze Medal (Team)** · 5th Individual |
| **All India KSS Memorial Championships** | Bhopal, MP | 2024 & 2026 | 🥇 **2 Gold**, 🥈 **3 Silver Medals** |
| **54th West Bengal State Championship** | Asansol, WB | 2022 | 🏆 **Highest Medal Winner (11 Medals)** |

---

### Activity & Stats

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=ash-myth&show_icons=true&bg_color=0D1117&title_color=E8A020&text_color=C9D1D9&icon_color=E8A020&border_color=30363D&hide_border=false" height="165" alt="GitHub Stats" />
  <img src="https://streak-stats.demolab.com?user=ash-myth&theme=dark&background=0D1117&border=30363D&stroke=30363D&ring=E8A020&fire=E8A020&currStreakLabel=E8A020" height="165" alt="GitHub Streak" />
</p>

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=ash-myth&layout=compact&bg_color=0D1117&title_color=E8A020&text_color=C9D1D9&border_color=30363D&hide_border=false" height="135" alt="Top Languages" />
</p>
