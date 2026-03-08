# 10,000 Hours to World-Class AI Engineer

## Identity

You are not a backend engineer who uses AI.
You are not a data scientist who deploys models.
You are an **AI Engineer** — the person who builds AI-powered systems and products that work in the real world.

**What that means:**
- You understand how LLMs work at the weights-and-math level, not just the API level
- You build things with AI: RAG systems, agents, fine-tuned models, evaluation pipelines, production serving
- You read papers and implement them
- You can take a model from a research repo to a production system
- You think in probabilities, embeddings, tokens, attention, and gradients
- You are the person teams call when the AI part is broken or needs to be 10x better

**What you are NOT optimizing for:**
- CRUD APIs, Django views, database migrations — these are tools, not your identity
- Kaggle medals, academic research papers — useful but not the goal
- MLOps/DevOps/Kubernetes — infrastructure is a means, not an end

---

## The 10,000 Hour Map

```
Phase 0: Foundations          0   – 500h    (Math, Python, first principles)
Phase 1: The Transformer      500 – 1500h   (Build GPT from scratch, own it)
Phase 2: The LLM Stack        1500– 3500h   (Prompting, RAG, fine-tuning, serving, evals)
Phase 3: AI Systems & Agents  3500– 6000h   (Agents, multimodal, production systems)
Phase 4: Deep Mastery         6000– 10000h  (Papers, training, frontier, original work)
```

Each phase ends when you can **build something with it and teach it to someone else**. No time limit. Quality over speed.

---

## Phase 0 — Foundations
**Hours: 0–500**

> You need just enough math to understand why AI works. You need Python fluency at the tensor level. You need to see a model train and understand what is happening.

### Math You Actually Need

| Topic | Resource | Why |
|-------|----------|-----|
| Linear Algebra | [3Blue1Brown: Essence of Linear Algebra](https://www.youtube.com/playlist?list=PLZHQObOWTQDPD3MizzM2xVFitgF8hE_ab) | Vectors, matrices, dot products, projections — this IS neural networks |
| Calculus | [3Blue1Brown: Essence of Calculus](https://www.youtube.com/playlist?list=PLZHQObOWTQDMsr9K-rj53DwVRMYO3t5Yr) | Derivatives, chain rule — this IS backpropagation |
| Probability & Stats | [StatQuest with Josh Starmer](https://www.youtube.com/@statquest) | Distributions, Bayes, entropy — this IS training objectives |
| All three applied | [fast.ai Part 1](https://course.fast.ai/) | Top-down: see it work first, then understand the math underneath |

**Don't spend 6 months here. Get the intuition and move. Math deepens as you build.**

### Python for AI (not web dev Python)

| Skill | How to Get It |
|-------|---------------|
| NumPy | Do the [NumPy 100 exercises](https://github.com/rougier/numpy-100) — all 100 |
| PyTorch basics | [PyTorch official 60-minute blitz](https://pytorch.org/tutorials/beginner/deep_learning_60min_blitz.html) — tensors, autograd, training loop |
| Jupyter/Colab | Get comfortable — this is where AI work happens |
| Matplotlib | Basic plotting: loss curves, confusion matrices, attention maps |

### Phase 0 Project
Build and train a **2-layer MLP on MNIST from scratch in pure NumPy** (no PyTorch).
Forward pass, loss, backprop, gradient descent, all by hand. If you can do this, your foundations are real.

### Proof You're Done
- [ ] Explained gradient descent with a diagram, no Googling
- [ ] Implemented MNIST MLP in NumPy from scratch
- [ ] Completed fast.ai Part 1, ran every notebook

---

## Phase 1 — The Transformer, Owned
**Hours: 500–1500**

> This is the most important phase. The Transformer is the engine of modern AI. You must understand it at the code level, not the diagram level. The resource is Andrej Karpathy. There is no substitute.

### The Core Resource: Andrej Karpathy's Zero to Hero

Watch in order. Code every single video yourself. Do not skip.

| Video | What You Build | Why It Matters |
|-------|----------------|----------------|
| [The spelled-out intro to neural networks and backpropagation: building micrograd](https://www.youtube.com/watch?v=VMj-3S1tku0) | Autograd engine from scratch | You will understand backprop at the operation level |
| [The spelled-out intro to language modeling: building makemore](https://www.youtube.com/watch?v=PaCmpygFfXo) | Bigram model | You will understand what a language model actually is |
| [Building makemore Part 2: MLP](https://www.youtube.com/watch?v=TCH_1BHY58I) | MLP language model | Neural net training from scratch |
| [Building makemore Part 3: Activations, Gradients, BatchNorm](https://www.youtube.com/watch?v=P6sfmUTpUmc) | Deep diagnostics | You will understand vanishing gradients, BatchNorm |
| [Building makemore Part 4: Becoming a Backprop Ninja](https://www.youtube.com/watch?v=q8SA3rM6ckI) | Manual backprop | Complete mastery of the chain rule in practice |
| [Building makemore Part 5: WaveNet](https://www.youtube.com/watch?v=t3YJ5hKiMQ0) | Dilated causal conv | Architectural thinking |
| [Let's build GPT: from scratch, in code, spelled out](https://www.youtube.com/watch?v=kCc8FmEb1nY) | GPT from scratch | THE video. Build a transformer. Own it. |
| [Let's build the GPT Tokenizer](https://www.youtube.com/watch?v=zduSFxRajkE) | BPE tokenizer | You will understand tokens and vocabularies |

**Do not watch passively. Type the code. Break it. Fix it. Change parameters and observe.**

### Papers to Read Alongside

Read these while doing Karpathy. Use [The Illustrated Transformer](https://jalammar.github.io/illustrated-transformer/) and [The Illustrated GPT-2](https://jalammar.github.io/illustrated-gpt2/) as visual guides.

| Paper | Why |
|-------|-----|
| [Attention Is All You Need](https://arxiv.org/abs/1706.03762) (Vaswani et al., 2017) | The original transformer. Required reading. |
| [Language Models are Unsupervised Multitask Learners](https://cdn.openai.com/better-language-models/language_models_are_unsupervised_multitask_learners.pdf) (GPT-2) | How scale and data changes everything |
| [Language Models are Few-Shot Learners](https://arxiv.org/abs/2005.14165) (GPT-3) | The emergence of in-context learning |

### Code to Read

| Repo | What to Read | Why |
|------|-------------|-----|
| [karpathy/nanoGPT](https://github.com/karpathy/nanoGPT) | All of it — `model.py` first, then `train.py` | The cleanest GPT implementation that exists |
| [karpathy/minbpe](https://github.com/karpathy/minbpe) | All of it | Tokenization from scratch |

### Phase 1 Projects

1. Build GPT from scratch following Karpathy — train it on Shakespeare or your own text
2. Modify nanoGPT: change the architecture (add rotary embeddings, change attention heads) — see what breaks
3. Train nanoGPT on something meaningful to you (your chat history, books you love)

### Proof You're Done

- [ ] Can explain self-attention mathematically: Q, K, V matrices, scaled dot-product, softmax
- [ ] Can explain why positional encoding is needed and how it works
- [ ] Can explain what a token is, how BPE tokenization works, and why vocabulary size matters
- [ ] Built GPT from scratch — code lives in your GitHub
- [ ] Can explain backpropagation through the transformer step by step

---

## Phase 2 — The LLM Engineering Stack
**Hours: 1500–3500**

> Now you know how the engine works. Now you learn how to drive it at 200mph. This phase builds the full stack of modern AI engineering: prompting, retrieval, fine-tuning, serving, evaluation.

---

### 2a — Prompting & Structured Output
**~1500–1800h**

Most engineers use LLMs like a chat interface. You will use them like a programmable computer.

| Resource | What You Learn |
|----------|----------------|
| [Anthropic Prompt Engineering Guide](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/overview) | The best public guide to prompting that exists |
| [OpenAI Cookbook](https://cookbook.openai.com/) | Patterns: few-shot, chain-of-thought, tool use, structured output |
| [jxnl/instructor](https://github.com/jxnl/instructor) (source code) | Structured output via Pydantic — read the source, not just the docs |
| [outlines-dev/outlines](https://github.com/outlines-dev/outlines) | Constrained generation — understand how it forces valid structure |
| [stanfordnlp/dspy](https://github.com/stanfordnlp/dspy) | Programmatic prompting — prompts as code that can be optimized |
| [Jason Liu's blog](https://jxnl.co/writing/) | The best practical writing on LLM engineering patterns |

**Project:** Build a production-grade structured data extraction pipeline. Take unstructured text (news articles, emails, PDFs) → extract clean structured JSON every time. Use Instructor. Handle edge cases. Add fallbacks.

---

### 2b — RAG Systems
**~1800–2400h**

Retrieval-Augmented Generation is the most common AI engineering task in the world right now. Master it completely.

| Resource | What You Learn |
|----------|----------------|
| [Hugging Face MTEB Leaderboard](https://huggingface.co/spaces/mteb/leaderboard) | Which embedding models are actually best |
| [Greg Kamradt: 5 Levels of Text Splitting](https://github.com/FullStackRetrieval-com/RetrievalTutorials) | Chunking strategies — most engineers get this wrong |
| [Anthropic: Contextual Retrieval](https://www.anthropic.com/news/contextual-retrieval) | The current best technique for retrieval quality |
| [run-llama/llama_index](https://github.com/run-llama/llama_index) source | Read the core retrieval, indexing, and query engine code |
| [LangChain LCEL docs](https://python.langchain.com/docs/expression_language/) | Understand the chain abstraction — then decide when to use it |
| [Ragas](https://github.com/explodinggradients/ragas) | RAG evaluation — faithfulness, relevancy, context precision |

**Vector Databases — understand at least two:**

| DB | Strength |
|----|----------|
| [Chroma](https://github.com/chroma-core/chroma) | Simplest, great for learning — read the source |
| [LanceDB](https://github.com/lancedb/lancedb) | Fast, local-first, columnar — read the source |
| [Weaviate](https://github.com/weaviate/weaviate) | Production-grade, hybrid search (BM25 + vector) |
| [Pinecone](https://docs.pinecone.io/) | Most common in production — understand the API |

**Project:** Build a RAG system over a real corpus (papers, docs, books). Implement: chunking, embedding, retrieval, reranking, and **evaluate it with Ragas**. Improve your metrics. Document what worked and what didn't.

---

### 2c — Fine-Tuning
**~2400–2900h**

Fine-tuning is where AI engineers separate from prompt engineers. You adapt models. You own the weights.

| Resource | What You Learn |
|----------|----------------|
| [LoRA paper](https://arxiv.org/abs/2106.09685) (Hu et al.) | The technique powering 90% of fine-tuning today |
| [QLoRA paper](https://arxiv.org/abs/2305.14314) (Dettmers et al.) | Fine-tune 65B models on a single GPU |
| [Hamel Husain's blog](https://hamel.dev/) | The best practical fine-tuning writing on the internet |
| [huggingface/peft](https://github.com/huggingface/peft) source | LoRA, QLoRA, adapters — read the code |
| [huggingface/trl](https://github.com/huggingface/trl) source | SFT, DPO, RLHF — read the SFT trainer and DPO trainer |
| [unslothai/unsloth](https://github.com/unslothai/unsloth) | 2x faster fine-tuning — understand how it optimizes |

**What to actually fine-tune:**

1. **SFT (Supervised Fine-Tuning):** Take Llama-3.2-3B or Mistral-7B. Fine-tune on a domain-specific instruction dataset. Measure improvement.
2. **DPO (Direct Preference Optimization):** The technique that replaced RLHF for most use cases. Read the [DPO paper](https://arxiv.org/abs/2305.18290). Implement it.
3. **LoRA from scratch:** Implement LoRA in 50 lines of PyTorch. Not to use in production — to understand it.

**Project:** Pick a real problem where a general model fails. Fine-tune a small model to beat the general model on that specific task. Evaluate rigorously. The fine-tuned model must be measurably better.

---

### 2d — LLM Serving & Inference
**~2900–3200h**

You must understand how models run in production — memory, batching, throughput, latency tradeoffs.

| Resource | What to Read | Why |
|----------|-------------|-----|
| [vLLM source](https://github.com/vllm-project/vllm) | `vllm/core/scheduler.py`, `vllm/worker/`, `vllm/engine/async_llm_engine.py` | The best production inference engine — understand the scheduler |
| [PagedAttention paper](https://arxiv.org/abs/2309.06180) | How vLLM manages KV cache memory | Memory is the bottleneck in inference |
| [Flash Attention 2 paper](https://arxiv.org/abs/2307.08691) | How attention is computed efficiently on GPU | Speed is the other bottleneck |
| [llama.cpp](https://github.com/ggerganov/llama.cpp) | Skim the quantization code | How models run on CPU/consumer hardware |
| [BerriAI/litellm](https://github.com/BerriAI/litellm) | All of it | Multi-provider routing, rate limiting, caching — production patterns |

**Understand these numbers:**
- How much VRAM does a 7B model need at fp16? At int4?
- What is KV cache? Why does it grow with sequence length?
- What is continuous batching and why does it change throughput?
- What is tensor parallelism? Why do you need it for 70B+ models?

---

### 2e — Evaluation
**~3200–3500h**

The AI engineer who can't evaluate a model can't improve a model. Evals are your feedback loop. Treat them as seriously as training.

| Resource | What You Learn |
|----------|----------------|
| [EleutherAI lm-evaluation-harness](https://github.com/EleutherAI/lm-evaluation-harness) | How the field evaluates base models — run it yourself |
| [openai/evals](https://github.com/openai/evals) | OpenAI's eval framework — patterns for building your own |
| [Ragas](https://github.com/explodinggradients/ragas) | RAG-specific evaluation — faithfulness, answer relevancy |
| [Hamel Husain: Your AI Product Needs Evals](https://hamel.dev/blog/posts/evals/) | The most important blog post about practical evaluation |
| [LMSYS Chatbot Arena](https://chat.lmsys.org/) | Human preference — understand how Elo-based ranking works |

**The LLM-as-judge pattern:** Learn to use a strong model (GPT-4, Claude) to evaluate outputs from a weaker model. Understand when this works, when it fails, and how to calibrate it.

**Project:** For every project you build in Phase 2, build an eval suite. Automate it. Make it runnable in CI. You must be able to answer: "Is my system better or worse than yesterday?"

---

## Phase 3 — AI Systems & Agents
**Hours: 3500–6000**

> You understand the components. Now you build systems. Agents are the frontier of AI engineering right now. Multimodal is the next wave. Production design is what separates hobby projects from real products.

---

### 3a — Agents
**~3500–4500h**

An agent is an LLM that can take actions in a loop. Building reliable agents is hard. Most agents in production fail. You will understand why and how to fix it.

| Resource | What You Learn |
|----------|----------------|
| [ReAct paper](https://arxiv.org/abs/2210.03629) | Reason + Act — the foundational agent pattern |
| [Toolformer paper](https://arxiv.org/abs/2302.04761) | How models learn to use tools |
| [LangGraph source](https://github.com/langchain-ai/langgraph) | Graph-based agent state machines — the right abstraction for complex agents |
| [microsoft/autogen](https://github.com/microsoft/autogen) | Multi-agent conversations — read the patterns |
| [Anthropic: Building Effective Agents](https://www.anthropic.com/research/building-effective-agents) | The definitive practical guide to agent architecture |
| [Simon Willison's blog](https://simonwillison.net/) | The best practical AI engineering writing — read everything |

**Agent patterns you must implement yourself:**

| Pattern | What It Is |
|---------|------------|
| ReAct | Reason → Act → Observe → Reason loop |
| Tool use | Function calling, structured tool schemas |
| Memory | Short-term (context), long-term (vector store), episodic |
| Planning | Task decomposition, chain-of-thought planning |
| Multi-agent | Orchestrator → specialist agents |
| Human-in-the-loop | Checkpoints, approval flows, fallbacks |

**Project:** Build an agent from scratch (no LangChain). Give it tools (web search, code execution, file read/write). Make it complete a real multi-step task reliably. Measure its failure rate. Get it below 10% on your test suite.

---

### 3b — Multimodal
**~4500–5200h**

Modern AI is not text-only. You must understand vision, audio, and the cross-modal connections.

| Resource | What You Learn |
|----------|----------------|
| [ViT paper](https://arxiv.org/abs/2010.11929) (Dosovitskiy et al.) | Vision Transformers — images as patches of tokens |
| [CLIP paper](https://arxiv.org/abs/2103.00020) (Radford et al.) | Contrastive learning, joint vision-language embedding space |
| [LLaVA paper](https://arxiv.org/abs/2304.08485) | How to add vision to an LLM (the simplest approach) |
| [Whisper paper](https://arxiv.org/abs/2212.04356) | Speech-to-text at scale — understand the architecture |
| [Stable Diffusion / DDPM](https://arxiv.org/abs/2006.11239) | Diffusion models — intuition for image generation |
| OpenAI Vision API / Claude Vision API | Build with multimodal models in production |

**Project:** Build a multimodal pipeline. Take an image + text query, retrieve relevant text documents, generate a grounded answer. Or: build a voice interface — speech → transcription → LLM → TTS.

---

### 3c — Production AI System Design
**~5200–6000h**

This is where AI engineering meets systems design. Real AI products are not single LLM calls. They are systems with multiple components, failure modes, latency budgets, and cost constraints.

| Resource | What You Learn |
|----------|----------------|
| [Eugene Yan's blog](https://eugeneyan.com/) | ML systems in production — best practical writing |
| [Chip Huyen: Designing ML Systems](https://www.oreilly.com/library/view/designing-machine-learning/9781098107956/) | The book on production ML — read it |
| [LangFuse](https://github.com/langfuse/langfuse) | LLM observability — traces, spans, evals in production |
| [Arize Phoenix](https://github.com/Arize-ai/phoenix) | LLM tracing and evaluation |
| [Weights & Biases](https://wandb.ai/site) | Experiment tracking, model monitoring |
| [NeMo Guardrails](https://github.com/NVIDIA/NeMoGuardrails) | Safety rails for LLM applications |

**Patterns you must understand and implement:**

| Pattern | Why It Matters |
|---------|---------------|
| Cascade/routing | Route simple queries to cheap models, complex to expensive |
| Semantic caching | Cache LLM responses by semantic similarity — cut costs 40-80% |
| Guardrails | Input/output filtering, topic restrictions, PII detection |
| Fallback chains | If primary model fails/times out, fall back gracefully |
| Streaming | Stream tokens to the user — latency perception |
| Structured logging | Every LLM call logged with input, output, latency, cost, model |
| A/B testing for models | Gradually roll out a better model version |

**Project:** Take your best Phase 2 project and make it production-ready. Add: observability (LangFuse), semantic caching (Redis + embeddings), guardrails, cost tracking, streaming, error handling, and an automated eval pipeline that runs on every deployment.

---

## Phase 4 — Deep Mastery
**Hours: 6000–10,000**

> This is where you stop following the field and start contributing to it. You read every important paper. You implement techniques from scratch. You find things that don't exist yet and build them.

---

### 4a — Training From Scratch
**~6000–7500h**

Understanding fine-tuning is not enough. You must understand pre-training — the process that creates the models you use.

| Resource | What You Do |
|----------|-------------|
| [karpathy/llm.c](https://github.com/karpathy/llm.c) | GPT-2 pre-training in C/CUDA — read every line |
| [EleutherAI/gpt-neox](https://github.com/EleutherAI/gpt-neox) | A real pre-training codebase — trace the training loop |
| [InstructGPT paper](https://arxiv.org/abs/2203.02155) | How ChatGPT was made — SFT → RLHF → reward model |
| [Constitutional AI paper](https://arxiv.org/abs/2212.08073) | Anthropic's approach to alignment |
| [DPO paper](https://arxiv.org/abs/2305.18290) | RLHF without a reward model — the current standard |
| [RLHF: Summarize from Feedback](https://arxiv.org/abs/2009.01325) | The original RLHF paper in NLP |
| [huggingface/trl](https://github.com/huggingface/trl) source | PPO trainer, DPO trainer — read every line |

**Pre-train a small model yourself.** Use a small dataset (e.g., TinyStories). Use nanoGPT or llm.c. Watch the loss curves. Understand what a good vs. bad training run looks like.

---

### 4b — Paper Reading Discipline
**~All of Phase 4**

Reading papers is a skill. Build the habit now. By Phase 4, read at least 2–3 papers per week.

**How to read a paper:**
1. Abstract + Introduction + Conclusion first (5 min) — decide if worth deep reading
2. Figures and tables next — understand what they're claiming
3. Methods section — how did they do it
4. Implement the key idea in 100 lines of code

**The paper list — required reading:**

| Paper | Year | Why |
|-------|------|-----|
| Attention Is All You Need | 2017 | Foundation |
| BERT | 2018 | Bidirectional transformers, masked LM |
| GPT-2 | 2019 | Scaling and in-context learning |
| GPT-3 | 2020 | Few-shot learning emerges from scale |
| InstructGPT | 2022 | How to align language models with human intent |
| Constitutional AI | 2022 | Anthropic's alignment approach |
| LoRA | 2021 | Parameter-efficient fine-tuning |
| Flash Attention | 2022 | How to make attention fast |
| LLaMA | 2023 | Open-weight foundation model |
| Mistral 7B | 2023 | Grouped query attention, sliding window |
| QLoRA | 2023 | Fine-tune 65B on 1 GPU |
| DPO | 2023 | Alignment without reward models |
| LLaMA 2 | 2023 | RLHF at scale, safety research |
| Mixtral (MoE) | 2024 | Mixture of Experts architecture |
| GPT-4 Technical Report | 2023 | Read what OpenAI chose to publish |
| Mamba | 2023 | State space models as transformer alternative |
| DeepSeek R1 | 2025 | Reinforcement learning for reasoning |

**Where to find papers:** [arxiv.org/list/cs.CL/recent](https://arxiv.org/list/cs.CL/recent), [Papers with Code](https://paperswithcode.com/), [Hugging Face Daily Papers](https://huggingface.co/papers)

---

### 4c — Contribute & Build Original Work
**~7500–10,000h**

At this level, you stop consuming and start creating. The field moves because people like you push it.

**Ways to contribute:**
- Open an issue or submit a PR to: [huggingface/transformers](https://github.com/huggingface/transformers), [vllm-project/vllm](https://github.com/vllm-project/vllm), [run-llama/llama_index](https://github.com/run-llama/llama_index), [stanfordnlp/dspy](https://github.com/stanfordnlp/dspy)
- Build a new eval benchmark for a capability the field doesn't measure well
- Build a new technique for RAG, agents, or fine-tuning — write it up
- Open-source something you built that others need

**Build a public presence:**
- GitHub: every major project public
- Blog/writing: document what you built and learned — this is how people find you
- Twitter/X: engage with the people below — they respond

---

## Daily Practice Loop

```
Build (60%)  →  Read code or papers (20%)  →  Write it down (10%)  →  Stay current (10%)
```

| Activity | How |
|----------|-----|
| **Build** | Every day, some code runs. Projects > tutorials > reading alone. |
| **Read code** | Pick one repo from the current phase. Read 30 min of source code. |
| **Read papers** | 2–3 papers per week minimum. Implement the key idea in code. |
| **Write** | Document every project. Write notes on every paper you read. Publish regularly. |
| **Stay current** | Twitter/X (15 min), Hugging Face papers (daily), arxiv sanity (weekly) |

**The rule: if you can't build it, you don't understand it.**

---

## People to Follow (Non-Negotiable)

These people are at the frontier. Read everything they write.

| Person | Why | Where |
|--------|-----|-------|
| **Andrej Karpathy** | Best teacher in AI, former OpenAI/Tesla | [@karpathy](https://twitter.com/karpathy), [YouTube](https://www.youtube.com/@AndrejKarpathy) |
| **Simon Willison** | Best practical AI engineering writing | [@simonw](https://twitter.com/simonw), [simonwillison.net](https://simonwillison.net/) |
| **Hamel Husain** | Best fine-tuning practitioner | [@hamelhusain](https://twitter.com/hamelhusain), [hamel.dev](https://hamel.dev/) |
| **Jason Liu** | Best structured output / RAG practitioner | [@jxnlco](https://twitter.com/jxnlco), [jxnl.co](https://jxnl.co/writing/) |
| **Eugene Yan** | Best ML systems writing | [@eugeneyan](https://twitter.com/eugeneyan), [eugeneyan.com](https://eugeneyan.com/) |
| **Lilian Weng** | Deepest technical AI blog on the internet | [@lilianweng](https://twitter.com/lilianweng), [lilianweng.github.io](https://lilianweng.github.io/) |
| **Sebastian Raschka** | Best ML education | [@rasbt](https://twitter.com/rasbt), [newsletter](https://magazine.sebastianraschka.com/) |
| **Chip Huyen** | ML systems and interviews | [@chipro](https://twitter.com/chipro), [huyenchip.com](https://huyenchip.com/) |
| **Jerry Liu** | LlamaIndex founder, RAG at the frontier | [@jerryjliu0](https://twitter.com/jerryjliu0) |

---

## How to Stay at the Frontier

The field moves every week. You must have a system.

| Cadence | What |
|---------|------|
| **Daily** | [Hugging Face Daily Papers](https://huggingface.co/papers) — scan titles, read 1-2 |
| **Daily** | Twitter/X — follow the list above, check for 10 min |
| **Weekly** | [Sebastian Raschka's newsletter](https://magazine.sebastianraschka.com/) — best weekly summary |
| **Weekly** | [TLDR AI newsletter](https://tldr.tech/ai) — short, dense |
| **Weekly** | Pick one paper from your reading list and implement something from it |
| **Monthly** | Check [Papers with Code SOTA tables](https://paperswithcode.com/sota) — what changed? |
| **Monthly** | Read the top posts from [r/MachineLearning](https://reddit.com/r/MachineLearning) |

---

## The Standard

You are not trying to know a little about everything. You are trying to be the best.

The best AI engineer in the world:
- Can read any paper and implement the key idea in a day
- Can build a production RAG system, agent, or fine-tuned model from scratch
- Knows why a model is failing and how to fix it
- Has built things that other engineers use
- Is recognized by the people at the top of the field

That is the standard. Track your progress against it. Not against tutorials. Not against what your colleagues know.

**10,000 hours. Inshallah.**

---

*See `PROGRESS.md` to track your position. Update it honestly. Lying to yourself costs you months.*
