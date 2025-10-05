# 💊 PharmaQuery - Pharmaceutical Insight Retrieval System

PharmaQuery is an intelligent Retrieval-Augmented Generation (RAG) application designed to help users explore and understand pharmaceutical research more effectively. It leverages **LangChain**, **Google Gemini**, and **Chroma** to enable contextual insights from uploaded research papers in PDF format.

---

## 🚀 Summary

PharmaQuery provides AI-driven assistance for pharmaceutical professionals, students, and researchers. It retrieves and synthesizes contextual knowledge from uploaded documents, allowing users to ask questions and get precise, context-based answers using the Gemini 1.5 Pro model.

---

## ✨ Features

- 📄 **Document Upload:** Upload multiple pharmaceutical research PDFs.
- 🔍 **RAG-based Retrieval:** Extracts and understands information from your documents using embeddings and vector databases.
- 🤖 **AI-Powered Responses:** Uses Google Gemini to generate precise and context-aware answers.
- 🔐 **Secure API Key Storage:** Manage your Gemini API key safely in Streamlit session state.
- 🧠 **Chunk-based Text Splitting:** Uses SentenceTransformer for optimal context chunking.
- 💾 **Persistent Database:** Stores embeddings locally using Chroma for reusability.

---

## 🧰 Use Cases

- 🧬 **Drug Discovery Insights:** Ask about novel AI-driven approaches in drug development.
- 📚 **Research Analysis:** Summarize or clarify complex pharmaceutical studies.
- 🧫 **Pharmacology Students:** Learn and query academic materials more effectively.
- 🧪 **R&D Professionals:** Quickly find references or answers from uploaded studies.

---

## ⚙️ Installation

### Prerequisites
Ensure you have Python 3.9+ installed.

### 1. Clone the repository
```bash
git clone https://github.com/yourusername/pharmaquery.git
cd pharmaquery
```

### 2. Create a virtual environment
```bash
python -m venv venv
source venv/bin/activate    # On macOS/Linux
venv\Scripts\activate     # On Windows
```

### 3. Install dependencies
```bash
pip install -r requirements.txt
```

### 4. Run the application
```bash
streamlit run app.py
```

---

## 📦 Dependencies

| Library | Purpose |
|----------|----------|
| **streamlit** | UI framework for the application |
| **langchain** | Core framework for chaining AI components |
| **langchain-google-genai** | Google Gemini API integration |
| **langchain-chroma** | Chroma vector database connector |
| **langchain-community** | Community-supported document loaders |
| **sentence-transformers** | Text splitting and embedding utility |
| **PyPDFLoader** | PDF parsing and loading tool |

---

## 🔑 API Setup

1. Obtain your **Gemini API Key** from [Google AI Studio](https://makersuite.google.com/).
2. Enter it in the sidebar input of the Streamlit app.

---
