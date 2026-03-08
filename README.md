<div align="center">

# 🇮🇳 RAG Bench India

### RAG Evaluation Benchmark for Indian-Language Documents

**Evaluates retrieval precision, answer faithfulness, and hallucination rate using Indian-context documents.**

[![Python](https://img.shields.io/badge/Python-3.9+-blue.svg)](https://python.org)
[![RAG](https://img.shields.io/badge/RAG-Pipeline-orange.svg)](#)
[![Multilingual NLP](https://img.shields.io/badge/Multilingual-NLP-blue.svg)](#)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

</div>

---

## 🧠 Why I Built This

> **Evaluates retrieval precision, answer faithfulness, and hallucination rate using Indian-context documents.**

Most RAG benchmarks use English Wikipedia. That's fine if your users only speak English and your documents are all Western.

RAG Bench India uses:
- **SEBI filings** — Financial regulatory documents in Indian English
- **Government policy documents** — Multilingual, bureaucratic, context-heavy
- **Healthcare texts** — Clinical guidelines in Indian languages

Evaluates three dimensions across three embedding models:
1. **Retrieval Precision** — Did the right chunks get retrieved?
2. **Answer Faithfulness** — Is the generated answer actually grounded in retrieved context?
3. **Hallucination Rate** — How often does the model fabricate facts not in the source?

Built because the tools on your resume need something to be measured against.

---

## ✨ Features

| Feature | Description |
|---------|-------------|
| 📊 **3-Dimension Evaluation** | Retrieval precision, answer faithfulness, hallucination rate |
| 🇮🇳 **Indian Document Corpus** | SEBI filings, government policies, healthcare texts |
| 🔄 **3 Embedding Models** | Compare performance across different embedding approaches |
| 📈 **Benchmark Dashboard** | Visual comparison of model performance on Indian documents |
| 🎮 **Demo Mode** | Works without API keys — uses pre-computed evaluations |
| 🔌 **Multi-LLM Backend** | OpenAI, Gemini, Ollama support |

---

## 🚀 Quick Start

```bash
git clone https://github.com/tekigowtham2204/rag-bench-india.git
cd rag-bench-india
python -m venv .venv && .venv\Scripts\activate
pip install -r requirements.txt
streamlit run app.py
```

---

## 🎮 How It Works

1. **Select a document corpus (SEBI, government, healthcare)**
2. **Choose embedding models to compare**
3. **Run retrieval + generation pipeline on benchmark queries**
4. **Get scored on precision, faithfulness, and hallucination rate**
5. **Compare results across models on the dashboard**

---

## 📁 Project Structure

```
rag-bench-india/
├── app.py                          # Streamlit entry point with benchmark dashboard
├── src/
│   ├── core/
│   │   ├── benchmark.py           # Benchmark dataset with Indian-language documents
│   │   └── evaluator.py           # RAG evaluation engine — precision, faithfulness, hallucination
│   └── llm/
│       └── base.py                 # LLM abstraction layer
├── requirements.txt
├── .env.example
├── .gitignore
└── LICENSE
```

---

## 🛠️ Stack

RAG · LLM Evaluation · Python · Multilingual NLP

---

## 👤 Author

**Gowtham Bhaskar Teki**
- GitHub: [@tekigowtham2204](https://github.com/tekigowtham2204)
- LinkedIn: [gowthambhaskar](https://linkedin.com/in/gowthambhaskar)

---

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.
