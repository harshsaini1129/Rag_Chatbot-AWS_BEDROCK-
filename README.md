# ✈️ Air India Chat Assistant (RAG using ChromaDB)

This project is a **Retrieval-Augmented Generation (RAG)** based chat assistant that answers questions about **Air India** using official PDF documents.  
It combines **ChromaDB** for vector storage, **Amazon Bedrock** for embeddings and LLM inference, and **Streamlit** for a simple chat UI.

---

## 🚀 Features

- 📄 Load and process multiple Air India PDF documents
- ✂️ Chunk large documents for better retrieval
- 🧠 Generate embeddings using **Amazon Titan Embeddings**
- 🗄️ Store and search vectors using **ChromaDB**
- 🔍 Perform semantic similarity search
- 🤖 Generate accurate answers using **Amazon Nova Pro (Bedrock LLM)**
- 🖥️ Interactive chat interface built with **Streamlit**

---

## 🏗️ Architecture (High Level)

PDF Documents
↓
Document Loader (LangChain)
↓
Text Chunking
↓
Amazon Titan Embeddings
↓
ChromaDB (Vector Store)
↓
Similarity Search
↓
Amazon Nova Pro (LLM)
↓
Streamlit UI

---

## 📂 Project Structure

├── app.py # Streamlit UI
├── main.py # RAG logic (ChromaDB + Bedrock)
├── test.py # Bedrock streaming test
├── AirIndia/ # Folder containing PDF documents
│ ├── Air India Fact Sheet.pdf
│ ├── Aiesl Employees service regulation.pdf
│ ├── Domestic Routes Feb 2025.pdf
│ ├── International Routes Feb 2025.pdf
│ └── Other Air India PDFs
├── chroma_vectorestore/ # Persisted ChromaDB vectors
└── README.md

## ⚙️ Tech Stack

- **Python**
- **Streamlit** – UI
- **LangChain**
- **ChromaDB** – Vector database
- **AWS Bedrock**
  - Amazon Titan Embeddings (`amazon.titan-embed-text-v2`)
  - Amazon Nova Pro (`amazon.nova-pro-v1`)
- **Boto3**
- **Tiktoken**

## 🔑 Prerequisites

1. **AWS Account** with Bedrock access enabled
2. **AWS Credentials configured**
   ```bash
   aws configure
   ```

📦 Installation
pip install streamlit langchain langchain-community langchain-chroma boto3 tiktoken chromadb
