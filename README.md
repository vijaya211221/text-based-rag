# Text-Based RAG Assistant

## Project Overview
This project is a beginner-friendly Retrieval-Augmented Generation (RAG) application built using Python and Google's Gemini API.

It retrieves relevant information from a collection of company policy documents and uses Gemini to generate answers based on the retrieved context.

## Features
- Text-based document knowledge base
- Text chunking
- Semantic search using embeddings
- Similarity-based document retrieval
- AI-powered answer generation using Gemini
- Relevance checking before answering

## Technologies Used
- Python
- Google Gemini API
- Gemini Embedding Model
- NumPy
- Google Colab

## How It Works
1. Store policy information as text.
2. Divide the information into smaller chunks.
3. Generate embeddings for each chunk.
4. Convert the user's question into an embedding.
5. Retrieve the most relevant chunks using cosine similarity.
6. Pass the retrieved context to Gemini.
7. Generate an answer based on the available information.

## Project Status
Initial prototype completed. Further improvements and testing are planned.

## Learning Goals
This project demonstrates the fundamentals of Retrieval-Augmented Generation, embeddings, semantic search, and LLM-based question answering.
