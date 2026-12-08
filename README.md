# 100 Days, 100 Mini Projects in AI 🚀

A hands-on journey to build **100 practical AI mini-projects in 100 days**.

The goal is to learn by building — covering Artificial Intelligence, Machine Learning, Deep Learning, NLP, Generative AI, LLMs, RAG, and AI Agents.

## 📌 Day 01 — PDF-Based RAG Question Answering System

### 🎯 Project Overview

Built a Retrieval-Augmented Generation (RAG) application that allows users to ask questions about a PDF document.

Instead of relying only on the LLM's internal knowledge, the system retrieves relevant information from the uploaded document and uses that context to generate grounded answers.

### ⚙️ Tech Stack

- Python
- Google Colab
- Sentence Transformers — `all-MiniLM-L6-v2`
- FAISS — Vector Similarity Search
- PyMuPDF — PDF Text Extraction
- LangChain Text Splitters
- Google Gemini API

### 🏗️ Architecture

PDF Upload → Text Extraction → Text Chunking → Embeddings → FAISS Vector Index → Query Embedding → Similarity Search → Retrieved Context → Gemini LLM → Answer

### ✨ Features Implemented

- PDF document ingestion using PyMuPDF.
- Recursive text chunking with overlap.
- Text embeddings using Sentence Transformers.
- Vector indexing and similarity search using FAISS.
- Top-K document retrieval.
- L2 distance-based similarity comparison.
- Metadata tracking with source filename and page number.
- Gemini-powered answer generation.
- Retrieval threshold to reject potentially irrelevant questions.

### 🧠 Key Concepts Learned

1. What are embeddings?
2. Cosine similarity vs. Euclidean distance.
3. Fixed-size vs. recursive chunking.
4. Chunk size and overlap.
5. Vector search using FAISS.
6. Top-K retrieval.
7. Metadata in RAG pipelines.
8. Grounded LLM responses and retrieval filtering.

### 🚀 Future Improvements

- Hybrid Search: BM25 + Dense Vector Search.
- Reranking retrieved documents.
- Improved citation handling.
- Better retrieval evaluation.
- Streamlit-based user interface.

### 📚 Learning Objective

Understand how a basic RAG pipeline works internally, from document ingestion to retrieval and LLM-based answer generation.

This is Day 01 of my **100 Days, 100 Mini Projects in AI** challenge.

More projects coming soon!

#100DaysOfAI #RAG #ArtificialIntelligence #GenerativeAI #Python #LLM
