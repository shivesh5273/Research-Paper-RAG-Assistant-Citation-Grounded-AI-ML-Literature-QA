# Research Paper RAG Assistant — Citation-Grounded AI/ML Literature QA

## Project Status

MVP in development.

This project is being built as part of a research-oriented AI/ML portfolio focused on Retrieval-Augmented Generation, scientific literature understanding, citation-grounded question answering, and evaluation of retrieval reliability.

## Project Overview

The Research Paper RAG Assistant is a Retrieval-Augmented Generation system designed to help users ask questions over AI/ML research papers.

Instead of relying only on a language model's internal knowledge, the system retrieves relevant sections from uploaded research papers and uses those retrieved passages as evidence for answer generation.

The goal is to build a source-grounded assistant that can answer technical questions about machine learning papers while showing the retrieved context used to support each answer.

## Problem Statement

AI/ML research papers are often long, technical, and difficult to review quickly. Researchers, students, and engineers may need to extract key information such as:

- Main contribution
- Model architecture
- Dataset used
- Evaluation metrics
- Experimental setup
- Limitations
- Future work
- Comparison with previous methods

A basic chatbot may hallucinate or give unsupported answers. This project uses RAG to reduce that risk by retrieving relevant text from the source papers before generating an answer.

## Objectives

The main objectives of this project are:

1. Build an end-to-end RAG pipeline for AI/ML research papers.
2. Extract text from PDF research papers.
3. Split extracted text into meaningful chunks.
4. Generate embeddings for each chunk.
5. Store embeddings in a vector database.
6. Retrieve relevant chunks for a user question.
7. Generate answers using only retrieved context.
8. Display source snippets or citations.
9. Evaluate retrieval quality and failure cases.
10. Document the system clearly for GitHub and portfolio use.

## Key Features

- PDF ingestion
- Text extraction from research papers
- Chunking with metadata preservation
- Transformer-based embeddings
- FAISS or Chroma vector search
- Top-k semantic retrieval
- LLM-based answer generation
- Citation/source snippet display
- Retrieval evaluation
- Hallucination and failure-case analysis
- Streamlit interface planned

## Example Questions

The system should be able to answer questions such as:

- What problem does this paper solve?
- What is the main contribution of the paper?
- What model architecture is used?
- What dataset was used?
- What evaluation metrics were reported?
- What are the limitations of the paper?
- What future work did the authors suggest?
- How does this method compare with previous work?
- What are the key technical takeaways?

## Planned Tech Stack

- Python
- PyCharm
- Jupyter Notebook
- PyMuPDF
- SentenceTransformers
- FAISS or ChromaDB
- NumPy
- pandas
- scikit-learn
- OpenAI API or local LLM
- Streamlit
- Git and GitHub

## Project Structure

text research-paper-rag-assistant/ │ ├── README.md ├── requirements.txt ├── app.py │ ├── notebooks/ │   └── 01_rag_experiments.ipynb │ ├── src/ │   ├── __init__.py │   ├── ingest.py │   ├── chunking.py │   ├── embeddings.py │   ├── retriever.py │   ├── generator.py │   └── evaluation.py │ ├── data/ │   └── sample_papers/ │ ├── reports/ │   └── technical_report.md │ └── screenshots/ 

## RAG Pipeline

The project follows this pipeline:

text Research PDFs     ↓ PDF Text Extraction     ↓ Text Cleaning     ↓ Chunking     ↓ Embedding Generation     ↓ Vector Database Storage     ↓ User Question     ↓ Semantic Retrieval     ↓ LLM Answer Generation     ↓ Citation-Grounded Answer 

## Implementation Plan

### Phase 1: Setup

- Create PyCharm project
- Create virtual environment
- Install required packages
- Create folder structure
- Add sample AI/ML research papers

### Phase 2: PDF Ingestion

- Load PDFs from data/sample_papers/
- Extract text page by page
- Store text with metadata:
  - file name
  - page number
  - chunk ID

### Phase 3: Chunking

- Split extracted text into smaller chunks
- Add overlap between chunks
- Preserve metadata for each chunk

### Phase 4: Embeddings

- Use SentenceTransformers to create embeddings
- Convert each chunk into a numerical vector
- Store embeddings with metadata

### Phase 5: Vector Search

- Use FAISS or ChromaDB for vector storage
- Convert user questions into embeddings
- Retrieve top-k relevant chunks

### Phase 6: Answer Generation

- Pass retrieved chunks to an LLM
- Generate an answer grounded in retrieved context
- Display supporting source snippets

### Phase 7: Evaluation

- Create test questions
- Check whether retrieved chunks contain the correct evidence
- Calculate Recall@K
- Track unsupported or hallucinated answers
- Document failure cases

### Phase 8: Interface

- Build a simple Streamlit app
- Allow users to upload papers
- Allow users to ask questions
- Display answer and sources

## Evaluation Plan

The project will evaluate:

- Whether the retriever returns relevant chunks
- Whether the generated answer is supported by retrieved text
- Whether citations match the answer
- Whether chunking strategy affects retrieval quality
- Whether the system fails on broad or ambiguous questions

Planned evaluation metrics:

- Recall@K
- Mean Reciprocal Rank
- Semantic similarity
- Manual source-grounding checks
- Hallucination/error analysis

## Current Development Status

- [ ] Project setup
- [ ] Package installation
- [ ] PDF loading
- [ ] Text extraction
- [ ] Chunking
- [ ] Embedding generation
- [ ] Vector search
- [ ] Question-answering
- [ ] Source citation display
- [ ] Evaluation
- [ ] Streamlit app
- [ ] GitHub documentation
- [ ] LinkedIn project post

## Future Improvements

- Hybrid search using keyword + semantic retrieval
- Cross-encoder reranking
- Better metadata filtering
- Multi-paper comparison
- Section-aware chunking
- Experiment tracking
- Local LLM support
- Advanced hallucination detection
- Research-style technical report

## Portfolio Purpose

This project is part of a broader AI/ML research-oriented portfolio. It is designed to demonstrate practical understanding of modern RAG systems, embeddings, vector search, LLM-based QA, source-grounded generation, and evaluation of retrieval reliability.

## Disclaimer

This project is for educational and portfolio purposes. It is not a production research tool and should not be used as a substitute for carefully reading the original papers.
