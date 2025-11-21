# Multi-Modal RAG QA System

A Retrieval-Augmented Generation (RAG) question answering system that processes multi-modal documents (text, tables, and images) to provide context-aware answers to user queries about the content of the document.

## Project Overview

This system is designed to analyze the Qatar IMF Report and answer questions about its content. The application uses advanced natural language processing techniques to extract information from the document and provide accurate, cited answers to user queries.

## Features

- Multi-modal document processing (text, tables, images)
- Semantic search using vector embeddings
- Context-aware question answering with citations
- Interactive web interface built with Streamlit
- Support for PDF documents

## System Architecture

1. **Document Processing**: Extracts text, tables, and images from PDF documents
2. **Embedding Creation**: Converts document chunks into vector representations using sentence transformers
3. **Vector Storage**: Stores embeddings in a FAISS vector database for efficient similarity search
4. **Question Answering**: Uses language models to generate answers based on retrieved document chunks
5. **Web Interface**: Provides an interactive chat interface for querying the document

## Requirements

- Python 3.8+
- Dependencies listed in [requirements.txt](file:///c:/Users/Lenovo/Desktop/company/multi-model_assignment/requirements.txt)

## Installation

1. Clone or download the repository
2. Install the required dependencies:
   ```
   pip install -r requirements.txt
   ```

## Usage

### Setting Up the System

1. **Place the PDF document** in the `data/raw/` directory with the name `qatar_test_doc.pdf`

2. **Run the processing pipeline**:
   ```
   python run_pipeline.py
   ```
   This will:
   - Create necessary directories
   - Process the document to extract text, tables, and images
   - Create embeddings for all document chunks
   - Build the vector store

3. **Start the web application**:
   ```
   streamlit run app.py
   ```

### Manual Steps (Alternative)

If you prefer to run each step manually:

1. **Create directories**:
   ```
   python config.py
   ```

2. **Process the document**:
   ```
   python process_document.py
   ```

3. **Create embeddings**:
   ```
   python create_embeddings.py
   ```

4. **Run the application**:
   ```
   streamlit run app.py
   ```

## File Structure

```
multi-model_assignment/
├── app.py                 # Streamlit web application
├── config.py              # Configuration settings
├── create_embeddings.py   # Embedding creation script
├── document_processor.py  # Document processing logic
├── llm_qa.py             # Question answering system
├── process_document.py    # Document processing orchestrator
├── run_pipeline.py       # Full pipeline execution
├── vector_store.py       # Vector storage implementation
├── requirements.txt      # Python dependencies
├── data/
│   ├── raw/              # Raw PDF documents
│   ├── processed/        # Processed document chunks
│   ├── vector_store/     # FAISS vector database
│   └── images/           # Extracted images
```

## Models Used

- **Embedding Model**: `sentence-transformers/all-MiniLM-L6-v2`
- **Language Model**: `google/flan-t5-base`

## How It Works

1. The system processes the input PDF document, extracting text, tables, and images
2. Each extracted chunk is converted into a vector embedding using the sentence transformer model
3. The embeddings are stored in a FAISS vector database for efficient similarity search
4. When a user asks a question, the system:
   - Converts the question into an embedding
   - Searches the vector database for the most relevant document chunks
   - Uses the language model to generate an answer based on the retrieved chunks
   - Provides citations to the source material

## Web Interface

The web interface provides:
- A chat-like interface for asking questions
- Real-time answer generation with source citations
- Document statistics showing the number of text chunks, tables, and images processed
- Option to clear chat history

## Troubleshooting

- If you encounter OCR errors, ensure Tesseract is installed and in your PATH
- If the LLM model fails to load, the system will fall back to a simpler QA approach
- Make sure the PDF document is placed in the correct location (`data/raw/qatar_test_doc.pdf`)

## Contributing

This project is for educational purposes. Feel free to extend the functionality by:
- Adding support for more document types
- Implementing more advanced embedding models
- Improving the question answering accuracy
- Enhancing the user interface
