<h1><img src="assets/hero.svg" width="100%" alt="Jashanprit Singh, AI Engineer" /></h1>

I’m **Jashanprit Singh**, an AI engineer and B.Tech CSE student (class of 2027). I build voice agents for calls in Hindi and English, multi-agent systems with MCP, and software that routes and schedules LLM requests.

**[Portfolio](https://jashan-ai-sys.github.io/)** · [LinkedIn](https://www.linkedin.com/in/jashanprit-singh-) · [Email](mailto:singhjashanprit86@gmail.com)

## Featured projects

### [Dunning Agent](https://github.com/Jashan-ai-sys/dunning-agent)

When a subscription payment fails, the agent can call the customer in Hindi and send a payment link during the call. On one production call, I measured **about 1.13 seconds** between the customer’s last word and the agent’s reply.

*Razorpay AI Buildathon* · `Pipecat` `Twilio` `Gemini` `MCP` `Cloud Run`

<details>
<summary><strong>Call latency and safeguards</strong></summary>

The agent runs on Cloud Run. In the logs from that call on September 4, 2026, the longest median wait was **0.553 seconds** for Gemini’s first token. The stages overlap, so their medians don’t add up to the total.

<img src="assets/voice-latency.svg" width="100%" alt="Median times by stage on one Hindi call. Speech recognition took 0.396 s to first byte, turn detection 0.173 s, Gemini 0.553 s to first token and speech synthesis 0.209 s to first audio." />

- The **conversation graph** limits which step the model can choose next.
- The **MCP tools** take no arguments. The server supplies the case ID, so the model can’t select another customer’s case.
- **PostgreSQL row locks** keep two workers from claiming the same case at once. A concurrency test checks this with `FOR UPDATE SKIP LOCKED`.

The agent can also send a mandate reauthorisation link. The project documents [a Razorpay account setting that prevents the page from opening](https://github.com/Jashan-ai-sys/dunning-agent#known-gaps).

</details>

### [Inference Gateway](https://github.com/Jashan-ai-sys/inference-gateway)

I built an OpenAI-compatible gateway that routes requests between vLLM and hosted APIs. If a local GPU is too busy to meet a request’s deadline, the router can send it to a hosted model.

*In progress* · `vLLM` `FastAPI` `Prometheus`

<details>
<summary><strong>Routing and scheduling</strong></summary>

The scheduler tells the router how long a request would wait in each queue. The router uses that estimate to predict time to first token and weighs it against cost and quality. The scheduler balances deadlines, fair access across tenants and available KV cache.

```mermaid
flowchart TD
    A[Chat completion request] --> R[Router selects a backend]
    R --> S[Scheduler estimates wait time]
    S -.-> R
    S --> D[Streaming dispatcher]
    D --> V[Local vLLM]
    D --> H[Hosted API]
```

The dispatcher handles backpressure and uses a circuit breaker. The gateway tracks latency and polls vLLM for load and cache usage. The design pairs local Qwen3 models (1.7B and 8B-AWQ) with Groq and Gemini as hosted options.

I tested the [gateway core](https://github.com/Jashan-ai-sys/inference-gateway/pull/1) against a simulator. The [benchmark plan](https://github.com/Jashan-ai-sys/inference-gateway/blob/main/docs/superpowers/specs/2026-10-19-inference-gateway-design.md) covers six scheduling strategies, including FIFO, vLLM priority scheduling and separate replica pools, on an AWS L4 GPU provisioned with Terraform.

</details>

### [ShopWave Multi-Agent Support](https://github.com/Jashan-ai-sys/ShopWave-MultiAgent-Customer-Support-System)

ShopWave checks each support ticket for risk. Agents plan and validate the next steps, run tools through MCP and draft a reply. If a tool fails, the agents can revise the plan or send the ticket to a dead-letter queue.

*Ksolves Agentic AI Hackathon* · `Python` `Gemini` `MCP`

## More projects

**[AI Sales Call Intelligence](https://github.com/Jashan-ai-sys/AI-Sales-Call-Intelligence-System)** turns call recordings into transcripts with Whisper and coaching notes with Llama 3.3. It tracks intent, sentiment, objections and turning points, and uses ChromaDB for RAG search across past calls.

**[PharmaConnect](https://github.com/Jashan-ai-sys/pharmaconnect-prototype)** is a pharmacy point-of-sale prototype with role-based access, built for the Centific Hackathon. Each sale updates billing and stock in one transaction, using the earliest-expiring batches first (FEFO). If a drug is out of stock, AI suggests a substitute for the pharmacist to approve.

**[Agentic Honey-Pot](https://github.com/Jashan-ai-sys/Agentic-Honey-Pot-for-Scam-Detection-Intelligence-Extraction)** flags scam messages by keyword, replies in character and extracts UPI IDs, URLs and phone numbers for reporting. Built with FastAPI for the GUVI Hackathon.

<details>
<summary><strong>Three more repositories</strong></summary>

- [Portfolio source](https://github.com/Jashan-ai-sys/Jashan-ai-sys.github.io) — My freelance site, built with React, Tailwind CSS and Three.js.
- [LeetCode → GitHub](https://github.com/Jashan-ai-sys/LeetCode-to-GitHub-Automation) — Syncs accepted submissions to GitHub and sorts them by difficulty.
- [Telecom Revenue Analysis](https://github.com/Jashan-ai-sys/Telecom-Customer-Billing-and-Revenue-Analysis) — Explores revenue drivers, service bundles and outliers using hypothesis tests, pandas, SciPy and statsmodels.

</details>

## Tools I use

- **Voice** · Pipecat, Twilio, Whisper, speech recognition, speech synthesis and voice activity detection
- **Models and agents** · PyTorch, Hugging Face, vLLM, LangChain, LlamaIndex, MCP, RAG, FAISS
- **Backend** · Python, FastAPI, Django, SQLAlchemy, JWT, PostgreSQL, MySQL, C++, TypeScript
- **Infrastructure** · AWS, Bedrock, Google Cloud, Docker, Terraform, Prometheus, GitHub Actions
- **ML and data** · TensorFlow, scikit-learn, spaCy, pandas, NumPy

## Contact

My [freelance portfolio](https://jashan-ai-sys.github.io/) covers voice agents, chatbots and automation, with case studies and contact details.

**[singhjashanprit86@gmail.com](mailto:singhjashanprit86@gmail.com)**<br />
[Connect on LinkedIn](https://www.linkedin.com/in/jashanprit-singh-)

<details>
<summary>View profile artwork at full size</summary>

- [Live call card](assets/hero.svg)
- [Call latency chart](assets/voice-latency.svg)
- [Original terminal animation](assets/terminal.svg)

</details>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Jashan-ai-sys/Jashan-ai-sys/output/snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Jashan-ai-sys/Jashan-ai-sys/output/snake.svg" />
  <img src="https://raw.githubusercontent.com/Jashan-ai-sys/Jashan-ai-sys/output/snake-dark.svg" width="100%" alt="Animated snake tracing my GitHub contributions" />
</picture>
