# MatchCheck: Architecture & Engineering Overview

> An accuracy-first Vedic (Jyotish) astrology platform that pairs **deterministic astronomical computation** with **RAG-grounded language interpretation**.
>
> 🔗 **Live:** [matchcheck.xyz](https://matchcheck.xyz)

---

### About this repository

This is a **public showcase** of the system design and engineering decisions behind MatchCheck. The production application (including the RAG pipeline, the curated Jyotish knowledge corpus, prompt templates, and payment integration) lives in a **private repository** and is under active development. This repo exists so the architecture and technical choices can be reviewed without exposing proprietary work.

What you'll find here: the system design, the core engineering principle, the stack and the reasoning behind each choice, and the request lifecycle. What you won't find: source code, secrets, or the knowledge base itself.

---

## The problem this solves

Large language models are fluent but unreliable at **precise computation** and prone to **inventing domain rules** that sound authoritative. Astrology is a domain where both failure modes are fatal to trust: a planetary position must be exact to a fraction of a degree, and an interpretation must come from established texts rather than being confabulated on the spot.

MatchCheck is built on a strict separation that neutralizes both risks: **the math is never done by the model, and the model never invents rules.**

---

## System architecture

```mermaid
flowchart TD
    U([User Query]) --> API[NestJS Chat API<br/>Orchestration Layer]

    API --> ENG[Astro Engine<br/>Python · FastAPI · Swiss Ephemeris]
    API --> KB[Knowledge Base<br/>ChromaDB · RAG Retrieval]
    API --> LLM[OpenAI · mini model<br/>Interpretation Only]

    ENG -.->|deterministic kundali JSON| API
    KB  -.->|retrieved Jyotish rules| API
    LLM -.->|grounded explanation| API

    API --> R([Response to User])

    WEB[Next.js Web App<br/>SEO · Sanity CMS · Analytics] --> U
```

The system is split into four services, each chosen for what its runtime does best:

| Service | Stack | Responsibility |
|---|---|---|
| **astro-engine** | Python · FastAPI · Swiss Ephemeris | Deterministic chart computation, the single source of truth |
| **knowledge-base** | Python · FastAPI · ChromaDB · OpenAI `text-embedding-3-small` | RAG storage and semantic retrieval of Jyotish rules |
| **chat-api** | NestJS (TypeScript) | Orchestration: assembles chart data + retrieved rules + interpretation |
| **web** | Next.js · Sanity CMS · Firebase Analytics | Frontend, SEO-driven content, and product analytics |

---

## The core engineering principle

Three components, three non-overlapping jobs:

**1. The Astrology Engine is the Calculator (the truth).**
Swiss Ephemeris computes sidereal planetary positions, ascendant, houses, nakshatras, and dasha periods. These calculations are **deterministic and unit-tested** to a tolerance of **±0.05°**. The same birth data always yields the same chart, every time, independent of any model.

**2. The Knowledge Base is the Rulebook (the scripture).**
Interpretations are retrieved from a curated, chunked corpus of classical Jyotish rules via semantic search. The model can only explain what is retrieved; it cannot reach for rules that aren't grounded in the corpus.

**3. The LLM is the Interpreter (language only).**
The model never calculates a position and never invents a yoga. It receives the engine's structured output plus the retrieved rules, and its sole job is to render a grounded, readable explanation.

This separation is the whole credibility story. It means a class of LLM failure (hallucinated numbers and confabulated rules) is **architecturally impossible**, not merely discouraged by a prompt.

### Astrological configuration

Correctness in this domain depends on consistent conventions. The system is fixed to:

| Aspect | Choice |
|---|---|
| Zodiac | Sidereal |
| Ayanamsa | Lahiri (Chitrapaksha) |
| House System | Whole Sign |
| Dasha System | Vimshottari |
| Nakshatras | 27 |

---

## Request lifecycle

1. A user submits birth details (date, time, location) and a question through the Next.js frontend.
2. The **chat-api** orchestrator calls the **astro-engine**, which returns a complete, deterministic kundali as structured JSON: planetary positions, ascendant, Whole Sign houses, nakshatras with padas, and Vimshottari dasha periods.
3. The orchestrator queries the **knowledge base**, retrieving the Jyotish rules relevant to the chart and the question.
4. The chart JSON and the retrieved rules are passed to the **LLM**, which produces a grounded, non-predictive explanation.
5. The response is returned to the user. Page views and key chat/payment events are tracked via Firebase Analytics.

---

## Selected design decisions

**Polyglot by intent, not accident.** Python owns the scientific work (ephemeris math) and the retrieval layer (vector store, embedding orchestration via OpenAI `text-embedding-3-small`); NestJS owns orchestration and the typed API surface; Next.js owns the SEO-critical frontend. Each boundary is a clean service contract.

**Determinism as a first-class requirement.** Because chart computation is pure and tested to ±0.05°, the engine is independently verifiable: there's a CLI validation path for any birth input, and correctness doesn't depend on the non-deterministic part of the system.

**Guardrails as product policy, not afterthought.** The interpretation layer is explicitly constrained. It will explain yogas, dashas, and tendencies from retrieved knowledge, but it is forbidden from making absolute predictions, death predictions, or legal/financial guarantees, and from inventing rules. Responsible behavior is encoded at the boundary.

**Content-led growth built in.** The frontend is SEO-optimized (canonical handling, structured metadata) with a Sanity-CMS-backed blog, so content can scale without redeploys.

---

## Testing & evaluation

The interpretation layer is treated as software, not a black box. Quality is measured against a fixed benchmark rather than judged ad hoc.

**Benchmark set.** A curated set of 50 couple horoscopes serves as the evaluation corpus. Each chart's expected interpretation is grounded in the rules of the *Brihat Parashara Hora Shastra* (BPHS), the foundational classical Jyotish text the knowledge base is built from.

**Groundedness score.** Across this set, the system reached a 98% success rate, measured as agreement between its generated interpretation and the expected BPHS-derived outcome. This captures whether retrieval surfaces the correct rule and the model's explanation stays faithful to it, rather than any claim about predictive truth.

**Regression testing.** The full 50-couple set is re-run on every change to the prompt, retrieval, or corpus, so the score is confirmed to hold before a change ships. Evaluation is part of the development loop, not a one-time check.

---

## What's intentionally private

To keep the showcase honest about its boundaries, the following are **not** in this repository and remain proprietary:

- The RAG pipeline implementation (chunking, embedding, retrieval ranking)
- The curated Jyotish knowledge corpus
- Prompt templates and interpretation logic
- Payment, auth, and any keys or environment configuration

---

## Status

Live and in active development. The retrieval layer is the current focus of iteration.

## License

Documentation in this repository is provided for review. The MatchCheck application and its source code are proprietary; all rights reserved.
