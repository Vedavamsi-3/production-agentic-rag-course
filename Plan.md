# Production RAG: plan

- [ ] Phase 0: Setup. Stack runs locally, keys in .env
- [ ] Phase 1: Foundation. Ingestion + BM25 search endpoint
- [ ] Phase 2: Retrieval depth. Dense, hybrid (RRF), MMR, optional reranker
- [ ] Phase 3: Evaluation. 50-100 question set, retrieval + RAG metrics, comparison table
- [ ] Phase 4: Grounded chatbot + API. Citations, "not enough info" path
- [ ] Phase 5: Production hardening. Caching, tracing, rate limits, eval in CI, README

Decisions:
- LLM: Groq primary, Gemini fallback (not Ollama)
- Evaluation is built before the chatbot