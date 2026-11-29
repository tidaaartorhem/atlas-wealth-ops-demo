# Atlas — Wealth Ops agent concept demo

An interactive concept demo: one simulated day in a wealth management reconciliation team working alongside **Atlas**, an always-on AI agent that investigates breaks, drafts corrections and alerts, while people make every decision.

**Live demo:** https://tidaaartorhem.github.io/atlas-wealth-ops-demo/

All data is synthetic: fictional people, clients and securities. Not an official bank product.

## What it shows
- 11 scenes from 06:45 to 17:30: overnight feeds, morning brief, break investigation, human override, maker-checker, advisor assist, pattern-to-product, blocker radar, a prompt-injection fraud attempt, escalation and end-of-day digests
- Inspector views: agent loop, memory, permissions, outbox, event inbox, timers, audit trail, decisions, breaks, architecture
- Presenter tools: title and closing slides, captions, spotlight, Business/Technical views, speaker notes

## Live AI with an open-source model
Scenes 3 and 9 and "Ask Atlas" can run live on any OpenAI-compatible model server, e.g. Ollama:

```bash
ollama pull qwen2.5:7b
OLLAMA_ORIGINS="*" ollama serve
```

Open the demo, click **Live AI**, choose **Open-source model**, test the connection and turn it on. If the model is unavailable, the scripted version runs instead.

## Keys
`Space` play/pause · `→`/`←` step/back · `1`–`9`, `0` jump to scenes · `I` inspector · `B` audience · `C` captions · `S` spotlight · `L` live AI · `N` notes · `T` title slide
