# Week 11 — Day 4: RAG Lab

## Goal
Build an **end-to-end Retrieval-Augmented Generation (RAG)** pipeline (offline):
- chunk a knowledge base
- embed chunks
- retrieve top-k
- pack context under a strict budget
- generate an answer with a deterministic mock model
- evaluate retrieval + groundedness

## Outcome
By the end you will be able to:
- Implement an end-to-end RAG loop
- Separate retrieval quality from generation quality
- Implement evaluation: Recall@k (retrieval) + groundedness/citation checks (generation)
- Perform error analysis and propose improvements (chunking, scoring, filtering)

## How to Start
Open:
- `raglab_student_lab.ipynb`

Run top-to-bottom.

## Lab Rules
- Offline-only.
- Deterministic RNG.
- No hardcoded outputs.

## Out of Scope
- Real LLM APIs
- FAISS / ANN indexing (covered Day 2)

## Dataset + Why
A small synthetic knowledge base with timestamps and a prompt-injection entry.
This forces you to handle:
- overlapping facts
- freshness vs relevance
- untrusted text

---

## Sections / Tasks

### 0 — Data + chunking
- Chunk docs with overlap
- Track `chunk_id`, `doc_id`, timestamp

### 1 — Embeddings + retrieval
- TF-IDF chunk embeddings + cosine similarity
- Freshness-aware scoring

### 2 — Context assembly
- Pack top chunks under a budget
- Preserve citations

### 3 — Generation
- Deterministic mock generator
- Produce answer + citations

### 4 — Evaluation + error analysis
- Retrieval: Recall@k against gold chunk prefixes
- Generation: groundedness (citations match gold)
- Analyze at least 2 failures

---

## Checkpoint Questions
1. Why can a system have high Recall@k but still generate wrong answers?
2. How does context-budget packing change optimal chunk sizes?
3. How would you defend against prompt injection in retrieved context?

## Submission Expectations
- Completed notebook
- Reported Recall@k and groundedness rate
- 2+ concrete improvements with evidence

## Stretch Problems
- Add a simple reranker (BM25-like) over candidates
- Add a filter for untrusted chunks
- Add query rewriting (rule-based)
