# 🤖 Enterprise RAG Document Assistant

An AI-powered enterprise document Q&A system built with **Dify AI**, featuring a complete RAG (Retrieval-Augmented Generation) pipeline for intelligent knowledge base retrieval and response generation.

## Architecture

```
┌─────────┐    ┌──────────────────────┐    ┌──────────────────┐    ┌──────────┐
│  START   │───▶│ KNOWLEDGE RETRIEVAL  │───▶│   LLM RESPONSE   │───▶│  ANSWER  │
│ (Query)  │    │ (Semantic Search)    │    │ (Gemini/DeepSeek) │    │ (Output) │
└─────────┘    └──────────────────────┘    └──────────────────┘    └──────────┘
                        │                           │
                  Vector Similarity          Prompt Engineering
                  Score Threshold            Context Grounding
                  Multi-source KB            Source Citations
```

## Features

- **Semantic Knowledge Retrieval** — Documents are indexed and retrieved using vector similarity search with configurable score thresholds
- **Multi-Source Knowledge Base** — Support for multiple document collections across different domains
- **LLM-Powered Responses** — Generates accurate, context-grounded answers using state-of-the-art language models
- **Source Citations** — Every answer includes references to the source documents, ensuring transparency and traceability
- **Custom Prompt Engineering** — Optimized system prompts ensure answers are structured, actionable, and grounded in retrieved context
- **Multi-Model Support** — Compatible with Gemini, DeepSeek, OpenAI, and any OpenAI-compatible API (including self-hosted vLLM)

## Tech Stack

| Component | Technology |
|-----------|-----------|
| Workflow Engine | [Dify AI](https://dify.ai) (Advanced Chat Mode) |
| LLM | Gemini 2.5 Flash / DeepSeek / OpenAI-compatible |
| Retrieval | Vector similarity search with reranking |
| Knowledge Base | PDF, DOCX, TXT, Markdown document support |
| Deployment | Docker / Dify Cloud |

## Quick Start

### 1. Import the Workflow

1. Go to [cloud.dify.ai](https://cloud.dify.ai) and sign in
2. Click **"Create from DSL"** or **"Import DSL File"**
3. Upload `dify_rag_workflow.yml`

### 2. Configure the Model

1. Go to **Settings → Model Provider**
2. Add your preferred model:
   - **Gemini**: Add Google API key
   - **DeepSeek**: Add as OpenAI-compatible with base URL `https://api.deepseek.com/v1`
   - **vLLM (self-hosted)**: Add as OpenAI-compatible with your vLLM server URL

### 3. Create a Knowledge Base

1. Navigate to **Knowledge** in the top menu
2. Create a new knowledge base and upload your documents
3. Return to the workflow and link the knowledge base to the **Knowledge Retrieval** node

### 4. Test

Click **Preview** and start asking questions about your documents!

## Use Cases

- 📋 **Enterprise Document Q&A** — Query internal policies, procedures, and guidelines
- 🔍 **Technical Documentation Search** — Find answers across API docs, READMEs, and wikis
- 📊 **Research Assistant** — Search through papers, reports, and datasets
- 🏢 **HR & Compliance** — Answer employee questions about company policies

## vLLM Integration

This workflow can be seamlessly connected to a self-hosted vLLM instance for full data privacy:

```
vLLM (GPU Server) → OpenAI-compatible API → Dify LLM Node
```

Benefits:
- ✅ Full data privacy — no data leaves your infrastructure
- ✅ Lower cost — no per-token API fees
- ✅ Custom models — serve your own fine-tuned models
- ✅ High throughput — vLLM's PagedAttention handles concurrent requests efficiently

## Project Structure

```
.
├── README.md                  # This file
├── dify_rag_workflow.yml      # Dify DSL workflow file (import directly)
└── docs/                      # Additional documentation
```

## License

MIT License

## Author

**Lambert Cheng** — Full-stack AI Engineer | CISP Certified

- AI workflow development (Dify, n8n, LangChain)
- LLM deployment & fine-tuning (vLLM, Unsloth)
- Enterprise system integration
- 7 AI patents granted (CNIPA, 2025)
