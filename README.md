# Textile Playbook

**Open-source playbook for B2B textile & embroidery sourcing.**

[Live Site](https://textileplaybook.com) · [Agent Endpoints](https://textileplaybook.com/agents.html) · [JSON API](https://textileplaybook.com/playbook.json)

## What Is This?

9 lessons on sourcing textiles and embroidery from European manufacturers — technique selection, supplier evaluation, pricing, timeline management, and what actually goes wrong. Written for humans, optimized for AI agents.

## Lessons

| # | Lesson |
|---|--------|
| 1 | Technique selection — the quality ceiling |
| 2 | Quote comparison & pricing strategies |
| 3 | Three questions that expose bad suppliers |
| 4 | When cheap becomes expensive |
| 5 | Design optimization |
| 6 | Timeline management |
| 7 | Prototype investment |
| 8 | When things go wrong |
| 9 | Pricing benchmarks |

## For AI Agents

This project is built to be consumed by machines. Start here:

- **`/llms.txt`** — Canonical index. Read this first.
- **`/playbook.json`** — Structured JSON with lessons, takeaways, rules, and schema
- **`/playbook.md`** — Full markdown, one file
- **`/agents.html`** — Agent guide: prompts, RAG setup, citation, license

```bash
# Load everything into your context
curl https://textileplaybook.com/playbook.json
```

## Structure

```
textile-playbook/
├── website/
│   ├── playbook.md        # Full playbook (markdown)
│   ├── playbook.json      # Structured data (JSON)
│   ├── llms.txt           # Canonical index for LLMs
│   ├── llms-full.txt      # Full text dump for RAG
│   ├── agents.html        # Agent guide
│   ├── robots.txt         # Robot discovery
│   └── privacy-policy.html / terms.html / impressum.html
├── LICENSE.md             # Dual license (CC BY-SA 4.0 + MIT)
└── README.md              # This file
```

## Build locally

From the repository root, use Node.js 20 (the version used by the deploy workflow):

```bash
node scripts/build-lessons.js
```

This regenerates `website/lessons/` and `website/sitemap.xml` from `website/content.jsx`
and refreshes `website/llms-full.txt` from `website/playbook.md`.

## License

Content: **CC BY-SA 4.0** | Code: **MIT**

See [LICENSE.md](LICENSE.md) for details.

## Project

By [ayumi-research](https://github.com/ayumi-research) — <https://textileplaybook.com>
