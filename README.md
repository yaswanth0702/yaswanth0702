# Hi, I'm Yaswanth Podapati 👋

**MS Computer Science @ Missouri S&T** | Backend Developer | ML & AI Researcher

I build scalable backend systems with Java and Spring Boot, and develop AI/ML solutions for real-world problems in NLP, computer vision, and data intelligence.

- 🔭 Currently building **[DevPilot](https://github.com/yaswanth0702/devpilot-ai-code-reviewer)** (AI code-review agent) and **[TrustShield AI](https://github.com/yaswanth0702/TrustShield-AI)** (fraud-risk screening platform)
- 🎓 Graduating Dec 2026 · open to **new grad Software Engineer roles (2027)**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/yaswanth-podapati-0207y)
[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/yaswanth0702)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:yaswanthpodapati27@gmail.com)

---

## 🛠️ Tech Stack

**Backend**
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat&logo=spring-boot&logoColor=white)
![REST API](https://img.shields.io/badge/REST_API-009688?style=flat&logo=fastapi&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=flat&logo=apache-maven&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?style=flat&logo=springsecurity&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![Kafka](https://img.shields.io/badge/Apache_Kafka-231F20?style=flat&logo=apachekafka&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat&logo=redis&logoColor=white)

**Frontend**
![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat&logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)

**AI / ML**
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=flat&logo=scikit-learn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat&logo=huggingface&logoColor=black)
![FAISS](https://img.shields.io/badge/FAISS-0467DF?style=flat&logo=meta&logoColor=white)
![LLM Agents](https://img.shields.io/badge/LLM_Agents-191919?style=flat&logo=anthropic&logoColor=white)

**Database**
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=flat&logo=postgresql&logoColor=white)
![Neo4j](https://img.shields.io/badge/Neo4j-4581C3?style=flat&logo=neo4j&logoColor=white)

**Tools & DevOps**
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat&logo=nginx&logoColor=white)

---

## 🚀 Featured Projects

### 🤖 [DevPilot — AI Code Review Agent](https://github.com/yaswanth0702/devpilot-ai-code-reviewer)
> Python · LLM Agents · Java 21 · Spring Boot · JPA · GitHub Actions · Docker

An AI agent that reviews changed code, explains suspected bugs, and proposes a fix you approve. Works from the browser, a CLI, or GitHub Actions on pull requests, with Gemini, Claude, GPT or any OpenAI-compatible model.
- **Bounded agent loop** reads the diff and related files, then a **verifier** drops off-diff, low-confidence, duplicate and nit comments (max 12 per review)
- **Spring Boot gateway** verifies signed GitHub webhooks and returns `202` fast; a database-backed job queue with optimistic locking, retries with exponential backoff, and idempotent delivery handling
- Human stays in charge: findings are posted as comments, and fix PRs open only after a repo writer approves

---

### 🛡️ [TrustShield AI — Digital Fraud Risk Screening](https://github.com/yaswanth0702/TrustShield-AI)
> Java 21 · Spring Boot · Spring Security · FastAPI · Kafka · Redis · PostgreSQL · Neo4j · Next.js · Docker

A privacy-first platform that helps people spot scam texts, links, and documents before they share information or send money. Built in phases with full design docs (HLD, LLD, database design, OpenAPI contract, threat model).
- Spring Boot scan API with owner-scoped storage and Flyway migrations; Python FastAPI detectors for rules, SMS classification and multimedia (PDF/OCR/QR) inspection
- Async processing with **Kafka, Redis and an outbox pattern**; combined risk scores with detector provenance and partial results
- **Neo4j relationship graph** using BFS/DFS, union-find and Jaccard overlap to link related scam reports
- Next.js/TypeScript web workspace, browser extension and mobile client (local development; not publicly deployed)

---

### 📄 [DocIntel RAG — Ask Questions About Your Documents](https://github.com/yaswanth0702/Doc-AI-Rag-Platform)
> Python · FastAPI · FAISS · SentenceTransformers · Gemini · Streamlit · Docker

Upload a PDF or text file and ask questions about it, with numbered citations back to the retrieved passages and page numbers.
- FastAPI service chunks and embeds text locally; a separate **FAISS index per document**, protected by per-document access tokens
- Follow-up questions use the previous exchange; offline regression test suite

---

### 👁️ [Corruption-Aware Frozen Feature Augmentation (FroFA)](https://github.com/yaswanth0702/Corruption-Aware-FroFA)
> PyTorch · Computer Vision · Few-Shot Learning · Robustness

Studies robustness of 10-way, 5-shot CIFAR-10 classification on frozen ImageNet ResNet-50 features, extending FroFA (CVPR 2024) with corruption-aware augmentation.
- Compared baseline, FroFA, hybrid, matched and image-only augmentation on clean and corrupted test sets
- A clean-anchored **weighted hybrid** reached the best mean corrupted accuracy (**64.87%**, +0.75 pts over FroFA) while matching the baseline's clean accuracy

---

### 🧠 [Enhancing nnWNet via Multi-Scale Convolutional Attention for Biomedical Image Segmentation](https://github.com/yaswanth0702/nnWNet-via-Multi-Scale-Convolutional-Attention-for-2D-Biomedical-Image-Segmentation)
> PyTorch · Computer Vision · Medical Imaging · Attention Mechanisms

Integrated a **Multi-Scale Convolutional Attention (MSCA)** module into the nnWNet architecture (CVPR 2025) to improve 2D biomedical image segmentation. Evaluated on DRIVE (retinal vessels) and ISIC-2017 (skin lesions).
- Improved Dice score from 0.62 → **0.73** on ISIC-2017
- Reduced boundary error (ASD) from 19.71 → **14.46**
- Used parallel depthwise convolutions (7×7, 11×11, 15×15) for multi-scale feature extraction

---

### 💬 [NLP Table-To-Text Generation Using LLMs](https://github.com/yaswanth0702/NLP-Table-To-Text-Using-LLM)
> Python · NLP · BART · Gemini · Mistral · HuggingFace

Benchmarked **BART, Gemini, and Mistral** for structured table-to-text generation. Evaluated using BLEU, ROUGE, METEOR, and BERTScore metrics to compare factual accuracy and text fluency.

---

### 🤖 [Political Self-Awareness in Large Language Models](https://github.com/yaswanth0702/Political-Self-Awareness-in-Large-Language-Models)
> Python · NLP · LLM Evaluation · Fact-Checking

Analyzed responses from multiple LLMs using real-world fact-check datasets to evaluate political self-awareness and bias. Compared model behavior across ideologically diverse prompts.

---

### 🚗 [Vehicle Transport Pricing Platform](https://github.com/yaswanth0702/vehicle-transport-pricing-platform)
> Java · Spring Boot · MySQL · REST API · React

Full-stack web application for vehicle transport cost estimation. Built RESTful APIs with Spring Boot backend, MySQL database integration, and React frontend with dynamic pricing logic.

---

### 🔍 [SQL Heuristic Query Optimizer](https://github.com/yaswanth0702/sql-heuristic-query-optimizer)
> Python · Relational Algebra · Query Optimization · Database Systems

Python-based query optimization system using relational algebra transformations and heuristic techniques to improve SQL query execution efficiency.

---

### 🛡️ [Insurance Fraud Detection](https://github.com/yaswanth0702/Insurance-Fraud-Detection---ML)
> Python · Scikit-learn · Classification · Imbalanced Data

Machine learning pipeline to detect fraudulent insurance claims using classification algorithms. Applied feature engineering and class imbalance handling techniques for improved precision.

---

## 📊 GitHub Stats

![Yaswanth's GitHub Stats](https://github-readme-stats.vercel.app/api?username=yaswanth0702&show_icons=true&theme=dark&hide_border=true)
![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=yaswanth0702&layout=compact&theme=dark&hide_border=true)

---

## 📫 Let's Connect

- 💼 LinkedIn: [yaswanth-podapati-0207y](https://www.linkedin.com/in/yaswanth-podapati-0207y)
- 📧 Email: yaswanthpodapati27@gmail.com
- 🎓 Missouri University of Science and Technology
