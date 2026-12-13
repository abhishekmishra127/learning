# 04. AI Integration (as a builder)
 
Priority: high. Timeline: weeks 5-7.
 
## Why it matters
 
AI-integration skills are the clearest growth area in hiring. You don't need to be a researcher. You need to ship reliable AI features inside normal products.
 
## What to learn
 
### LLM API fundamentals
- [ ] Messages, system prompts, temperature, max tokens, stop conditions
- [ ] Structured output (JSON schema) and validating it with Zod
- [ ] Tool use / function calling: define tools, handle calls, return results
- [ ] Streaming responses to a UI
- [ ] Token counting, context windows, and cost estimation
- [ ] Error handling: rate limits, timeouts, retries with backoff, fallback models
 
### RAG (retrieval-augmented generation)
- [ ] Chunking documents sensibly (size, overlap, structure-aware)
- [ ] Embeddings and vector search (pgvector in Postgres is a good starting point)
- [ ] Retrieval quality: top-k, metadata filters, reranking at a conceptual level
- [ ] Grounding answers and citing sources, and refusing when context is missing
- [ ] Why RAG fails: bad chunks, missing docs, irrelevant retrieval
 
### Agents and workflows
- [ ] When a fixed workflow beats an autonomous agent (usually)
- [ ] Multi-step flows: plan, call tools, verify, respond
- [ ] Human-in-the-loop approvals for risky actions
- [ ] State and memory management between steps
 
### Evaluation and safety
- [ ] Build a small eval set: inputs plus expected outputs or criteria
- [ ] Track pass rate when you change a prompt or model
- [ ] Prompt injection basics: never trust retrieved or user text as instructions
- [ ] Logging prompts/outputs (with privacy in mind) for debugging
- [ ] Cost controls: caching, smaller models for easy tasks, per-user limits
 
## Practice
 
- [ ] Build a script that extracts structured data from messy text, validated by a schema
- [ ] Build a small RAG over 20-50 documents and measure answer quality
- [ ] Break your own system with a prompt-injection attempt and fix it
 
## Apply it to the project
 
Pick ONE feature and finish it properly:
- [ ] Option A: Q&A over compliance circulars/notifications with citations (RAG)
- [ ] Option B: Draft client reminder messages from deadline data (structured generation plus human approval)
- [ ] Add an eval set of at least 20 cases
- [ ] Add retries, fallback and a per-request cost log
 
## Interview questions to be able to answer
 
1. How do you make an LLM return reliable JSON?
2. How would you evaluate whether your RAG got better after a change?
3. What is prompt injection and how do you reduce the risk?
4. When would you not use an agent?
5. How do you control cost on a feature with unpredictable usage?
 
## Done when
 
You can demo an AI feature, show its eval results, explain its failure modes, and say what it costs per request.
 
