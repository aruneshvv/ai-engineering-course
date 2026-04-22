# Week 04: Embeddings + Vector Storage

> **Phase 1 — Make an LLM Do Something Useful**
> Track 2: RAG & Retrieval

---

## Goal

Understand embeddings — the foundation of retrieval. Learn to embed documents, store them in a vector database, and search by meaning instead of keywords.

---

## Study

### OpenAI Cookbook — Embeddings & RAG sections

**[openai/openai-cookbook](https://github.com/openai/openai-cookbook)** (~60K stars, updated 2026)

Search for "RAG" and "embeddings" specifically:
- The embedding guide — what embeddings are, how to generate them
- RAG examples — the pattern you'll build in weeks 5–8
- Save the assistants and function calling sections for Track 3 (Week 9+)

### Key concepts

- What an embedding actually represents (semantic meaning as a vector)
- Cosine similarity vs dot product — when each matters
- Embedding models: OpenAI's text-embedding-3, Cohere's embed-v3, open-source alternatives
- Vector databases: why you can't just use Postgres for this (yet)

### Vector database setup

Pick one and set it up:
- **[Pinecone](https://www.pinecone.io/)** — Managed, easiest to start with
- **[Qdrant](https://qdrant.tech/)** — Open-source, can self-host
- **[ChromaDB](https://www.trychroma.com/)** — Lightweight, good for prototyping

---

## Build

An embedding pipeline that:
1. Takes 10 real documents you care about (not tutorial datasets)
2. Chunks them into meaningful segments
3. Generates embeddings for each chunk
4. Stores them in a vector database
5. Supports semantic search — query by meaning, get relevant chunks

Test queries:
- A question whose answer is in one document
- A question whose answer spans two documents
- A question with no answer in the corpus (should return low-similarity results)

---

## Checkpoint

- [ ] You can explain what an embedding represents and why cosine similarity works
- [ ] You have 10 real documents embedded and stored in a vector DB
- [ ] Semantic search returns relevant chunks for in-domain queries
- [ ] Out-of-domain queries return visibly lower similarity scores

---

## Resources

| Resource | Stars | What to Extract |
|----------|-------|----------------|
| [openai/openai-cookbook](https://github.com/openai/openai-cookbook) | ~60K | Embeddings guide, RAG sections |
| [Pinecone](https://www.pinecone.io/) | N/A | Managed vector DB |
| [Qdrant](https://qdrant.tech/) | N/A | Open-source vector DB |

---

*Credit: "How To Break Into AI Engineering (2026 Edition)" by [The AI Engineer](https://theaiengineer.substack.com)*
