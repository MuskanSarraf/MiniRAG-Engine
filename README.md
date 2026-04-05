# RAG Pipeline Mini-Project

This is a Retrieval-Augmented Generation (RAG) pipeline built using Python and Jupyter Notebook. 

## Features
* **Document Ingestion:** Loads PDF documents using `PyPDFLoader`.
* **Chunking:** Splits documents into manageable pieces using `RecursiveCharacterTextSplitter`.
* **Embeddings:** Uses `sentence-transformers/all-MiniLM-L6-v2` to generate vector embeddings.
* **Vector Store:** Stores embeddings locally using `ChromaDB`.
* **Retrieval:** Performs semantic search to fetch the most relevant document chunks based on a user query.