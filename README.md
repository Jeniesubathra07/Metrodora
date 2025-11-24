# 🧠 Metrodora - Your AI Medical Tutor

Metrodora is an advanced learning platform designed specifically for medical students. It leverages a Retrieval-Augmented Generation (RAG) architecture to provide accurate, context-aware, and source-backed answers to complex medical questions. The project is named in honor of **Metrodora**, a pioneering Greek physician and author of the oldest surviving medical text by a woman.

## 🎯 The Problem

Medical education involves mastering an immense and ever-growing body of knowledge. Students often struggle to find quick, reliable answers to their questions, leading to inefficient study sessions and knowledge gaps.

## ✨ The Solution

Metrodora acts as a personalized AI study companion, channeling the wisdom of foundational medical texts to provide clear, concise answers. Instead of relying on a static knowledge base, it dynamically retrieves relevant information from a trusted corpus of medical literature and generates reliable explanations.

## 🔧 How It Works

1.  **Ingestion:** Medical documents (textbooks, research papers, clinical guidelines) are processed and indexed in a vector database.
2.  **Retrieval:** When a student asks a question, the system retrieves the most relevant text chunks from the database.
3.  **Augmentation & Generation:** The retrieved context is passed to a Large Language Model (LLM) along with the original question, instructing it to generate an answer based *only* on the provided sources.

## 🚀 Key Features

-   **🔎 Interactive Q&A:** Ask questions in natural language and get instant, detailed explanations.
-   **📚 Source-Backed Answers:** Every answer is accompanied by citations to the source material, ensuring trustworthiness and enabling further reading.
-   **📖 Foundational Knowledge:** Focuses on established medical principles and evidence-based practices.
-   **⚡ Real-time Information:** Easily update the knowledge base with the latest clinical guidelines and research papers.

## 🛠️ Tech Stack

-   **Backend:** Python, FastAPI
-   **LLM:** OpenAI GPT-4 / Anthropic Claude
-   **Vector Database:** Pinecone / ChromaDB
-   **Frontend:** React / Streamlit
-   **Orchestration:** LangChain / LlamaIndex

## 🤝 Contributing

We are passionate about revolutionizing medical education, building on the legacy of pioneers like Metrodora. Contributions, issues, and feature requests are welcome!
