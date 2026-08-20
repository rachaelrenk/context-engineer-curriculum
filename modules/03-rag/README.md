# Lab 3: Build a Documentation RAG System

## Objective

Build a working, minimal RAG pipeline over a real documentation corpus (your own docs, or a public docs set if you don't have one handy), and get hands-on with the tradeoffs — chunking, retrieval quality, and grounded citations — rather than just reading about them.

## Instructions

1. **Pick a corpus.** A folder of markdown docs, a wiki export, or a public docs site you have permission to use. 20–100 pages is plenty to start.
2. **Chunk it.** Implement at least one chunking strategy (fixed-size, or better, structure-aware — e.g. by heading). Note your chunk size and overlap choices.
3. **Embed and store.** Generate embeddings for your chunks and store them in a vector database (Chroma, Pinecone, pgvector, or similar — pick based on the Landscape section's tradeoffs).
4. **Retrieve.** Implement semantic search over the corpus. Try a handful of real queries a user might actually ask.
5. **Generate grounded answers.** Feed retrieved chunks into an LLM call and require it to cite which chunk(s) it used.
6. **Break it on purpose.** Try a query you know isn't well covered by the corpus. Observe what the system does — does it hallucinate, admit it doesn't know, or retrieve something irrelevant and run with it?

## Deliverables

- Working code for the pipeline (ingestion → chunking → embedding → retrieval → generation)
- A short `results.md` with 5+ example queries, their retrieved chunks, and the generated (cited) answers
- Notes on the failure case from step 6

## Reflection Questions

- Where did your chunking strategy help or hurt retrieval quality?
- Did reranking (if you tried it) meaningfully change which chunks got used?
- What did the deliberate failure case in step 6 teach you about this module's "common failure modes" concept — stale documents, hallucinated citations, poisoned indexes?
