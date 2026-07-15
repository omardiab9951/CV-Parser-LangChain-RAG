# 🧠 CV Candidate Profile Parser

### LLM-powered resume parsing using LangChain + Hugging Face

![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=for-the-badge&logo=python&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-0.3.7-1C3C3C?style=for-the-badge&logo=chainlink&logoColor=white)
![HuggingFace](https://img.shields.io/badge/🤗%20HuggingFace-Inference%20API-FFD21E?style=for-the-badge)
![Qwen](https://img.shields.io/badge/Model-Qwen2.5--7B--Instruct-6E56CF?style=for-the-badge)
![Kaggle](https://img.shields.io/badge/Built%20on-Kaggle-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white)

---

## 📋 Overview

This project takes a **CV/resume in PDF format** and uses a **Large Language Model** to extract structured candidate information — turning unstructured text into a clean, predictable **JSON object**.

It's built using **LangChain's `StructuredOutputParser`**, which defines an exact output schema and instructs the LLM to follow it, making the AI's response reliably parseable every time.

---

## ✨ What It Extracts

| Field | Type | Description |
|---|---|---|
| 🧑 `full_name` | `string` | Candidate's full name |
| 📧 `email` | `string` | Candidate's email address |
| 🎓 `education` | `list[object]` | Degree, institution, year |
| 🛠️ `skills` | `list[string]` | Technical & soft skills |
| 💼 `experience` | `list[object]` | Role, company, years |

---

## 🏗️ How It Works

```
📄 CV (PDF)
   │
   ▼
📝 Text Extraction (pypdf)
   │
   ▼
🧩 Schema Definition (LangChain StructuredOutputParser)
   │
   ▼
💬 Prompt Construction (CV text + format instructions)
   │
   ▼
🤖 LLM Inference (Qwen2.5-7B-Instruct via Hugging Face)
   │
   ▼
✅ Parsed, Clean JSON Output
```

---

## 🧰 Tech Stack

- **LangChain** `0.3.7` — prompt templating & structured output parsing
- **Hugging Face Inference API** — free, hosted LLM access
- **Qwen/Qwen2.5-7B-Instruct** — instruction-tuned model for extraction
- **pypdf** — PDF text extraction
- **Kaggle Notebooks** — development & execution environment

---

## 🚀 Getting Started

### 1. Clone or open in Kaggle
Upload the notebook to a new Kaggle Notebook, or run it locally in Jupyter.

### 2. Add your Hugging Face token
Get a free token at [huggingface.co/settings/tokens](https://huggingface.co/settings/tokens).

**On Kaggle:** `Add-ons → Secrets → Add a new secret` → label it `HF_TOKEN`

### 3. Install dependencies
```bash
pip install -q langchain==0.3.7 langchain-community==0.3.7 huggingface_hub pypdf
```

### 4. Add your CV as input
Upload your CV PDF as a Kaggle dataset, or place it in your working directory.

### 5. Run the notebook
Executes end-to-end: extract → prompt → infer → parse → JSON output.

---

## 📤 Sample Output

```json
{
  "full_name": "John Smith",
  "email": "john.smith@email.com",
  "education": [
    { "degree": "B.Sc. Computer Science", "institution": "MIT", "year": 2020 }
  ],
  "skills": ["Python", "Machine Learning", "Data Analysis"],
  "experience": [
    { "role": "Software Engineer", "company": "Google", "years": "2020-2023" },
    { "role": "Data Scientist", "company": "OpenAI", "years": "2023-Present" }
  ]
}
```

---

## 🔐 Security Notes

- No API keys are hardcoded — all secrets are loaded via **Kaggle Secrets** at runtime
- Never commit `.ipynb` files with printed token values in cell outputs

---

## 📌 Future Improvements

- [ ] Add `RetryOutputParser` for handling malformed LLM responses
- [ ] Support batch parsing of multiple CVs
- [ ] Wrap into a reusable Python function / package
- [ ] Add a lightweight Streamlit or Gradio UI

---

## 👤 Author

**Omar Diab**
B.Tech. Data Science & AI — El Sewedy University of Technology (Polytechnic of Egypt)

---

<p align="center">⭐ If you find this useful, consider starring the repo!</p>
