# 📰 News Research Tool – RAG-Powered Web Article QA

This project is an **AI-powered News Research Tool** that allows users to input URLs of news articles and ask questions about their content using a **Retrieval-Augmented Generation (RAG)** pipeline.

It leverages:
- **LangChain**
- **Groq + LLaMA 3 (70B)**
- **FAISS Vector Store**
- **HuggingFace Embeddings**
- **Streamlit** for a simple web interface

---

## 🔍 Features

- Enter up to 3 news article URLs via the web interface.
- Automatically loads and processes the content of the web pages.
- Splits text into manageable chunks.
- Converts text into embeddings using HuggingFace's `all-mpnet-base-v2`.
- Stores embeddings in a **FAISS vector index**.
- Uses **LLaMA 3 (70B)** via **Groq API** for answering user questions.
- Displays answers and references sources for transparency.

---

## 🧠 Tech Stack

| Component         | Library / Model                                      |
|------------------|------------------------------------------------------|
| LLM              | [Groq API](https://console.groq.com/) (LLaMA3-70B)   |
| Embeddings       | `sentence-transformers/all-mpnet-base-v2`            |
| Vector Store     | FAISS                                                |
| RAG Framework    | LangChain                                            |
| Frontend         | Streamlit                                            |
| Document Loader  | LangChain WebBaseLoader                              |

---

## 🛠️ Setup Instructions

### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/news-research-rag.git
cd news-research-rag
```

### 2. Create and Activate a Virtual Environment

```bash
python -m venv venv
source venv/bin/activate  # On Windows use `venv\Scripts\activate`
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Set Environment Variables
Create a .env file in the root directory:
```bash
GROQ_API_KEY=your_groq_api_key_here
```

---

## 🧪 Running the App

```bash
streamlit run app.py
```

---

## 🗂️ Project Structure

```bash
.
├── app.py                     # Main Streamlit app
├── faiss_store_huggingface.pkl # Saved FAISS vector store
├── requirements.txt           # Python dependencies
├── .env                       # API keys and environment variables
├── README.md # Project documentation
└── .gitignore # Ignore folders
```

---


## ❓How It Works
1. Enter URLs: Up to 3 news articles can be added.

2. Process URLs: Loads web content and creates FAISS embeddings.

3. Ask Questions: Enter a question to query across the combined content.

4. Get Answers + Sources: LLaMA3 via Groq generates a sourced answer.

---

## 📌 Notes

- The FAISS index is saved to faiss_store_huggingface.pkl. You can reuse it without reprocessing if it already exists.

- URLs are processed only when the "Process URLs" button is clicked.

- The model response is trimmed to remove "FINAL ANSWER:" for clarity.

---

## 🙌 Acknowledgements
- [LangChain](https://www.langchain.com/)
- [Groq](https://groq.com/)
- [HuggingFace Sentece Transformers](https://huggingface.co/sentence-transformers/all-mpnet-base-v2)
- [Streamlit](https://streamlit.io/)