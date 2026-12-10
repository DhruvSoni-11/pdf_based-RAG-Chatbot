# PDF RAG Application
## Demo
![AI Room booking chatbot - Demo](demo.gif)

A Retrieval-Augmented Generation (RAG) application that allows users to ask questions about PDF documents.

The application retrieves relevant information from PDF documents using semantic similarity search and generates context-aware answers using a Large Language Model.



## Features

- Load and process multiple PDF documents.
- Extract text from PDF files.
- Split documents into smaller chunks.
- Generate semantic embeddings using Sentence Transformers.
- Store embeddings in ChromaDB.
- Retrieve relevant document chunks using similarity search.
- Generate answers using Groq LLM.
- Return source documents, page numbers and confidence scores.

## Architecture

PDF Documents
    |
    v
PDF Loader
    |
    v
Text Chunking
    |
    v
Embedding Generation
    |
    v
ChromaDB Vector Store
    |
    v
Similarity Search
    |
    v
Context Retrieval
    |
    v
Groq LLM
    |
    v
Generated Answer

## Tech Stack

| Technology | Purpose |
|---|---|
| Python | Backend development |
| PyPDF | PDF processing |
| LangChain | Document loading and splitting |
| Sentence Transformers | Embedding generation |
| ChromaDB | Vector database |
| Groq | LLM inference |

## Project Structure

```text
pdf_based-RAG-Chatbot/
│
├── src/
│   ├── config.py
│   ├── document_processor.py
│   ├── rag_pipeline.py
│   ├── retriever.py
│   └── vector_store.py
├── data/
│   └── vector_store/
├── main.py
├── api.py
├── streamlit_app.py
├── .gitignore
├── requirements.txt
└── README.md
```

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/DhruvSoni-11/pdf_based-RAG-Chatbot.git
```

### 2. Create virtual environment

```bash
python -m venv venv
```

Activate it:

Windows(cmd):
```bash
venv\Scripts\activate
```

Linux / macOS:
```bash
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

Create a `.env` file and add your Groq API key.

```env
GROQ_API_KEY=your_api_key
```

### 5. How to Run chatbot
after activate the virtual environment

for backend:
```bash
uvicorn api:app --reload
```
for Frontend:
```bash
streamlit run streamlit_app.py
```


## Author

Dhruv Soni

Computer Science Student