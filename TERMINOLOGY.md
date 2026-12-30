# AI Terminology

Last Updated: 2026-12-30 23:45:48

- **Safety Case:** A structured, evidence-based document demonstrating that a complex, high-risk system (like a frontier AI model) will operate safely under defined conditions before training or release.
- **Multi-Agent Systems:** AI architectures where multiple independent AI agents communicate, negotiate, and collaborate to solve complex, multi-step tasks.
- **Drafter (Speculative Decoding):** A smaller, hyper-fast model used to quickly draft candidate tokens, which are then verified in parallel by a larger model, significantly accelerating overall output generation.
- **LoRA (Low-Rank Adaptation):** A parameter-efficient fine-tuning (PEFT) technique that updates a tiny fraction of an AI model's weights, making customization significantly faster and cheaper.
- **Model Router / Switcher:** An architectural layer that inspects an incoming user request and routes it to the most efficient model available (e.g., sending basic queries to a fast small model and complex prompts to a frontier model).
- **vLLM:** An open-source framework optimized for serving Large Language Models with high throughput, low latency, and memory-efficient token management.