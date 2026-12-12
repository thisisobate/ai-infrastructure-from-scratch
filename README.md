# AI Infrastructure From Scratch

A 12-week, hands-on learning journey through the full stack of modern AI infrastructure: from how LLMs work internally, all the way to serving them in production on Kubernetes with observability.

## Why this repo exists

The goal is to build deep, practical understanding by learning in public:

- **Learn the fundamentals**: how LLMs and transformers actually work, not just how to call an API.
- **Build, don't just read**: every week includes experiments and hands-on work.
- **Go full-stack**: cover the model layer, the serving layer, and the infrastructure layer.
- **Document everything**: notes, open questions, and reflections live here as a personal knowledge base.

## Curriculum

| Week | Topic | Folder | Focus |
|------|-------|--------|-------|
| 01 | LLM Fundamentals | [week-01-llm-fundamentals](./week-01-llm-fundamentals/) | Tokens, embeddings, next-token prediction, sampling, prompting |
| 02 | Transformers | [week-02-transformers](./week-02-transformers/) | Attention, architecture internals, training vs. inference |
| 03 | Inference & APIs | [week-03-inference-and-apis](./week-03-inference-and-apis/) | Serving models, API design, streaming, latency and cost |
| 04 | RAG | [week-04-rag](./week-04-rag/) | Retrieval-augmented generation, chunking, embeddings pipelines |
| 05 | Open-Source Models | [week-05-open-source-models](./week-05-open-source-models/) | Llama, Mistral & friends; model formats, quantization, local inference |
| 06 | Vector Databases | [week-06-vector-databases](./week-06-vector-databases/) | Similarity search, indexing (HNSW/IVF), choosing a vector store |
| 07 | AI Architecture | [week-07-ai-architecture](./week-07-ai-architecture/) | Designing end-to-end AI systems, patterns, trade-offs |
| 08 | AI Agents | [week-08-ai-agents](./week-08-ai-agents/) | Tool use, planning, multi-agent systems, guardrails |
| 09 | Docker | [week-09-docker](./week-09-docker/) | Containerizing AI workloads, GPU containers, image optimization |
| 10 | Kubernetes | [week-10-kubernetes](./week-10-kubernetes/) | Orchestrating AI services, GPU scheduling, scaling |
| 11 | vLLM | [week-11-vllm](./week-11-vllm/) | High-throughput LLM serving, PagedAttention, batching |
| 12 | Observability | [week-12-observability](./week-12-observability/) | Metrics, tracing, logging, and evals for AI systems |

## Repository structure

```
ai-infrastructure-from-scratch/
├── README.md                     # You are here
├── week-XX-<topic>/
│   ├── notes.md                  # Weekly notes: concepts, deep dives, reflections
│   └── experiments/              # Code, scripts, and hands-on experiments
└── projects/                     # Larger projects that combine multiple weeks
```

Each week follows the same workflow:

1. **Set goals** in `notes.md` at the start of the week.
2. **Study and take notes** on key concepts and how things work under the hood.
3. **Experiment**: build something small in `experiments/` to prove understanding.
4. **Reflect**: capture open questions, gaps, and lessons learned.

## Progress

- [ ] Week 01: LLM Fundamentals
- [ ] Week 02: Transformers
- [ ] Week 03: Inference & APIs
- [ ] Week 04: RAG
- [ ] Week 05: Open-Source Models
- [ ] Week 06: Vector Databases
- [ ] Week 07: AI Architecture
- [ ] Week 08: AI Agents
- [ ] Week 09: Docker
- [ ] Week 10: Kubernetes
- [ ] Week 11: vLLM
- [ ] Week 12: Observability

## Projects

Larger builds that tie several weeks together live in [projects/](./projects/). Ideas include:

- A RAG-powered chatbot over personal documents (weeks 01–06)
- A self-hosted open-source model served via vLLM on Kubernetes (weeks 05, 09–11)
- An agent with tool use, fully instrumented with metrics and tracing (weeks 08, 12)

## Notes

This is a personal learning repository. Notes are written for my own understanding and may contain mistakes; corrections and suggestions are welcome via issues.

## License

This repository is licensed under the [MIT License](./LICENSE).
