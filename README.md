# Gokul K

Software developer at Cooveb, working on applied AI and full-stack products. Outside work I run small experiments on LLM inference and interpretability on a 6 GB laptop GPU.

[Portfolio](https://portfoliogkr.netlify.app/) · [LinkedIn](https://www.linkedin.com/in/gokul-k-a1b74024b/)

## At Cooveb

- **AI Hotels:** conversational hotel search. It keeps travel constraints across turns, queries live hotel inventory and shows results on a map.
- **Cooveb Moments:** a mobile marketplace for celebrations and gifting, with bookings, invitations and RSVPs, plus an AI workflow that generates and edits event posters from listing details.

## Projects

| Project | What it is |
|---|---|
| [autonomous-security-lab-assistant](https://github.com/Gokul0912/autonomous-security-lab-assistant) | An MCP-style security assistant that is safe by default: JSON-RPC tool serving, guardrails checked before any network action, refusal of out-of-scope requests, audit logs and replayable run reports. [Live demo](https://gokul0912.github.io/autonomous-security-lab-assistant/) |
| [gst-invoice-extraction](https://github.com/Gokul0912/gst-invoice-extraction) | Reads HSN codes and line-item GST from invoice photos with a local vision model, and withholds lines it can't verify. On 25 synthetic photos (v0.1.0): 45 correct, 0 wrong, 44 withheld. |
| [rag-question-answering-api](https://github.com/Gokul0912/rag-question-answering-api) | FastAPI document Q&A: PDF chunking, Sentence Transformers embeddings, FAISS retrieval and local Ollama answers. |
| [veltrix](https://github.com/Gokul0912/veltrix) | Local code-review console that traces how a Git change spreads through a repo's dependencies and writes a review brief. [Live demo](https://gokul0912.github.io/veltrix/) |
| [resume-ats-optimizer](https://github.com/Gokul0912/resume-ats-optimizer) | Self-hosted resume tailoring with ATS checks, rewrites grounded in your own resume, and a guardrail against invented claims. |

## Research

| Project | Result |
|---|---|
| [long-context](https://github.com/Gokul0912/long-context) | On a 6 GB GPU, a 4-bit KV cache fits 3.7x more context than f16 at the same accuracy, and BM25 retrieval matched long-context answers with about 30x fewer tokens. [Write-up](https://github.com/Gokul0912/long-context/blob/main/docs/REPORT.md) |
| [ai-microscope](https://github.com/Gokul0912/ai-microscope) | Activation patching on Llama 3.2 3B, and paired NF4 vs int8 comparisons on the same questions. |
| [genesis](https://github.com/Gokul0912/genesis) | A program that proposes equations for an unknown system and picks the experiment that best tells them apart. |

**Tools:** Python, FastAPI, PyTorch, transformers, llama.cpp, FAISS, Ollama, TypeScript, Node.js, Next.js, PostgreSQL, Supabase.
