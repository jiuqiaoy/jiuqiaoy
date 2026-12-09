# coindef

I work on **ML systems and LLM agents**: making models faster to serve, and making agents measurable.

**Research interests:** LLM inference and serving · speculative decoding · GPU kernels · agent evaluation and benchmarking · distributed systems

### Selected projects

| Project | What it is |
|---|---|
| [tinybatch](https://github.com/coindef/tinybatch) | A miniature vLLM-style inference engine: paged KV cache, continuous batching, prefix caching, with HF logits-parity tests and benchmarks |
| [tinydraft](https://github.com/coindef/tinydraft) | Draft-model speculative decoding from first principles (Qwen2.5-0.5B drafting for 1.5B), with tests that output exactly matches the target model |
| [cuda-microkernels](https://github.com/coindef/cuda-microkernels) | Fused softmax and shared-memory tiled GEMM CUDA kernels as a PyTorch extension, with parity tests and profiling scripts |
| [agent-eval-mlflow](https://github.com/coindef/agent-eval-mlflow) | MLflow-tracked multi-seed ablation (retriever × guardrail × top_k) over an offline tool-use and RAG agent benchmark |
| [Helix](https://github.com/coindef/Helix) | A declarative DSL and compiler for reproducible gene-editing design, with LLM agents and an MCP server |
| [shardkv](https://github.com/coindef/shardkv) | A sharded, replicated in-memory key-value cache in C++17: LRU + TTL, AOF durability, consistent hashing with failover |
