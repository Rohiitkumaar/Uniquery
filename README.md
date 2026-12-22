# UniQuery: AI-Powered University Knowledge Assistant

A RAG (Retrieval-Augmented Generation) chatbot that answers questions from university PDF documents, such as syllabi, and shows the source file and page numbers.

## Features

- Chat interface with ranked source citations
- Hybrid retrieval: vector search re-ranked by keyword, phrase and filename matches
- Cross-page chunking to keep multi-page content together
- Admin portal to upload, replace, delete and reset PDFs
- Persistent vector storage with local embeddings

## Tech Stack

Python, Streamlit, LangChain, ChromaDB, Google Gemini

## Setup

1. Clone the repository and open its folder.

2. Create a virtual environment and install dependencies (Python 3.10 or later recommended):

   ```bash
   python -m venv venv
   source venv/bin/activate      # Windows: venv\Scripts\activate
   pip install -r requirements.txt
   ```

3. Create a `.env` file in the project root:

   ```env
   GOOGLE_API_KEY=your_gemini_api_key
   ADMIN_USERNAME=your_username
   ADMIN_PASSWORD=your_strong_password
   ```

4. Run the app:

   ```bash
   streamlit run app.py
   ```

## Usage

1. Click **Admin**, log in, and upload your PDF files.
2. Click **Chat** to return and ask questions.

## Project Structure

```
app.py              # Entry point and navigation
core/config.py      # Settings, embeddings and LLM
core/vectorstore.py # PDF indexing and storage
core/qa_engine.py   # Retrieval and answer generation
views/              # Chat and admin screens
```
