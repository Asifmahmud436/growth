# AI Engineer Progress

Track your position on the 10,000 hour map. Update this honestly.

**Status key:**
- `[ ]` — not started
- `[~]` — in progress
- `[x]` — done

---

## Hours Log

| Date | Hours Spent | Phase | What You Did |
|------|-------------|-------|--------------|
| | | | |

**Total hours logged: 0 / 10,000**

---

## Phase 0 — Foundations `[ ]`
**Target: 0–500h**

### Math

- [ ] 3Blue1Brown: Essence of Linear Algebra (all 15 videos, coded alongside)
- [ ] 3Blue1Brown: Essence of Calculus (all 12 videos)
- [ ] StatQuest: probability, Bayes, distributions, entropy (10+ videos)
- [ ] fast.ai Part 1: Lesson 1 — your first model
- [ ] fast.ai Part 1: Lesson 2 — how does a neural net really work
- [ ] fast.ai Part 1: Lesson 3 — neural net foundations
- [ ] fast.ai Part 1: Lesson 4 — NLP
- [ ] fast.ai Part 1: Lesson 5 — from-scratch model
- [ ] fast.ai Part 1: Lessons 6–8 — completed all notebooks

### Python for AI

- [ ] NumPy 100 Exercises — all 100 completed
- [ ] PyTorch 60-minute blitz — tensors, autograd, training loop
- [ ] Built and trained a simple model end-to-end in PyTorch
- [ ] Comfortable in Jupyter/Colab

### Phase 0 Project

- [ ] MNIST MLP in pure NumPy (no PyTorch, no sklearn): forward pass, backprop, gradient descent, all by hand

### Proof Phase 0 Done

- [ ] Explained gradient descent with a diagram, no Googling
- [ ] MNIST NumPy MLP working and on GitHub
- [ ] fast.ai Part 1 all notebooks completed

### Notes

<!-- write your notes here -->

---

## Phase 1 — The Transformer, Owned `[ ]`
**Target: 500–1500h**

### Karpathy Zero to Hero (code every video)

- [ ] micrograd video — built autograd engine from scratch
- [ ] makemore Part 1: bigram model — built and trained
- [ ] makemore Part 2: MLP — built and trained
- [ ] makemore Part 3: Activations, Gradients, BatchNorm — understood and implemented
- [ ] makemore Part 4: Backprop Ninja — manual backprop through entire network
- [ ] makemore Part 5: WaveNet — dilated causal convolutions
- [ ] Let's build GPT — built transformer from scratch, trained on Shakespeare
- [ ] Let's build the GPT Tokenizer — built BPE tokenizer from scratch

### Papers

- [ ] The Illustrated Transformer (Jay Alammar) — read and can explain every diagram
- [ ] Attention Is All You Need — read in full, can explain Q/K/V, multi-head, positional encoding
- [ ] GPT-2 paper — read, understood zero-shot task framing
- [ ] GPT-3 paper — read, understood in-context learning and scaling

### Code

- [ ] nanoGPT: `model.py` read completely — can explain every line
- [ ] nanoGPT: `train.py` read completely — can trace one training step
- [ ] minbpe: read completely — understand BPE tokenization in code
- [ ] Modified nanoGPT (changed architecture — what happened?)

### Phase 1 Projects

- [ ] GPT from scratch trained on custom dataset — on GitHub
- [ ] nanoGPT modified (add rotary embeddings OR change attention heads)
- [ ] BPE tokenizer implemented from scratch

### Proof Phase 1 Done

- [ ] Can explain self-attention mathematically: Q, K, V, scaled dot-product, softmax
- [ ] Can explain why positional encoding is needed
- [ ] Can explain what a token is, how BPE works, why vocab size matters
- [ ] Can explain backpropagation through a transformer step by step, no notes
- [ ] All code on GitHub

### Notes

<!-- write your notes here -->

---

## Phase 2 — The LLM Engineering Stack `[ ]`
**Target: 1500–3500h**

---

### 2a — Prompting & Structured Output `[ ]`

- [ ] Anthropic Prompt Engineering Guide — read completely
- [ ] OpenAI Cookbook — read: few-shot, chain-of-thought, tool use, structured output
- [ ] Instructor library (`jxnl/instructor`) source code — read core modules
- [ ] Outlines library — understand constrained generation
- [ ] DSPy — ran the getting started, understand the signature + optimizer concept
- [ ] Jason Liu's blog — read 5+ posts
- [ ] **Project:** Structured data extraction pipeline (text → clean JSON, handles edge cases, has fallbacks)

### 2b — RAG Systems `[ ]`

- [ ] Hugging Face MTEB Leaderboard — know which embedding models lead and why
- [ ] Greg Kamradt: 5 Levels of Text Splitting — read and implemented each level
- [ ] Anthropic: Contextual Retrieval — read and understood
- [ ] LlamaIndex source: core retrieval, indexing, query engine — traced one query end-to-end
- [ ] LangChain LCEL — understood the chain abstraction
- [ ] Ragas — ran an eval, understand faithfulness, relevancy, context precision metrics
- [ ] Chroma: source read, used in a project
- [ ] LanceDB: source read, used in a project
- [ ] Weaviate: hybrid search (BM25 + vector) — set up and queried
- [ ] Pinecone: API understood, used in a project
- [ ] **Project:** RAG system over real corpus with Ragas eval suite — metrics documented

### 2c — Fine-Tuning `[ ]`

- [ ] LoRA paper — read, can explain the low-rank decomposition idea
- [ ] QLoRA paper — read, understand 4-bit quantization + LoRA
- [ ] Hamel Husain's blog — read 5+ fine-tuning posts
- [ ] PEFT library source — LoRA config, get_peft_model, read the code
- [ ] TRL library source — SFTTrainer and DPOTrainer — read both
- [ ] Unsloth — ran a fine-tuning job with it
- [ ] DPO paper — read, understand why it replaces RLHF reward model
- [ ] LoRA implemented from scratch in PyTorch (50 lines)
- [ ] **Project:** Fine-tuned a 3B–7B model on domain-specific data, measured improvement with evals

### 2d — LLM Serving & Inference `[ ]`

- [ ] vLLM: `vllm/core/scheduler.py` — read completely
- [ ] vLLM: `vllm/worker/` — read completely
- [ ] vLLM: `vllm/engine/async_llm_engine.py` — read completely
- [ ] PagedAttention paper — read, can explain KV cache memory management
- [ ] Flash Attention 2 paper — read, understand the tiling/recomputation trick
- [ ] llama.cpp — understand the quantization formats (Q4_K_M etc.)
- [ ] LiteLLM source — read routing, fallback, caching logic
- [ ] Can answer from memory: VRAM for 7B at fp16? at int4? Why does KV cache grow?
- [ ] Can explain continuous batching and why it changes throughput

### 2e — Evaluation `[ ]`

- [ ] EleutherAI lm-evaluation-harness — ran it on a model, understood the output
- [ ] openai/evals — read the eval structure, built one custom eval
- [ ] Ragas — used on a RAG project, tracked metrics over iterations
- [ ] Hamel Husain: "Your AI Product Needs Evals" — read and internalized
- [ ] LLM-as-judge pattern — implemented it, calibrated it against human judgment
- [ ] Every Phase 2 project has an automated eval suite that runs on every change

### Proof Phase 2 Done

- [ ] Structured extraction pipeline: live, handles edge cases, documented
- [ ] RAG project: Ragas eval suite shows measurable improvement over iterations
- [ ] Fine-tuned model: beats the base model on target task (numbers to prove it)
- [ ] Can explain how vLLM batches requests and why PagedAttention matters
- [ ] Every project has automated evals

### Notes

<!-- write your notes here -->

---

## Phase 3 — AI Systems & Agents `[ ]`
**Target: 3500–6000h**

---

### 3a — Agents `[ ]`

- [ ] ReAct paper — read, understand the Reason + Act loop
- [ ] Toolformer paper — read, understand how models learn tool use
- [ ] Anthropic: Building Effective Agents — read completely, notes taken
- [ ] LangGraph source — understand graph-based state machines for agents
- [ ] AutoGen — ran a multi-agent example, understood the pattern
- [ ] Simon Willison's blog — read 10+ posts on AI engineering
- [ ] ReAct agent implemented from scratch (no LangChain)
- [ ] Tool use: web search, code execution, file read/write — all working
- [ ] **Project:** Agent from scratch, < 10% failure rate on test suite

### 3b — Multimodal `[ ]`

- [ ] ViT paper — read, understand patch embedding for images
- [ ] CLIP paper — read, understand contrastive learning and joint embedding space
- [ ] LLaVA paper — read, understand how vision connects to LLM
- [ ] Whisper paper — read, understand audio → token architecture
- [ ] Built a multimodal pipeline (image + text → grounded answer)
- [ ] Whisper used in a real project (voice interface or transcription)

### 3c — Production AI System Design `[ ]`

- [ ] Eugene Yan's blog — read 10+ ML systems posts
- [ ] Chip Huyen: Designing ML Systems — read completely
- [ ] LangFuse — set up tracing on a project, can read spans and traces
- [ ] Weights & Biases — tracking experiments, model monitoring set up
- [ ] Semantic caching pattern — implemented with Redis + embeddings
- [ ] Cascade routing — cheap model for simple queries, expensive for complex
- [ ] Guardrails — input/output filtering on a production project
- [ ] Streaming — implemented token streaming end-to-end
- [ ] **Project:** Phase 2 project made production-ready (observability, caching, guardrails, evals, streaming)

### Proof Phase 3 Done

- [ ] Agent: < 10% failure rate on real multi-step task, documented
- [ ] Multimodal pipeline: working, deployed, documented
- [ ] Production system: every component in place, evals automated

### Notes

<!-- write your notes here -->

---

## Phase 4 — Deep Mastery `[ ]`
**Target: 6000–10,000h**

---

### 4a — Training From Scratch `[ ]`

- [ ] karpathy/llm.c — read every line, can explain the CUDA kernels
- [ ] EleutherAI gpt-neox — traced the pre-training loop end-to-end
- [ ] InstructGPT paper — read, can explain SFT → RM → RLHF pipeline
- [ ] Constitutional AI paper — read, understand RLAIF
- [ ] DPO paper — implemented DPO from scratch in PyTorch
- [ ] TRL PPO trainer source — read completely
- [ ] Pre-trained a small model from scratch (any dataset, any size > 10M params)
- [ ] Loss curves analyzed: understood what good vs. bad training looks like

### 4b — Paper Reading Log `[ ]`

Read and implement key ideas. Log them here.

| Paper | Read | Implemented Key Idea | Notes |
|-------|------|---------------------|-------|
| Attention Is All You Need | [ ] | [ ] | |
| BERT | [ ] | [ ] | |
| GPT-2 | [ ] | [ ] | |
| GPT-3 | [ ] | [ ] | |
| InstructGPT | [ ] | [ ] | |
| Constitutional AI | [ ] | [ ] | |
| LoRA | [ ] | [ ] | |
| Flash Attention 2 | [ ] | [ ] | |
| LLaMA | [ ] | [ ] | |
| Mistral 7B | [ ] | [ ] | |
| QLoRA | [ ] | [ ] | |
| DPO | [ ] | [ ] | |
| LLaMA 2 | [ ] | [ ] | |
| Mixtral (MoE) | [ ] | [ ] | |
| Mamba | [ ] | [ ] | |
| DeepSeek R1 | [ ] | [ ] | |
| GPT-4 Technical Report | [ ] | [ ] | |

**Papers read per week (target: 2–3):**

| Week | Papers Read |
|------|-------------|
| | |

### 4c — Contribute & Build `[ ]`

- [ ] First PR merged to a major open-source AI repo
- [ ] Second PR merged
- [ ] Published a blog post on something you built or learned
- [ ] Published technical writing that got shared in the community
- [ ] Built something original that other engineers use
- [ ] Recognized/cited by someone in the field

### Proof Phase 4 Done

- [ ] Can read any paper and implement the key idea in a day
- [ ] Has contributed to at least one major open-source AI project
- [ ] Has published original work that others reference
- [ ] Is known by name to at least a few people at the frontier

### Notes

<!-- write your notes here -->

---

## Milestone Markers

| Milestone | Target Hours | Date Reached |
|-----------|-------------|--------------|
| Built first GPT from scratch | ~800h | |
| Built first production RAG system with evals | ~2000h | |
| Fine-tuned first model, measurably better | ~2700h | |
| Built first working agent from scratch | ~4000h | |
| First PR merged to major AI repo | ~6500h | |
| Published work cited by someone at frontier | ~8000h | |
| 10,000 hours | 10,000h | |

---

*Every hour logged is permanent. Every level cracked is yours forever. Inshallah.*
