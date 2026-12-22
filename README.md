# InsightPDF

Chat with your PDF documents. InsightPDF extracts text from uploaded files, finds relevant passages for a question, and uses them as context for an AI-generated answer.

## RAG pipeline

1. Parse PDFs and split text into overlapping chunks with page metadata.
2. Create embeddings with Hugging Face `all-MiniLM-L6-v2` and store them in Qdrant.
3. Retrieve the five most relevant chunks for each question.
4. Send the retrieved context to Llama 3.1 8B Instruct through the Hugging Face Inference Router.

## Engineering highlights

- End-to-end retrieval-augmented generation (RAG)
- PDF ingestion, text chunking, embeddings, and vector search
- Context assembly and hosted LLM inference
- Next.js and React frontend, Express API, and Clerk authentication
- Qdrant vector database with local services defined in Docker Compose
