## Hi, I'm Jonathan Hernandez 👋

I'm a **software engineer** pursuing a **Master of Computer Science in Applied AI**,
based in **Toronto, Canada**. I build practical AI applications, from NLP pipelines
to LLM-powered features, with a focus on clean, tested, production-ready code.

- 🎓 Master of Computer Science in Applied AI, University of Niagara Falls Canada (expected 2028) · B.Eng. Electronic Engineering, Universidad Industrial de Santander
- 🔬 Background in deep learning research for medical imaging
- 🔭 Currently building **[JobLens](https://github.com/jonahernan99/joblens)**, an explainable resume-to-job matching engine
- 🌱 Deepening: LLM applications, retrieval-augmented generation (RAG), LLM evaluation and MLOps
- 💼 **Open to** Software Engineer, ML Engineer and AI Engineer roles in Toronto / Canada

[![Portfolio](https://img.shields.io/badge/Portfolio-jonahernan99.github.io-0F766E?style=for-the-badge)](https://jonahernan99.github.io)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-jonathanhbee-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/jonathanhbee/)

### 🚀 Featured project

**[JobLens](https://github.com/jonahernan99/joblens)**: Explainable resume-to-job matching with NLP skill extraction and gap analysis.

- Symbol-aware skill extraction over a curated tech-skill taxonomy
- Separates a posting's *required* skills from its *nice-to-haves* (including Canadian phrasing like "is an asset")
- Transparent scoring that blends weighted skill coverage with TF-IDF similarity
- CLI with text, Markdown and JSON output · pytest suite · CI on Python 3.10-3.12

### 🧪 Also building

- **[toronto-tech-job-market](https://github.com/jonahernan99/toronto-tech-job-market)**: SQL (DuckDB) analysis of a year of official Job Bank postings, 601,330 rows covering who is hiring in tech in Toronto and what they pay, with a [live dashboard](https://jonahernan99.github.io/toronto-tech-job-market/)
- **[lung-nodule-detection](https://github.com/jonahernan99/lung-nodule-detection)**: reimplementation of my thesis with scan-level evaluation: 86.1% CPM on 88 held-out LUNA16 scans with a 2.5D input, up from 74.7% with single slices
- **[noc-rag-assistant](https://github.com/jonahernan99/noc-rag-assistant)**: retrieval-augmented question answering over Canada's National Occupational Classification, measuring retrieval against real job postings before generating cited answers (in progress)
- **[disaster-response-ai](https://github.com/jonahernan99/disaster-response-ai)**: the integrating project of my master's, one module per course: official disaster records of Colombia and Canada joined into one table (49,888 events), statistical analytics (seasonality, El Niño / La Niña), a PostgreSQL + PostGIS store with a measured index study, and machine learning (municipal hazard profiles, a triage model for severe emergencies tested on 2025, a Q-learning relief-team simulator), a reconciled star schema for reporting, and a crisis-tweet classifier baseline with a hand-labelled Spanish test set under way; growing into satellite damage assessment and multilingual crisis-message NLP (in progress)
- **[telco-churn-prediction](https://github.com/jonahernan99/telco-churn-prediction)**: churn models in scikit-learn (0.848 ROC AUC), with leakage removed and a cost analysis that picks the model from what a kept customer is worth; a revised group project from my master's

### 🔬 Research

**Lung nodule detection in CT with a multi-channel YOLO representation**: B.Eng. thesis (2023) at the BIVL²ab lab, Universidad Industrial de Santander, with Dylan Villalba, advised by Prof. Fabio Martínez and Prof. Franklin Sepúlveda. [Read the thesis (in Spanish)](https://noesis.uis.edu.co/entities/publication/4b44ab5b-d4e8-49c6-8d12-509ff69b15f4).

- Adapted YOLOv5s to localize lung nodules on CT slices from LIDC-IDRI (1,187 nodules, each marked by at least 3 radiologists)
- Benchmarked YOLOv3, YOLOv3-SPP, YOLOv5s/l/x and YOLOv7, then ran ablation studies on detection stages and anchor boxes
- Eigen-CAM saliency maps, led by Dylan Villalba, explain detections and filter candidate nodules
- Reached 88.0% CPM on a slice-level 20% test split (sensitivity averaged from 1/8 to 8 false positives per slice): 87.3% for nodules under 8 mm and 89.5% for nodules over 8 mm
- 🔄 Rebuilt it in the open with a stricter, scan-level evaluation: **[lung-nodule-detection](https://github.com/jonahernan99/lung-nodule-detection)** (86.1% CPM per scan with a 2.5D input, 95% CI 80.2–92.0%)

### 🛠️ Tech stack

**Languages**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat&logo=postgresql&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)

**AI / Machine Learning**

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikitlearn&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat&logo=huggingface&logoColor=black)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat&logo=langchain&logoColor=white)
![OpenAI API](https://img.shields.io/badge/OpenAI_API-412991?style=flat&logo=openai&logoColor=white)
![Claude API](https://img.shields.io/badge/Claude_API-D97757?style=flat&logo=anthropic&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white)

**Backend, Data & MLOps**

![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![pgvector](https://img.shields.io/badge/pgvector-336791?style=flat&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=flat&logo=mlflow&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat&logo=pytest&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)

**Cloud**

![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonwebservices&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat&logo=microsoftazure&logoColor=white)

### 📫 Get in touch

Connect with me on [LinkedIn](https://www.linkedin.com/in/jonathanhbee/). I'm always happy to talk about AI engineering roles in Toronto.
