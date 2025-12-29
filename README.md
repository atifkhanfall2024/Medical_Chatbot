# 🩺 MediBot – AI Medical Chatbot using RAG

An intelligent **AI Medical Chatbot** built using **Retrieval-Augmented Generation (RAG)** that allows users to interact with medical documents and receive accurate, context-aware answers.  
The chatbot uses **vector embeddings** and a **FAISS vector database** to retrieve relevant information and combines it with a **Large Language Model (LLM)** for response generation.

---

## 📌 Author
**Muhammad Atif Khan**

---

## 📖 Project Overview

MediBot is a modern document-based AI chatbot designed to answer medical queries by understanding and retrieving information from uploaded PDF documents.  
The project follows a **three-phase modular architecture**, making it scalable, maintainable, and easy to enhance.

This chatbot demonstrates a **complete end-to-end RAG pipeline**, from document ingestion to intelligent response generation.

---

## 🧠 What is RAG?

**Retrieval-Augmented Generation (RAG)** is an AI technique where:
1. Relevant information is retrieved from a vector database.
2. The retrieved context is passed to a Large Language Model.
3. The LLM generates accurate and grounded responses.

RAG improves factual accuracy and reduces hallucinations in AI responses.

---

## 🏗️ Project Layout

### 🔹 Phase 1 – Setup Memory for LLM (Vector Database)
- Load raw medical PDF documents
- Split documents into chunks
- Generate vector embeddings
- Store embeddings in **FAISS**

---

### 🔹 Phase 2 – Connect Memory with LLM
- Setup **Mistral LLM** using Hugging Face
- Connect FAISS vector store with LLM
- Create retrieval and generation chain using LangChain

---

### 🔹 Phase 3 – Setup Chatbot UI
- Build chatbot interface using **Streamlit**
- Load FAISS vector store using cache
- Implement **Retrieval-Augmented Generation (RAG)**

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|----|----|
| **LangChain** | Framework for building LLM applications |
| **Hugging Face** | Model hub and embeddings |
| **Mistral** | Large Language Model |
| **FAISS** | Vector database for similarity search |
| **Streamlit** | Chatbot user interface |
| **Python** | Programming language |
| **VS Code** | Development environment |

---

## 🧩 Technical Architecture

1. PDF documents are loaded and chunked  
2. Chunks are converted into vector embeddings  
3. Embeddings are stored in FAISS  
4. User query is embedded and matched against FAISS  
5. Relevant chunks are retrieved  
6. LLM (Mistral) generates response using retrieved context  
7. Answer is displayed in Streamlit UI  

---

## ▶️ How to Run the Project

### 1️⃣ Clone the Repository
```bash
git 
cd medibot-rag-chatbot




