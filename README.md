# Langchain-rag-studio
A browser-native Retrieval-Augmented Generation (RAG) workbench with live PDF/DOCX preview, recursive text chunking, TF-IDF cosine similarity retrieval diagnostics, and grounded LLM synthesis.etrieval-augmented-generation langchain nlp vector-search tf-idf gemini-api information-retrieval pdf-parser generative-ai
RAG Document Workbench

A clean, developer-oriented Retrieval-Augmented Generation (RAG) workbench built for inspecting document chunking, vector retrieval scoring, and grounded question answering directly in the browser—with optional Google Gemini API integration and zero backend dependencies.

Key Features

Multi-Format Document Ingestion & Live Preview: Upload .pdf, .docx, .txt, or .md files with built-in visual rendering powered by PDF.js and Mammoth.js.

Interactive Text Splitting: Real-time control over chunk_size, chunk_overlap, and top_k retrieval parameters using a recursive character splitting strategy.

Hybrid Vector Retrieval Engine: Client-side tokenization, stemming, TF-IDF weighting, and cosine similarity scoring with live index telemetry (total_chunks, total_words, vocab_terms).

Retrieval Inspector: Visualizes cosine similarity score distributions across all indexed document chunks for every query.

Dual Synthesis Modes:

Grounded LLM Mode (Optional): Connects to gemini-2.5-flash via user-supplied API key for conversational multi-language synthesis with inline [Chunk #ID] citations.

Zero-API Local Mode: Instant extractive sentence ranking and targeted entity extraction that works completely offline without API keys.

Architecture Overview

Document (.pdf / .docx / .txt / .md)
       │
       ▼
Text Extraction (PDF.js / Mammoth.js)
       │
       ▼
Recursive Character Splitter (Configurable size & overlap)
       │
       ▼
TF-IDF + Stemmed Vector Index (In-Memory)
       │
       ├──► Cosine Similarity Retriever (Top-K Chunks + Score Distribution)
       │
       ▼
Grounded Answer Synthesis (Gemini 2.5 Flash API or Local Extractive Ranker)


Quick Start

Option 1: Run Locally

Clone the repository:

git clone https://github.com/<your-username>/rag-document-workbench.git
cd rag-document-workbench


Open index.html directly in any modern browser (Chrome, Edge, Firefox) or serve it locally:

npx serve .


Option 2: Deploy to Vercel / GitHub Pages

Because the application runs entirely client-side as a single self-contained file (index.html), it deploys with zero build configuration:

Vercel: Import the GitHub repository into Vercel and click Deploy.

GitHub Pages: Go to Settings → Pages, select the main branch (/root), and save.

Usage

Upload a Document: Use the left sidebar to upload a PDF, Word document, or text file (or explore the pre-loaded Attention Is All You Need architecture notes).

Tune Splitter & Retriever: Adjust chunk_size, chunk_overlap, and top_k sliders and inspect the resulting segments in the Chunk Explorer tab.

Optional API Key: Paste a free Google AI Studio GEMINI_API_KEY in the sidebar for full generative Q&A, or leave it blank to run in local extractive mode.

Query & Inspect: Ask questions in the Query & Synthesis Console, expand retrieved source chunks, and check similarity distributions in the Retrieval Inspector.

Tech Stack

Frontend & UI: HTML5, Tailwind CSS, Vanilla JavaScript (ES6+)

Document Parsing: PDF.js (pdfjs-dist), Mammoth.js

Retrieval & NLP: Custom Recursive Text Splitter, Porter-style Stemmer, TF-IDF Vectorizer, Cosine Similarity

LLM Integration: Google Gemini REST API (gemini-2.5-flash)
here is live link
https://langchian-flow-govind.vercel.app/

License

MIT License — feel free to use, modify, and build upon this project.

