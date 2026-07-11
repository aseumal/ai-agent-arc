# AI Agent Arc

**Production-grade agent engineering across different paradigms.**

AI Agent Arc is the engineering identity of Anthony Seumal — a deliberate multi-framework series answering one question in different settings: *how do you build AI agent systems that are not just powerful, but observable, governable, and trustworthy in production?*

Each project pairs a real agentic architecture (supervisor routing, hierarchical crews, RL-trained policies, LangGraph state machines) with the production concerns that actually matter: evaluation, guardrails, human-in-the-loop review, and honest engineering writeups when something doesn't work the first time.

---

## Projects

### 🛡️ [Aegis AgentOps](https://github.com/aseumal/Aegis-AgentOps)
**AI Governance & Observability Platform**

Enterprise-grade platform that monitors, evaluates, and governs AI agents in production. Auto-scores every agent run across 8 quality dimensions, detects 10 guardrail violation patterns, and routes high-stakes decisions to a human approval queue. Live integration with CoreAssist AI — real LangGraph agent runs appear in Aegis in real time.

[→ Code](https://github.com/aseumal/Aegis-AgentOps)

### 📚 [CoreAssist AI](https://github.com/aseumal/CoreAssist-v2)
**LangGraph Multi-Agent Customer Support System**

Production customer support agent for Cambridge University Press & Assessment. Supervisor-routed pipeline with three specialist agents: Knowledge (FAISS+BM25 hybrid RAG + Cohere Rerank), Account (Text-to-SQL), and Escalation (ticket management), behind a 3-layer output guard. Monitored live by Aegis.

[→ Code](https://github.com/aseumal/CoreAssist-v2)

### 🔬 [QualityGuard AI](https://github.com/aseumal/qualityguard)
**CrewAI Hierarchical Crew for AI Test Prioritization**

Multi-agent system using a hierarchical CrewAI crew to automate software test prioritization with the VRTQ (Value, Risk, Time, Quality) framework. A manager agent delegates to specialist sub-agents for risk scoring, coverage analysis, and prioritization decisions.

[→ Code](https://github.com/aseumal/qualityguard)

### 🗂️ [DataGovern AI](https://github.com/aseumal/datagovern-ai)
**Agentic Data Governance & Quality Review Platform**

Six specialized agents — profiler, PII detection with LLM confidence re-check, policy matching, risk scoring, remediation, reporting — wired as a real LangGraph state machine with a human-in-the-loop approval gate that pauses execution for data-steward review on high-risk datasets.

[→ Code](https://github.com/aseumal/datagovern-ai)

### 🧪 [VRTQ-RL](https://github.com/aseumal/vrtq-rl)
**Reinforcement Learning for Test Prioritization, with Genuine Multi-Agent Negotiation**

Extends QualityGuard AI's VRTQ framework with PPO reinforcement learning. First training run scored worse than random on fault detection — root-caused to four distinct issues, fixed each, and validated honestly across a 5-seed evaluation sweep. Adds an opt-in AutoGen layer where a Supervisor agent and a Critic agent genuinely negotiate over real tool calls.

[→ Code](https://github.com/aseumal/vrtq-rl)

---

## Engineering themes

- Multi-agent orchestration (LangGraph, CrewAI, AutoGen)
- AI governance and observability
- Human-in-the-loop review gates
- RAG and hybrid retrieval
- Reinforcement learning for agentic decision-making
- Honest evaluation — precision/recall harnesses, 5-seed sweeps, regression tests over green checkmarks

---

## Companion identity

For the research side of this work — complex systems, emergence, computational social science — see [Emergence Lab](https://github.com/aseumal/emergence-lab).
