<div align="center">
  <h1>✨ DocuMind AI: Frontend App</h1>
  <p><em>The premium React user interface for the DocuMind Enterprise RAG Platform.</em></p>
</div>

---

## 📖 Table of Contents
- [Overview](#-overview)
- [Key Features](#-key-features)
- [Tech Stack](#️-tech-stack)
- [Prerequisites](#-prerequisites)
- [How to Run Locally](#️-how-to-run-locally)
- [Architecture & RAG Pipeline Context](#️-architecture--rag-pipeline-context)

---

## 🌟 Overview

This is the frontend component of **DocuMind**, a top-tier **Retrieval-Augmented Generation (RAG)** application built to allow seamless, intelligent chatting with uploaded enterprise documents. Designed with a stunning, glassmorphism-inspired React frontend, it demonstrates industry-level Machine Learning and Software Engineering practices when paired with its FastAPI backend.

## 🚀 Key Features

*   **🧠 Stateless Chat Memory:** The React frontend maps and securely transmits conversational state context dynamically to the FastAPI backend, ensuring the LLM never loses track of the conversation without relying on heavy backend session storage.
*   **📑 Verifiable Source Citations:** The UI renders precise glowing **Source Badges** for every single answer retrieved from the knowledge base, ensuring transparency and eliminating LLM hallucinations.
*   **🗂️ Dynamic Document Management:** Exposed REST endpoints allow the frontend to seamlessly query underlying vector metadata. Users can view active enterprise documents and selectively delete PDFs directly from the vector store via the UI.
*   **💎 Visual Excellence:** A highly-polished "Electric Cyan" dark theme featuring native CSS glassmorphism, pulse animations, responsive typography, and `react-markdown` support for beautiful AI responses (code blocks, bullet points, headers).

## 🛠️ Tech Stack

**Frontend Layer:**
*   Vite + React (JavaScript)
*   Vanilla CSS (CSS Custom Properties, Glassmorphism, CSS Animations)
*   `lucide-react` (SVG Icons)
*   `react-markdown` (Rich Text Parsing)

*(For backend stack details like FastAPI, ChromaDB, and Groq API, please refer to the main repository README.)*

---

## 📋 Prerequisites

Before running the frontend, ensure you have:
* **Node.js:** v18.0.0 or higher installed.
* **Backend Running:** The FastAPI backend must be running on `http://localhost:8000` to process document uploads and chat queries.

---

## ⚙️ How to Run Locally

1. Open a terminal window and navigate to the frontend directory:
   ```bash
   cd DocuMind-Frontend
   ```
2. Install the required Node dependencies:
   ```bash
   npm install
   ```
3. Start the Vite Development Server:
   ```bash
   npm run dev
   ```
*The stunning UI will boot up and run on `http://localhost:5173`. Open this URL in your browser to begin chatting!*

---

## 🏗️ Architecture & RAG Pipeline Context

While this repository folder focuses on the frontend, it's tightly integrated with the backend pipeline:
1. **Ingestion (`/documents/upload`):** The frontend sends PDF files to the backend for chunking and ChromaDB vectorization.
2. **Retrieval & Generation (`/ai/chat`):** The React frontend sends the user's prompt alongside the entire chat history. The backend queries ChromaDB, builds the prompt with context, and queries the LLM.
3. **Response:** The generated answer and source citations are returned to the React App, mapping seamlessly to the floating Chat UI.

---

<div align="center">
  <p>Built with ❤️ by <b>Satyanarayana Sidda</b>. Designed for performance and elegance.</p>
</div>
