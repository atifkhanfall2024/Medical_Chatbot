# 🩺 MediBot – AI Medical Chatbot using RAG

![Python](https://img.shields.io/badge/Python-3.9%2B-blue)
![LangChain](https://img.shields.io/badge/LangChain-0.1-green)
![Streamlit](https://img.shields.io/badge/Streamlit-1.31-red)
![License](https://img.shields.io/badge/License-MIT-yellow)

An intelligent **AI Medical Chatbot** built using **Retrieval-Augmented Generation (RAG)**. MediBot allows users to interact with medical documents (PDFs) and receive accurate, context-aware answers. It leverages **FAISS** for vector storage and integrates **Mistral** (via Hugging Face) or **Llama 3** (via Groq) for high-quality response generation.

---

## 📌 Author
**Muhammad Atif Khan, Zaheer Abbas**

---

## 📖 Project Overview

MediBot resolves the challenge of querying large medical documents by creating a searchable knowledge base. It follows a **three-phase modular architecture**:

1.  **Ingestion**: Loading and chunking medical PDFs.
2.  **Indexing**: Creating vector embeddings and storing them in a FAISS index.
3.  **Retrieval & Generation**: Using an LLM to answer user queries based on the retrieved context.

This project demonstrates a complete end-to-end RAG pipeline, ensuring factual accuracy and reducing hallucinations.

---

## 🚀 Features

-   **Document Ingestion**: seamless loading of PDF medical records or textbooks.
-   **Efficient Retrieval**: FAISS vector database for fast similarity search.
-   **State-of-the-Art LLMs**:
    -   **Mistral-7B** (via Hugging Face) for offline/local testing.
    -   **Llama 3** (via Groq) for fast inference in the web app.
-   **Interactive UI**: Clean and responsive chat interface using **Streamlit**.
-   **Context-Aware**: strict adherence to the provided document context to avoid misinformation.

---

## 📂 Project Structure

```plaintext
Medical_Chatbot/
├── data/                       # Directory for input PDF files
├── vectorstore/                # FAISS vector database storage
├── doc_env/                    # Documentation environment
├── medibot.py                  # Main Streamlit Chatbot Application
├── create_memory_for_llm.py    # Script to process PDFs and create FAISS index
├── connect_memory_with_llm.py  # CLI script to test RAG pipeline with Mistral
├── requirements.txt            # Python dependencies
└── README.md                   # Project documentation
```

---

## 🛠️ Prerequisites

Before you begin, ensure you have the following:

-   **Python 3.9+** installed.
-   **API Keys**:
    -   [Hugging Face Access Token](https://huggingface.co/settings/tokens) (for embeddings & Mistral).
    -   [Groq API Key](https://console.groq.com/keys) (for the Streamlit app's LLM).

---

## 📦 Installation

1.  **Clone the Repository**
    ```bash
    git clone https://github.com/Start-Tech-Academy/Medical-Chatbot-using-Llama2
    cd Medical_Chatbot
    ```
    *(Note: Replace URL with your actual repository URL if different)*

2.  **Create a Virtual Environment** (Recommended)
    ```bash
    # Using venv
    python -m venv venv
    source venv/bin/activate  # On Windows: venv\Scripts\activate
    ```

3.  **Install Dependencies**
    ```bash
    pip install -r requirements.txt
    ```

4.  **Configure Environment Variables**
    Create a `.env` file in the root directory and add your keys:
    ```ini
    HF_TOKEN=your_hugging_face_token_here
    GROQ_API_KEY=your_groq_api_key_here
    ```

---

## ▶️ Usage

### Phase 1: Ingest Data
Place your medical PDF files into the `data/` directory. Then run the ingestion script to create the vector database:

```bash
python create_memory_for_llm.py
```
*This will generate key-value pairs in the `vectorstore/` directory.*

### Phase 2: Run the Chatbot (Web App)
Launch the Streamlit interface to interact with your medical data:

```bash
streamlit run medibot.py
```
*The app will open in your default browser at `http://localhost:8501`.*

### Phase 3: CLI Testing (Optional)
To test the retrieval and generation logic in the terminal (using Mistral):

```bash
python connect_memory_with_llm.py
```

---

## 🧩 Technical Architecture

1.  **Load**: PDF documents are loaded from `data/`.
2.  **Split**: Text is split into chunks (500 characters, 50 overlap).
3.  **Embed**: Chunks are converted to vectors using `sentence-transformers/all-MiniLM-L6-v2`.
4.  **Store**: Vectors are saved locally using **FAISS**.
5.  **Retrieve**: User queries are embedded and matched against the index.
6.  **Generate**: Relevant context is passed to the LLM (Llama 3 or Mistral) to generate a precise answer.

---

## 🤝 Contributing

Contributions are welcome! Please fork the repository and submit a Pull Request.

---

## 📜 License

This project is licensed under the MIT License.
