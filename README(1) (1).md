# AI Research Paper Assistant

An AI-powered assistant for uploading research papers, asking questions, comparing papers, finding related publications, and checking references using **Retrieval-Augmented Generation (RAG)** and the **Model Context Protocol (MCP)**.

## Team Responsibilities

| Team member | Role | Main responsibility |
|---|---|---|
| Arjun | Backend owner | Python backend, API, tool loop, chat history, and LLM integration |
| Sudharsan | Frontend owner | React.js upload, chat, and source-view interface |
| Monika | RAG owner | PDF text extraction, embeddings, retrieval, reranking, and ChromaDB |
| Shirenitha | MCP owner | Scholarly search and reference-verification tools through FastMCP |

## Problem Statement

The application is designed to:
1. Accept uploaded research papers.
2. Extract text from PDF documents.
3. Create a searchable knowledge base.
4. Answer questions about uploaded papers.
5. Summarize research objectives.
6. Explain research methodologies.
7. Identify major findings.
8. Compare multiple research papers.
9. Retrieve related publications.
10. Verify whether references exist.

## Solution Overview

- **Upload and index:** Extract PDF text, split it into chunks, create embeddings, and store them in ChromaDB.
- **Ask and understand:** Retrieve relevant passages and use the LLM to answer, summarize, and explain with citations.
- **Compare:** Gather passages from each paper and compare them side by side.
- **Search and verify:** Use MCP tools to search arXiv, PubMed, and Semantic Scholar and verify references.

## System Architecture

1. **User Interface — React.js**
   - Uploads research papers in PDF format.
   - Accepts user questions.
   - Displays answers, verdicts, and sources.

2. **Application — Python backend + MCP client**
   - Lists available MCP tools at startup.
   - Ingests uploaded PDFs.
   - Maintains chat history.
   - Executes tool calls.
   - Compares papers using similarity, claims, and citations.

3. **LLM — reasoning and tool calling**
   - Receives the prompt and available tool schemas.
   - Chooses RAG, MCP, or both.
   - Requests tools and uses their results.
   - Produces the final answer. The tool-call cycle repeats until no further tool calls are needed.

4. **RAG Retriever**
   - Parses and chunks uploaded PDFs.
   - Uses keyword and semantic search, followed by reranking.
   - Exposes the `search_uploaded_papers` tool.

5. **MCP Server**
   - Provides scholarly search and reference-related tools.
   - Connects to external scholarly sources: arXiv, PubMed, and Semantic Scholar.

6. **Storage**
   - ChromaDB stores chunks, embeddings, and source metadata.

## MCP Tools Listed in the Design

- `search_arxiv`
- `search_pubmed`
- `search_semantic_scholar`
- `verify_reference`
- `get_paper_details`
- `find_related_papers`
- `get_citation_count`
- `search_by_author`
- `compare_paper_metadata`
- `get_paper_url`

## Technology Stack

| Component | Technology | Owner |
|---|---|---|
| Frontend | React.js | Sudharsan |
| Backend | Python, FastAPI | Arjun |
| LLM | LLM with tool calling | Arjun |
| RAG | PyMuPDF, Sentence Transformers | Monika |
| Vector database | ChromaDB | Monika |
| MCP | FastMCP | Shirenitha |

## High-Level Workflow

1. The user uploads a PDF or asks a question in the React.js interface.
2. The application sends the prompt and available tool schemas to the LLM.
3. The LLM requests the appropriate tool.
4. The RAG retriever searches uploaded papers, and/or the MCP server searches scholarly sources.
5. Tool results are returned to the application and LLM.
6. The LLM prepares the final answer.
7. The UI displays the answer, verdict, and sources.

## Note

This README describes the architecture and responsibilities shown in the project presentation. It does not claim that the application has been implemented or tested.
