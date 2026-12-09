# Jiuqiao Yu

AI Engineer at **Klaviyo**, working on the customer agent. Previously studied at **NYU** and **UC Berkeley**.

I work on **LLM agents and ML systems**: the harnesses agents run in, how they can improve themselves, and making models faster to serve.

**Research interests:** agent harnesses · recursive self-improvement (RSI) · LLM inference and serving · speculative decoding · GPU kernels · agent evaluation

### Selected projects

| Project | What it is |
|---|---|
| [tinybatch](https://github.com/jiuqiaoy/tinybatch) | A miniature vLLM-style inference engine: paged KV cache, continuous batching, prefix caching, with HF logits-parity tests and benchmarks |
| [tinydraft](https://github.com/jiuqiaoy/tinydraft) | Draft-model speculative decoding from first principles (Qwen2.5-0.5B drafting for 1.5B), with tests that output exactly matches the target model |
| [cuda-microkernels](https://github.com/jiuqiaoy/cuda-microkernels) | Fused softmax and shared-memory tiled GEMM CUDA kernels as a PyTorch extension, with parity tests and profiling scripts |
| [agent-eval-mlflow](https://github.com/jiuqiaoy/agent-eval-mlflow) | MLflow-tracked multi-seed ablation (retriever × guardrail × top_k) over an offline tool-use and RAG agent benchmark |
| [Helix](https://github.com/jiuqiaoy/Helix) | A declarative DSL and compiler for reproducible gene-editing design, with LLM agents and an MCP server |
| [shardkv](https://github.com/jiuqiaoy/shardkv) | A sharded, replicated in-memory key-value cache in C++17: LRU + TTL, AOF durability, consistent hashing with failover |
