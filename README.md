# 🧠 RAG System for “LLM Powered Autonomous Agents” Webpage  
This project implements a **Retrieval-Augmented Generation (RAG)** pipeline using **Gemini 2.5 Flash**, **LangChain**, **LangGraph**, and **Beautiful Soup** to extract, chunk, embed, store, and retrieve content from the webpage:

🔗 https://lilianweng.github.io/posts/2023-06-23-agent/

The system can answer questions about autonomous agent architectures by retrieving relevant webpage fragments, passing them into an LLM prompt, and generating a grounded response.

---

## 🚀 Project Overview

### **Pipeline Steps**
1. **Web Scraping**  
   - Use `WebBaseLoader` + BeautifulSoup (`bs4`) to extract structured HTML content.
2. **Document Splitting**  
   - Use `RecursiveCharacterTextSplitter` to chunk long text into manageable sections.
3. **Embeddings + Vector Store**  
   - Generate embeddings via **Gemini Embedding Model** (`gemini-embedding-001`).  
   - Store in an **InMemoryVectorStore** for fast similarity search.
4. **RAG Prompt**  
   - Load the retrieval-aware prompt from LangChain Hub.
5. **Graph Execution (LangGraph)**  
   - Build a simple two-node graph:
     - `retrieve` → searches vector store  
     - `generate` → synthesizes answer using retrieved documents  
6. **LLM Generation**  
   - Final answer generated using **Gemini 2.5 Flash**.

---

## 🧩 Features

- Uses **Google Gemini 2.5 Flash** for fast reasoning.
- Supports **document retrieval** using embeddings.
- Fully **in-memory** vector database (no external DB needed).
- Modular **LangGraph pipeline**.
- Clean and extendable architecture.


---

## 📦 Installation

### 1. Create virtual environment (recommended)
 ```bash
python -m venv venv
source .venv/bin/activate   # Mac/Linux
venv\Scripts\activate      # Windows
''''

### 2. Install dependencies
'''bash
pip install -r requirements.txt
'''

### 3. Set environment variables
'''bash
os.environ["LANGSMITH_API_KEY"] = getpass.getpass()
os.environ["GOOGLE_API_KEY"] = getpass.getpass("Enter API key for Google Gemini: ")
'''
