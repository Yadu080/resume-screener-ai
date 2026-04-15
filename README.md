<div align="center">

```
██████╗ ███████╗███████╗██╗   ██╗███╗   ███╗███████╗
██╔══██╗██╔════╝██╔════╝██║   ██║████╗ ████║██╔════╝
██████╔╝█████╗  ███████╗██║   ██║██╔████╔██║█████╗  
██╔══██╗██╔══╝  ╚════██║██║   ██║██║╚██╔╝██║██╔══╝  
██║  ██║███████╗███████║╚██████╔╝██║ ╚═╝ ██║███████╗
╚═╝  ╚═╝╚══════╝╚══════╝ ╚═════╝ ╚═╝     ╚═╝╚══════╝
        AI RESUME SCREENING SYSTEM
```

**Effortlessly evaluate resumes. Receive instant assessments.**

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat-square&logo=python&logoColor=white)](https://python.org)
[![LangChain](https://img.shields.io/badge/LangChain-0.3-1C3C3C?style=flat-square&logo=chainlink&logoColor=white)](https://langchain.com)
[![Groq](https://img.shields.io/badge/Groq-LLaMA_3.1-F55036?style=flat-square)](https://groq.com)
[![LangSmith](https://img.shields.io/badge/LangSmith-Traced-FF6B35?style=flat-square)](https://smith.langchain.com)
[![License](https://img.shields.io/badge/License-MIT-22C55E?style=flat-square)](LICENSE)

</div>

---

## Project Overview

This **RESUME** project, developed by Yadunandan M Nimbalkar, presents a sophisticated LLM-powered pipeline designed to analyze resumes with the discernment of an experienced engineer. It moves beyond simple keyword matching to provide genuine insights into candidate suitability.

Provide a job description and a candidate's resume, and the system will meticulously extract relevant information, match it against requirements, assign a score, and offer a detailed explanation. Every stage of this process is meticulously recorded in LangSmith, allowing for complete transparency into the model's reasoning.

```
Resume Text ──▶ Extract ──▶ Match ──▶ Score ──▶ Explain ──▶ Verdict
                  │           │         │          │
                  ▼           ▼         ▼          ▼
               skills      gaps      0–100     hire/hold/
               tools       hits    weighted     reject
               exp.       bonus    breakdown
```

---

## System Architecture

The project is structured as follows:

```
resume_screener/
│
├── prompts/
│   ├── __init__.py
│   └── templates.py        ← Contains 4 distinct PromptTemplates (for extraction, matching, scoring, and explanation)
│
├── chains/
│   ├── __init__.py
│   └── pipeline.py         ← Implements the LCEL pipeline: prompt | llm | parser
│
├── data/
│   └── resumes.py          ← Includes 3 sample resumes (Strong, Average, Weak) along with a Job Description
│
├── resume_screening.ipynb  ← The primary Jupyter notebook for execution
├── main.py                 ← Command Line Interface (CLI) entry point
└── requirements.txt
```

---

## The Screening Process — Four Steps to Precision

This pipeline employs a four-step methodology to ensure accurate and hallucination-free resume screening.

### Step 1 · Information Extraction
This phase involves parsing the resume to identify key elements such as skills, tools, years of experience, educational background, certifications, and project involvement. A strict principle is followed: **only information explicitly stated in the resume is considered.**

### Step 2 · Requirement Alignment
Here, the extracted candidate profile is compared against the specified job requirements. The output includes a clear breakdown of matched skills, any missing proficiencies, bonus skills identified, and the alignment of experience and education.

### Step 3 · Quantitative Assessment (0–100)
Candidates are evaluated using a weighted scoring rubric, ensuring an objective assessment based on predefined criteria:

| Dimension | Weight |
|---|---|
| Skills Match | 40 pts |
| Experience | 25 pts |
| Education | 15 pts |
| Bonus Skills | 10 pts |
| Projects | 10 pts |

### Step 4 · Detailed Justification
Utilizing few-shot prompting, this step generates a comprehensive explanation highlighting the candidate's strengths and areas for improvement. It concludes with a clear hiring recommendation: **Proceed / Hold / Reject**.

---

## Illustrative Results

Below are examples of the system's output for different candidate profiles:

```
══════════════════════════════════════════════════════════
  Arjun Mehta  [Strong Candidate]
══════════════════════════════════════════════════════════
  Score     : 88/100  (Strong)
  Matched   : [\'Python\', \'scikit-learn\', \'XGBoost\', \'TensorFlow\', \'SQL\', ...]
  Missing   : [\'Apache Spark\']
  
  Summary   : Strong fit for the Data Scientist role with 4 years of
              hands-on ML experience and full coverage of core requirements.
              
  Verdict   : ✅ Proceed to interview

──────────────────────────────────────────────────────────
  Priya Sharma  [Average Candidate]
══════════════════════════════════════════════════════════
  Score     : 54/100  (Average)
  Missing   : [\'TensorFlow\', \'PyTorch\', \'XGBoost\', \'Apache Spark\']
  Verdict   : ⏸  Hold for further review

──────────────────────────────────────────────────────────
  Rahul Verma  [Weak Candidate]
══════════════════════════════════════════════════════════
  Score     : 11/100  (Weak)
  Verdict   : ❌ Reject
```

---

## Getting Started

Follow these steps to set up and run the resume screening system:

### 1. Obtain API Credentials

Secure the necessary API keys from the following services:

| Service | URL | Free? |
|---|---|---|
| Groq | [console.groq.com/keys](https://console.groq.com/keys) | ✅ Yes |
| LangSmith | [smith.langchain.com](https://smith.langchain.com) | ✅ Yes |

### 2. Installation

Clone the repository and install dependencies:

```bash
git clone https://github.com/Aadithyaar22/resume-screener.git
cd resume-screener
pip install -r requirements.txt
```

### 3. Configure API Keys (within the notebook — avoid hardcoding)

Set your API keys as environment variables:

```python
from getpass import getpass
import os

os.environ["GROQ_API_KEY"]         = getpass("Groq API Key: ")
os.environ["LANGCHAIN_API_KEY"]    = getpass("LangSmith API Key: ")
os.environ["LANGCHAIN_TRACING_V2"] = "true"
os.environ["LANGCHAIN_PROJECT"]    = "resume-screener"
```

### 4. Execution

Run the system using either the Jupyter notebook or the CLI:

```bash
# For the Notebook
jupyter notebook resume_screening.ipynb

# Alternatively, via CLI
python main.py
```

---

## LangSmith Integration for Traceability

Every execution is automatically traced. Navigate to your project at [smith.langchain.com](https://smith.langchain.com) to observe:

- Three parent runs, each tagged as `strong`, `average`, or `weak`.
- Four child spans per run, detailing each step of the pipeline.
- Comprehensive input and output data at every stage.
- Token usage and latency metrics for each API call.

Ensure `LANGCHAIN_TRACING_V2=true` is maintained for active tracing.

---

## Technology Stack

This project leverages the following technologies:

| Layer | Tool |
|---|---|
| LLM | Groq · LLaMA 3.1 8B Instant |
| Orchestration | LangChain LCEL |
| Observability | LangSmith |
| Output Parsing | JSON mode + regex fallback |
| Notebook | Jupyter |

---

## Prompt Engineering Strategies

Key decisions in prompt engineering include:

- **JSON output enforcement:** The LLM is configured to enforce JSON mode (`response_format: json_object`), preventing malformed responses.
- **Explicit non-hallucination directive:** Each prompt includes a clear instruction: *"Do NOT infer skills not present in the resume"*, ensuring factual accuracy.
- **Few-shot examples:** The explanation prompt incorporates a few-shot example to guide the model towards the desired output style.
- **Weighted scoring rubric:** The scoring prompt explicitly includes a weighted rubric, making the model's arithmetic transparent and verifiable.

---
