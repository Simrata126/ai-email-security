# AI-Powered Security Email Analyzer (NLP + Cyber Fusion)

## 1. Overview

This project is an AI-powered email security analyzer that:
- Classifies emails as **phishing** or **benign**
- Extracts **Indicators of Compromise (IoCs)** such as URLs, domains, IPs and attachment names
- Generates an **analyst-friendly explanation** and **risk score**
- Exposes a **FastAPI** endpoint that can be integrated into a SOC pipeline or email gateway

## 2. Architecture

High-level pipeline:

`Raw Email (.eml / JSON) → Parsing & Cleaning → Transformer Classifier → IoC Extraction → Risk Scoring & Explanation → JSON Response`

Main components:
- `app/services/email_parser.py` – Parse headers/body from .eml or JSON
- `app/models/classifier.py` – Transformer-based phishing classifier (HuggingFace)
- `app/services/ioc_extractor.py` – Regex-based extraction of URLs, domains, IPs, attachments
- `app/services/risk_scorer.py` – Combine model probability + heuristics
- `app/main.py` + `app/api/v1/endpoints.py` – FastAPI service

## 3. Tech Stack

- **Language**: Python
- **NLP**: HuggingFace Transformers (e.g. `distilbert-base-uncased`)
- **Classical ML (baseline)**: scikit-learn (TF-IDF + Linear SVM / Logistic Regression)
- **API**: FastAPI
- **Data Handling**: pandas
- **Parsing**: `email` module, `beautifulsoup4`
- **Packaging/Deploy**: Docker

## 4. Features

- ✅ Phishing vs Benign classification with transformer fine-tuning
- ✅ IoC extraction: domains, URLs, IPs, attachments
- ✅ Risk score (0–100) with labeled risk levels (low/medium/high)
- ✅ Human-readable reasons for each decision
- ✅ REST API for easy integration

## 5. Installation

```bash
git clone https://github.com/<your-username>/ai-email-security.git
cd ai-email-security

python -m venv venv
source venv/bin/activate   # on Windows: venv\Scripts\activate

pip install -r requirements.txt
