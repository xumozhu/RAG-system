[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/xumozhu/RAG-system/blob/main/RAG_demo.ipynb)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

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

### ▶️  Option 2: Run locally

1. **Clone the repository**
   ```bash
   git clone https://github.com/xumozhu/RAG-system.git
   cd RAG-system

2. **Install dependencies**
- Preferred (one command):
   ```bash
    pip install -r requirements.txt

- Or minimal manual install:
    ```bash
    pip install torch torchvision torchaudio --extra-index-url https://download.pytorch.org/whl/cu121
    pip install PyMuPDF
    pip install sentence-transformers
    pip install faiss-cpu
    pip install transformers
These are the main packages required to run the notebook. Tested with Python 3.10.

3. **Set your Hugging Face token (two options)**
- Option A: Environment variable:
  - macOS/Linux:
    ```bash
    export HF_TOKEN=your_token_here
  - Windows (PowerShell):
    ```powershell
    setx HF_TOKEN "your_token_here"
  Restart the terminal after running setx.
- Option B: Input at runtime:
  If you don’t set the env var, the notebook will ask you to paste the token when it runs.

4. **Run the notebook**
   ```bash
   jupyter notebook RAG_demo.ipynb
or open it directly in VS Code with the Jupyter extension.

## 🔑 Get a Hugging Face API Token

1. Go to Hugging Face → Settings → Access Tokens:  
   👉 https://huggingface.co/settings/tokens  

2. Click **New token**, choose **Read** access, and copy the token.  

3. Use it in one of two ways:
   - **Option A: Environment variable**  
     ```bash
     # macOS / Linux
     export HF_TOKEN=your_token_here

     # Windows (PowerShell)
     setx HF_TOKEN "your_token_here"
     ```
     Restart the terminal after running `setx`.

   - **Option B: Paste at runtime**  
     If you don’t set the env var, the notebook will ask you:  
     ```
     Please enter your Hugging Face API Token:
     ```

## 📂 Sample docs

 - This demo reads files from `./docs_sample/` (already included with `intro.txt`, `faq.txt`).  
 - To try your own docs, just drop `.pdf` files into `./docs_sample/` and re-run.  
      
      ---
      
      > 💡 In the notebook, we add a setup cell at the very top:  
      > - Login to **Hugging Face** (via env var or manual input)  
      > - Auto-scan all files in `docs_sample/`
      
      ```python
      # ---- Setup (safe) ----
      import os, glob
      from huggingface_hub import login
      
      # Get Hugging Face token (from env or user input)
      HF_TOKEN = os.getenv("HF_TOKEN")
      if HF_TOKEN is None:
          HF_TOKEN = input("Please enter your Hugging Face API Token: ")
      
      login(token=HF_TOKEN)
      
      # Collect all sample docs
      doc_files = glob.glob("./docs_sample/*")
      print("Loaded docs:", doc_files)

## 📊 Example

Sample docs included in (`docs_sample/`):
(`Sample Document.pdf`)
- **Query:** What is the fundamental premise of the Dietary Guidelines?
- **Retrieved Doc:** (`Sample Document.pdf`)
- **Answer:** That everyone can benefit from shifting food and beverage choices to support healthy dietary patterns.

## 📸 Demo

Here is a sample run of the RAG system:

![Demo screenshot](assets/demo.png)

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

## 🔮 Future Improvements
- Add a web UI for easier interaction
- Support larger datasets
- Optimize retrieval with FAISS-GPU

## 📬 Contact
- **Author:** Xumo Zhu
- **Github:** https://github.com/xumozhu

