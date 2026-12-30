# AI Terminology

Last Updated: 2026-12-30 01:56:07

- **Safety Cases:** A formal, documented methodology comprising structured arguments and evidence demonstrating that a high-risk system (such as a frontier AI training run) is safe to operate or proceed.
- **LoRA (Low-Rank Adaptation) Adapter:** A parameter-efficient fine-tuning technique that freezes existing foundation model weights and injects small, trainable rank decomposition matrices, reducing memory requirements for customization.
- **Speculative Drafter (DFlash2):** A lightweight auxiliary model running alongside a primary LLM to predict draft tokens in advance, speeding up generation without sacrificing output quality.
- **Agentic Control:** System architectures where an AI autonomously plans, reasons, and executes multi-step sequences of actions (such as guiding physical robots or executing code) based on goal-oriented prompts.
- **Model Switching / Dynamic Routing:** The practice of using a fast, cheap router model to evaluate incoming prompts and direct them to the most cost-effective model capable of handling the request.
- **vLLM:** An open-source, high-throughput LLM serving engine designed to optimize memory management and speed up real-time inference execution.