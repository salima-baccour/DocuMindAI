# 🤖 DocuMindAI – AI Document Chatbot

DocuMindAI is an AI-powered document chatbot that allows users to upload PDF files and ask questions based on their content.

---

## 🚀 Overview

This project demonstrates a Retrieval-Augmented Generation (RAG) workflow for document question answering.

The system processes PDF files, extracts meaningful text chunks, stores them in a vector database, and retrieves relevant context to generate accurate answers.

---

## ⚙️ Tech Stack

- Python
- FastAPI
- Streamlit
- LangChain
- ChromaDB
- Hugging Face Embeddings
- Groq / Gemini LLM APIs
- PyPDF

---

## ✨ Features

- Upload PDF documents
- Ask questions about uploaded files
- AI-powered answers using RAG
- Vector search with ChromaDB
- Streamlit user interface
- FastAPI backend
- Multi-LLM support
- Downloadable chat history

---

## 🏗️ Project Structure

```bash
DocuMindAI/
├── client/      # Streamlit frontend
├── server/      # FastAPI backend
├── assets/      # Images and demo assets
└── README.md