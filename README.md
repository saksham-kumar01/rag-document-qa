# RAG-Based Document Question Answering System

A production-ready Retrieval-Augmented Generation (RAG) application that allows users to upload documents and ask context-aware questions using Large Language Models.

Built and maintained by **Saksham Kumar**.

---

## Features

- Upload and process PDF / TXT documents
- Text chunking and embedding generation
- FAISS vector database for semantic similarity search
- Context-aware answers using OpenAI LLM
- Interactive Streamlit user interface

---

## Architecture Overview

1. Documents are loaded and split into smaller chunks
2. Each chunk is converted into vector embeddings
3. Embeddings are stored in FAISS vector store
4. User query is embedded and matched against stored vectors
5. Retrieved context is passed to the LLM to generate accurate answers

---

## Tech Stack

- Python
- LangChain
- FAISS
- OpenAI API
- Streamlit
- Docker

---

## Setup Instructions

```bash
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
streamlit run app.py
```
