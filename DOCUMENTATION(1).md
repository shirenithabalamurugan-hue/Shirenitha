# AI Research Paper Assistant — Project Documentation

## 1. Introduction

The AI Research Paper Assistant is designed to help users work with research papers. It combines Retrieval-Augmented Generation (RAG), a Large Language Model (LLM), and the Model Context Protocol (MCP).

The proposed application supports uploaded-paper question answering, summarization, paper comparison, scholarly search, and reference verification.

## 2. Objectives

The application is intended to:
- Accept research papers in PDF format.
- Extract and index PDF content.
- Build a searchable knowledge base.
- Answer questions using uploaded papers.
- Summarize research objectives.
- Explain research methodologies.
- Identify major findings.
- Compare multiple research papers.
- Find related publications.
- Check whether references exist.

## 3. Architecture and Components

### 3.1 User Interface Layer

**Technology:** React.js  
**Owner:** Sudharsan

Responsibilities:
- Allow users to upload PDF research papers.
- Provide an interface for asking questions.
- Display answers, verdicts, and sources.

### 3.2 Application Layer

**Technology:** Python backend and MCP client  
**Owner:** Arjun

Responsibilities:
- List available MCP tools during startup.
- Process uploaded PDFs for ingestion.
- Maintain chat history.
- Execute tool calls.
- Coordinate the tool-calling workflow.
- Compare papers based on similarity, claims, and citations.

### 3.3 LLM Layer

**Technology:** LLM with tool-calling capability  
**Owner:** Arjun

Responsibilities:
- Receive the user prompt and tool schemas.
- Decide whether to use RAG, MCP, or both.
- Request the required tools.
- Use returned tool results to prepare the final answer.

The design describes a repeated tool-call cycle: the LLM requests a tool, receives its result, and continues until no more tool calls are required.

### 3.4 RAG Retriever Layer

**Technologies:** PyMuPDF and Sentence Transformers  
**Vector database:** ChromaDB  
**Owner:** Monika

Responsibilities:
- Parse text from uploaded PDF files.
- Split extracted text into chunks.
- Generate embeddings.
- Store chunks, embeddings, and source metadata in ChromaDB.
- Search using keywords and semantic meaning.
- Rerank retrieved passages.
- Provide the `search_uploaded_papers` tool.

The RAG flow helps the LLM answer questions using relevant passages from the user's uploaded papers.

### 3.5 MCP Server Layer

**Technology:** FastMCP  
**Owner:** Shirenitha

Responsibilities:
- Expose scholarly search and reference-related tools.
- Connect with arXiv, PubMed, and Semantic Scholar through the tools described in the design.
- Return matching publication information and reference-verification results to the application.

#### MCP tools listed in the presentation

| Tool | Purpose indicated by its name |
|---|---|
| `search_arxiv` | Search publications on arXiv |
| `search_pubmed` | Search publications on PubMed |
| `search_semantic_scholar` | Search Semantic Scholar |
| `verify_reference` | Check a reference |
| `get_paper_details` | Retrieve paper details |
| `find_related_papers` | Find related papers |
| `get_citation_count` | Retrieve citation count |
| `search_by_author` | Search using an author name |
| `compare_paper_metadata` | Compare paper metadata |
| `get_paper_url` | Retrieve a paper URL |

### 3.6 Storage Layer

**Technology:** ChromaDB  
**Owner:** Monika

ChromaDB stores:
- Text chunks extracted from papers.
- Embeddings for those chunks.
- Source metadata.

It supports similarity search for retrieving relevant passages.

## 4. End-to-End Workflow

1. The user uploads a research-paper PDF or submits a question through the React.js UI.
2. The Python application receives the request.
3. The application provides the prompt and available tool schemas to the LLM.
4. The LLM decides which tool is required:
   - RAG search for content in uploaded papers.
   - MCP search or reference tools for external scholarly information.
   - Both, when the task requires both sources.
5. The selected tool is called by the application.
6. The tool returns passages or scholarly search results.
7. The LLM uses the returned results to prepare an answer.
8. The application returns the final answer, verdict, and sources to the UI.

The tool-request and result cycle repeats if the LLM requests additional tools.

## 5. Technology Stack and Ownership

| Area | Technology | Owner |
|---|---|---|
| Frontend | React.js | Sudharsan |
| Backend | Python, FastAPI | Arjun |
| LLM | LLM with tool calling | Arjun |
| RAG | PyMuPDF, Sentence Transformers | Monika |
| Vector database | ChromaDB | Monika |
| MCP | FastMCP | Shirenitha |

## 6. Role Responsibilities

### Monika — RAG Owner
- Work on PDF text extraction and parsing.
- Split PDF text into chunks.
- Generate embeddings using Sentence Transformers.
- Store chunks, embeddings, and metadata in ChromaDB.
- Support keyword and semantic retrieval and reranking.
- Provide the uploaded-paper search capability.

### Shirenitha — MCP Owner
- Work on the FastMCP server.
- Expose the scholarly search and reference-related tools listed in the architecture.
- Connect the tools to arXiv, PubMed, and Semantic Scholar as described in the design.
- Make tool results available to the application through MCP.

## 7. RAG and MCP — Difference

| RAG | MCP |
|---|---|
| Retrieves relevant content from uploaded and indexed papers. | Provides a standard way for the application/LLM to access external tools. |
| Uses chunks, embeddings, search, and reranking. | Exposes tools such as scholarly search and reference verification. |
| Uses ChromaDB in this design. | Uses FastMCP in this design. |

## 8. Expected Application Capabilities

Based on the presentation, the application is intended to answer questions about uploaded papers, summarize and explain paper content, compare papers, retrieve related publications, and verify references.

## 9. Scope and Documentation Note

This document is based on the supplied project presentation, *AI Research Paper Assistant*. Detailed API endpoints, tool input/output schemas, installation commands, environment variables, deployment instructions, and test results are not specified in the presentation and should be added by the implementation team when available.
