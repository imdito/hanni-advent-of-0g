# Hanni — Advent of 0G agent

Hanni is Dito's sempro (thesis proposal seminar) study-buddy agent, built during Advent of 0G (24–30 December 2026) on 0GM-2.0 with long-term memory. It answers Request 02: a tutor that remembers your progress.

What was built this week, door by door:
- Door I The Mailroom: first 0GM-2.0 call from code, agent named Hanni, Christmas wish saved to data/log.jsonl.
- Door II The Toy Factory: starter made ours — sempro study-buddy system prompt (agent.config.json), /drill (one Bab III thesis question at a time) and /count commands in src/chat.ts, real multi-turn chat logged to data/log.jsonl.
- Door III The Library: one multi-turn save over 65,536 tokens (chat log + two long documents) written to 0GM-2.0 memory.
- Door IV The Whispering Gallery: fresh session, no history — Hanni quoted the saved Christmas wish back with its date (src/ask.ts).
- Door V The Workbench: coding-agent memory with 0gm-memory; ask quoted saved decisions verbatim.
- Door VI The Reindeer Stables: custom tool add_sempro_drill_topic in src/tool.ts; Hanni added two sempro drill topics from what it remembers about the thesis (FastViT-T8 vs MobileNetV3-Small model comparison, and training strategy).
- Door VII The Sleigh Launch: this repo, plus a fresh-session ask on 30 December 2026 quoting the Christmas wish again.

Run it: copy .env.example to .env with your own pc.0g.ai API key (ZG_API_KEY), npm install, then npm run chat / npm run ask -- "What was my Christmas wish?" / npm run tool. Every request carries header X-0G-Source-Id: advent-of-0g. No API key, chat log, or personal data is included in this repo (.env and data/ are gitignored).
