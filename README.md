# Atlas — Wealth Ops agent concept demo

An interactive concept demo: one simulated day in a wealth management reconciliation team working alongside **Atlas**, an always-on AI agent that investigates breaks, drafts corrections and alerts, while people make every decision.

**Live demo:** https://tidaaartorhem.github.io/atlas-wealth-ops-demo/

All data is synthetic: fictional people, clients and securities. Not an official bank product.

## What it shows
One problem, followed end to end in six steps, from signal to fix:

1. **A problem surfaces**: overnight files land; Atlas writes the morning brief and flags a break that reached a client statement. The lead assigns it.
2. **Investigate**: the analyst asks Atlas; it finds the cause (an unbooked 2-for-1 split) with cited evidence.
3. **Fix it with maker-checker**: Atlas drafts the correction but cannot approve it; the analyst submits and the lead approves.
4. **Turn it into a product issue**: Atlas finds 23 similar breaks and drafts a PRD and tickets; the product manager sets the scope.
5. **Unblock the other team**: Atlas spots a cross-team dependency early and drafts the ask; the teams agree and the decision is logged.
6. **Close the loop**: ops, leads and product each get the update; the break is closed and the root cause is on the roadmap.

Inspector views show how it works: agent loop, memory, permissions, outbox, event inbox, timers, plus audit trail, decisions, breaks and architecture. Presenter tools: title and closing slides, captions, spotlight, Business/Technical views, speaker notes.

## Live AI with an open-source model
Scenes 3 and 9 and "Ask Atlas" can run on a live open-source model. Click **Live AI** and pick an engine:

1. **Built-in open-source model (default)**: runs in the browser via [WebLLM](https://github.com/mlc-ai/web-llm). No server or account. Choose Qwen2.5 3B, Qwen2.5 1.5B or Llama 3.2 3B; it downloads once (about 1–2 GB), is cached, then works offline. Needs Chrome or Edge with WebGPU. Load it before presenting.
2. **Open-source model server**: any OpenAI-compatible endpoint on your machine, e.g. Ollama:

   ```bash
   ollama pull qwen2.5:7b
   OLLAMA_ORIGINS="*" ollama serve
   ```
3. **Claude**: only inside the claude.ai-hosted version.

If a model fails or gets stuck, the scripted version runs instead.

## Keys
`Space` play, pause or continue · `G` guided pauses on/off · `→`/`←` step/back · `1`–`6` jump to steps · `I` inspector · `B` audience · `C` captions · `S` spotlight · `L` live AI · `N` notes · `T` title slide
