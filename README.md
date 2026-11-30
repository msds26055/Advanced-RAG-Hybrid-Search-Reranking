Advanced RAG — Hybrid Search and Reranking

Project Overview

This project implements an Advanced Retrieval-Augmented Generation (RAG) system using a sample University Knowledge Base.

Unlike Basic RAG, this implementation combines semantic search, keyword search, hybrid retrieval, and Cross-Encoder reranking to improve document retrieval and answer relevance.

Technologies Used

Python

Google Colab

Sentence Transformers

FAISS

BM25

Reciprocal Rank Fusion (RRF)

Cross-Encoder

Hugging Face Transformers

FLAN-T5

Pandas

NumPy

Architecture and Workflow

Document Collection: Six sample university policy documents are used.

Document Chunking: Documents are divided into smaller overlapping chunks.

Semantic Search: FAISS retrieves relevant chunks using sentence embeddings.

Keyword Search: BM25 retrieves chunks based on keyword matching.

Hybrid Retrieval: Reciprocal Rank Fusion combines the two retrieval rankings.

Reranking: A Cross-Encoder evaluates and reorders retrieved chunks.

Answer Generation: FLAN-T5 generates answers using the retrieved context.

Project Structure

Advanced_RAG_Implementation.ipynb — Complete implementation and experiments.

README.md — Project documentation.

Installation

Install the required libraries:

pip install sentence-transformers faiss-cpu transformers==4.48.3 sentencepiece rank-bm25

How to Run

Open Advanced_RAG_Implementation.ipynb in Google Colab.

Run the notebook cells in order.

Load the document collection and create document chunks.

Build FAISS and BM25 indexes.

Perform hybrid retrieval using RRF.

Load the Cross-Encoder and rerank retrieved chunks.

Load FLAN-T5 and generate answers.

Test the system using the provided questions.

Sample Questions

What is the minimum attendance requirement?

What is the semester fee for Computer Science?

What are the library borrowing rules?

What are the admission requirements?

What scholarship opportunities are available?

Dataset Disclaimer

The university policy documents are illustrative sample documents created for academic demonstration. They are not official policies of any real university.

Conclusion

This project demonstrates an Advanced RAG architecture combining semantic retrieval, keyword retrieval, hybrid ranking, reranking, and language-model-based answer generation.
