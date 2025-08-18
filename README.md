# 📖 RAG-system

This repository contains a demo implementation of a **Retrieval-Augmented Generation (RAG) system**.  
RAG combines **document retrieval** with **large language models (LLMs)** to generate more accurate and grounded answers.

This project was originally developed during my internship. For this public portfolio version, I replaced company documents with **sample PDF documents** (`docs_sample/`) so that anyone can run the demo safely.

---

## ⚙️ Features
- 📂 Load and process **PDF documents**
- 🔍 Retrieve relevant content using embeddings
- 🤖 Generate answers with a language model
- 📊 Includes **sample PDFs** (`docs_sample/`) for quick testing

---

## 🚀 Quick Start

You can run this project in **two ways**:

### ▶️ Option 1: Run on Google Colab (recommended if no local GPU)
Click the badge below to open in Colab:

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xumozhu/RAG-system/blob/main/RAG_demo.ipynb)

---

### 💻 Option 2: Run locally

1. **Clone the repository**
   ```bash
   git clone https://github.com/xumozhu/RAG-system.git
   cd RAG-system

2. **Install dependencies**
   ```bash
    pip install torch torchvision torchaudio --extra-index-url https://download.pytorch.org/whl/cu121
    pip install PyMuPDF
    pip install sentence-transformers
    pip install faiss-cpu
    pip install transformers
These are the main packages required to run the notebook. Tested with Python 3.10.

5. **Run the notebook**
   ```bash
   jupyter notebook RAG_demo.ipynb
or open it directly in VS Code with the Jupyter extension.

## 📊 Example

Sample docs included in (`docs_sample/`):
(`Sample Document.pdf`)
- **Query:** What is the fundamental premise of the Dietary Guidelines?
- **Retrieved Doc:** (`Sample Document.pdf`)
- **Answer:** That everyone can benefit from shifting food and beverage choices to support healthy dietary patterns.

## 📂 Repository Structure

```text
RAG-system/
├── RAG_demo.ipynb      # Main notebook with end-to-end RAG pipeline
├── docs_sample/        # Example PDF documents for testing
│   ├── Sample_Document.pdf
│   └── faq.pdf
└── README.md           # Project description (this file)
```


## 🎓 Why this project matters

- Demonstrates **practical skills** in:  
  - Natural Language Processing (NLP)  
  - Document Retrieval & Indexing  
  - Prompt Engineering  
  - Large Language Models (LLMs)  

- Shows ability to build an **end-to-end pipeline**:  
  Data ingestion → Embedding & Indexing → Retrieval → Generation  

- Example of adapting an **internship project** into a **safe open-source portfolio project**

## 📬 Contact
- **Author:** Xumo Zhu
- **Github:** https://github.com/xumozhu

