# 🧠 ParseForge – Intelligent Resume Parsing & Candidate Intelligence Engine

![Python](https://img.shields.io/badge/Python-3.8+-blue?style=flat-square&logo=python)
![spaCy](https://img.shields.io/badge/spaCy-NLP-09A3D5?style=flat-square&logo=spacy)
![NLTK](https://img.shields.io/badge/NLTK-NLP-yellow?style=flat-square)
![Output](https://img.shields.io/badge/Output-JSON-lightgrey?style=flat-square&logo=json)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)

ParseForge is an NLP-powered resume parsing system engineered to extract structured candidate intelligence from unstructured resume documents (PDF/DOCX). It converts raw resume text into clean, structured JSON outputs using Named Entity Recognition (NER), rule-based extraction, and NLP preprocessing pipelines.

Designed for seamless integration into **Applicant Tracking Systems (ATS)**, recruitment automation platforms, and talent analytics workflows.

---

## ✨ Key Features

| Feature | Description |
|---|---|
| 👤 Name Extraction | Detects and extracts candidate full name |
| 📧 Email & Phone | Regex-based contact detail extraction |
| 🛠️ Skills Detection | Dictionary-based skill identification |
| 🎓 Education | Extracts degree and college name |
| 🏢 Work History | Extracts company names and designations |
| ⏱️ Experience | Computes total years of professional experience |
| 📄 Page Count | Detects document length |
| 📦 JSON Export | ATS-ready structured output |

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Language | Python |
| NLP & NER | spaCy |
| Text Processing | NLTK |
| Pattern Matching | Regex-based extraction |
| Document Parsing | PDF / DOCX text parsing |
| Output Format | JSON serialization |

---

## 🏗️ System Architecture

```
┌─────────────────────────────┐
│      Document Ingestion     │  PDF / DOCX parsing & raw text extraction
└────────────┬────────────────┘
             ↓
┌─────────────────────────────┐
│     Text Preprocessing      │  Tokenization · Stopword removal · POS tagging
└────────────┬────────────────┘
             ↓
┌─────────────────────────────┐
│   Information Extraction    │  NER · Regex matching · Skill lookup · Experience logic
└────────────┬────────────────┘
             ↓
┌─────────────────────────────┐
│    Structured Output Layer  │  JSON formatting · ATS-ready schema · API-compatible output
└─────────────────────────────┘
```

---

## 🚀 Getting Started

### 1. Clone the repository
```bash
git clone <your-repository-link>
cd <repository-name>
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Install NLP resources
```bash
# spaCy language model
python -m spacy download en_core_web_sm

# NLTK resources
python -m nltk.downloader words
python -m nltk.downloader stopwords
```

---

## 💻 Usage

### Python Integration
```python
from parseforge import ResumeParser

data = ResumeParser('path/to/resume.pdf').get_extracted_data()
print(data)
```

### CLI Usage
```bash
usage: parseforge [-h] [-f FILE] [-d DIRECTORY] [-e EXPORT_FORMAT]

optional arguments:
  -f FILE            Resume file to extract
  -d DIRECTORY       Directory containing resumes
  -e EXPORT_FORMAT   Export format (json)
```

---

## 📦 Sample Output

```json
{
  "name": "John Doe",
  "email": "johndoe@gmail.com",
  "mobile_number": "9876543210",
  "degree": ["B.Tech in Computer Science"],
  "skills": ["Python", "Machine Learning", "SQL"],
  "designation": ["Data Analyst"],
  "company_names": ["ABC Corp"],
  "total_experience": 2.5
}
```

---

## 🎯 Applications

- 📋 Automated Resume Screening
- 🗂️ Applicant Tracking Systems (ATS)
- 📊 Talent Intelligence Platforms
- 🤖 HR Automation Pipelines
- 🔍 Candidate Shortlisting Engines

---

## 🔮 Future Enhancements

- [ ] BERT-based skill extraction
- [ ] Experience timeline inference
- [ ] Resume scoring & ranking engine
- [ ] FastAPI deployment
- [ ] Docker containerization
- [ ] Recruiter dashboard integration

---

## 👤 Author

**Swayam Suresh Tripathy**  
*Machine Learning Engineer*
