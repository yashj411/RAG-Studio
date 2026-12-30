# RAG Studio: Enterprise Document Intelligence Platform

RAG Studio turns documents scattered across folders, cloud storage and email into a searchable knowledge base with an AI assistant that cites its sources.

> RAG Studio is a proprietary project. This page is a high-level description only. Source code, client information and internal details are not included.

**Contents:** [Overview](#overview) · [Technology Stack](#technology-stack) · [Key Capabilities](#key-capabilities) · [Architecture](#architecture)

## Overview

### The problem

Organisations keep much of their knowledge in shared folders, cloud storage and mailboxes. This makes it hard to use:

- Keyword search misses passages that use different wording.
- General AI assistants cannot see private documents, and often do not show where an answer came from.
- Connections between people, organisations and topics stay hidden across separate files.
- Building a Retrieval-Augmented Generation (RAG) pipeline takes specialist knowledge.

### What we built

We built a full-stack RAG platform that covers the whole process, from connecting a document source to asking questions about it.

A guided web interface lets users connect a source, choose files and follow the ingestion progress. The backend reads the documents, extracts metadata and relationships, and stores the content for semantic search. An AI agent then answers questions by searching the documents, the web, or both, and returns the sources it used.

The platform is at the pre-production stage.

## Technology Stack

| Layer | Technologies |
|---|---|
| **Frontend** | Next.js, React, TypeScript, Tailwind CSS, Zustand, D3 |
| **Backend** | Python, FastAPI, Pydantic |
| **AI and agents** | OpenAI models, OpenAI Agents SDK, Instructor, LiteLLM |
| **Embeddings and chunking** | OpenAI Embeddings, SPLADE through FastEmbed, Chonkie |
| **Databases** | Qdrant (vector), MongoDB (document), Neo4j (graph) |
| **Document processing** | pdf-inspector, AnyDoc |
| **Web search** | crw and SearXNG, both self-hosted |
| **Reports** | WeasyPrint, python-docx |
| **Security** | OAuth 2.0, Fernet encryption, DOMPurify |
| **Testing and tooling** | pytest, uv, ESLint |
| **Containers** | Docker, Docker Compose |

### Cloud services

| Service | Use |
|---|---|
| **Amazon S3** | Document source |
| **Microsoft Entra ID** | OAuth 2.0 sign-in and consent for connecting a mailbox |
| **Microsoft Graph API** | Reads Outlook messages and attachments |
| **OpenAI API** | Language models and embeddings |
| **Hugging Face Hub** | Catalogue of open embedding models |

## Key Capabilities

### 1. Multi-source document ingestion

Users can bring in documents from file folders, Amazon S3 and Outlook attachments. Every source uses a common connector interface, so all files go through the same pipeline. Supported formats include PDF, Word, PowerPoint, Excel, CSV and plain text.

Jobs run in the background while the interface shows live progress and logs. A content fingerprint identifies files that were already processed, even if they were renamed, before any AI model is called.

**Tools:** FastAPI, Boto3, Microsoft Graph API, pdf-inspector, AnyDoc, MongoDB

### 2. Page-aware semantic search

Documents are split along natural text boundaries within each page. Each chunk keeps its document name and page number, so a result can be traced to its source. Search finds passages by meaning and can be limited to selected documents.

Sparse vectors are also stored for each chunk as groundwork for hybrid search. Queries currently use dense vectors.

**Tools:** Chonkie, OpenAI Embeddings, SPLADE, Qdrant

### 3. AI assistant with cited answers

An AI agent decides whether a question needs internal documents, web results or a direct answer. Citations are taken from the actual search results, not from text written by the model. Conversations are saved so users can return to them.

The application controls which tools and documents the agent can use, so these limits do not depend on prompt instructions.

**Tools:** OpenAI Agents SDK, OpenAI models, Qdrant, MongoDB

### 4. Deep research

For complex questions, the agent can run several document and web searches before writing a combined answer. A fixed search limit controls cost and response time. When it is reached, the agent answers from the information already collected.

**Tools:** OpenAI Agents SDK, crw, SearXNG

### 5. Knowledge graph

A language model identifies entities, such as people, organisations and concepts, and the relationships between them. The output is checked against a defined structure before it is stored. Users can explore the result in an interactive graph with filters, zoom and drag.

**Tools:** Instructor, LiteLLM, Pydantic, Neo4j, D3

### 6. Secure Outlook integration

Users connect their own mailbox through Microsoft's sign-in and consent process. Access tokens are encrypted when stored and refreshed automatically before they expire.

**Tools:** Microsoft Entra ID, Microsoft Graph API, OAuth 2.0, Fernet

### 7. Guided setup

A step-by-step interface covers source connection, file selection and processing options. Progress is saved automatically, so users can continue after a page refresh or an external sign-in.

**Tools:** Next.js, React, Zustand, MongoDB

### 8. Summaries and report export

Long documents are summarised in sections, which are then combined into one summary. Chats, summaries and research results can be exported as PDF or Word files. These features are currently available through the API.

**Tools:** OpenAI models, WeasyPrint, python-docx

## Architecture

RAG Studio has a web client and a modular backend service, supported by three databases. Each database has one main job:

- **Qdrant** finds relevant passages by meaning.
- **MongoDB** stores documents' details, job progress and conversations.
- **Neo4j** stores entities and their relationships.

### High-level diagram

```mermaid
flowchart TB
    USER([User])

    subgraph CLIENT["Web client: Next.js and React"]
        WIZ[Guided setup]
        CHATUI[AI chat]
        GRAPHUI[Graph explorer]
    end

    subgraph SOURCES["Document sources"]
        FILES[File folders]
        S3[Amazon S3]
        MAIL[Outlook through Microsoft Graph]
    end

    subgraph BACKEND["Backend: Python and FastAPI"]
        API[REST API]
        subgraph INGEST["Ingestion pipeline"]
            PARSE[Parse and deduplicate] --> EXTRACT[Extract metadata and graph]
            EXTRACT --> CHUNK[Chunk by page] --> EMBED[Create embeddings]
        end
        AGENT[AI agent]
        DOCTOOL[Document search]
        WEBTOOL[Web search]
        AGENT --> DOCTOOL
        AGENT --> WEBTOOL
    end

    subgraph DATA["Data stores"]
        MONGO[(MongoDB)]
        QDRANT[(Qdrant)]
        NEO4J[(Neo4j)]
    end

    OPENAI[OpenAI API]
    SEARCH[crw and SearXNG]

    USER --> WIZ & CHATUI & GRAPHUI
    WIZ & CHATUI & GRAPHUI --> API
    API -->|start job| PARSE
    API -->|question| AGENT
    API -->|graph data| NEO4J
    FILES & S3 & MAIL --> PARSE
    EXTRACT --> NEO4J
    EXTRACT -.-> OPENAI
    CHUNK --> MONGO
    EMBED --> QDRANT
    EMBED -.-> OPENAI
    AGENT -.-> OPENAI
    AGENT -->|save conversation| MONGO
    DOCTOOL --> QDRANT
    WEBTOOL --> SEARCH
```

*Simplified view. Dotted lines show calls to AI models.*

### How it works

**Adding documents**

1. The user connects a source and selects files.
2. The API starts a background job and returns immediately.
3. The pipeline reads each file and skips content that was already processed.
4. A language model extracts metadata, entities and relationships.
5. The text is split into page-aware chunks and converted into embeddings.
6. The results are stored in MongoDB, Qdrant and Neo4j.

**Answering a question**

1. The agent receives the question, recent messages and any selected documents.
2. It searches the documents, and the web if the user has enabled it.
3. It can search again if more information is needed.
4. The answer is returned with its sources and saved to the conversation.
