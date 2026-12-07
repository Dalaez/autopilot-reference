# Datalaria Autopilot & RAG Copilot Reference (MIT)

Public educational reference repository accompanying the bilingual engineering series on **[Datalaria](https://datalaria.com)** (*AI Agents & Content Autopilot + Algolia RAG Copilot*).

Repositorio público de referencia educativa que acompaña a la serie técnica bilingüe en **[Datalaria](https://datalaria.com)** (*Agentes de IA, Autopilot Editorial y Copilot RAG con Algolia*).

> **Architecture Note (Open-Core · ADR-040):** This repository contains strictly the MIT-licensed educational modules referenced in the blog series (`autopilot/`, `scripts/algolia_sync.py`, `netlify/functions/agent-chat.js`, and `layouts/partials/algolia-agent.html`). Commercial decision packs, executive toolkits, and multi-agent operating systems live separately at [datalaria.com/en/resources/](https://datalaria.com/en/resources/).

---

## Included Modules / Módulos Incluidos

| Path | Role | Series Reference |
| :--- | :--- | :--- |
| `autopilot/src/` | Deterministic editorial orchestrator, Gemini copy generator (`brain.py`), social/newsletter managers, canonical Markdown syndicator, and 24h wave scheduler. | [EN Part 2](https://datalaria.com/en/posts/ai_agents_part2/) · [ES Parte 2](https://datalaria.com/es/posts/ia_agents_part2/) |
| `autopilot/tests/` | Offline `pytest` suite with mocked API clients and quality gates. | [EN Part 7](https://datalaria.com/en/posts/ai_agents_part7/) · [ES Parte 7](https://datalaria.com/es/posts/ia_agents_part7/) |
| `scripts/algolia_sync.py` | Hugo Markdown-to-Algolia RAG indexer (`--dry-run` supported). | [EN Part 8](https://datalaria.com/en/posts/ai_agents_part8/) · [ES Parte 8](https://datalaria.com/es/posts/ia_agents_part8/) |
| `netlify/functions/agent-chat.js` | Stateless Netlify Function proxy for Algolia Agent Studio completions. | [EN Part 8](https://datalaria.com/en/posts/ai_agents_part8/) · [ES Parte 8](https://datalaria.com/es/posts/ia_agents_part8/) |
| `layouts/partials/algolia-agent.html` | Floating Hugo chat widget connecting to the serverless proxy. | [EN Part 8](https://datalaria.com/en/posts/ai_agents_part8/) · [ES Parte 8](https://datalaria.com/es/posts/ia_agents_part8/) |

---

## Quick Start (Local & Offline Tests)

```bash
python -m venv .venv
# Linux/macOS: source .venv/bin/activate
# Windows PowerShell: .venv\Scripts\Activate.ps1
pip install -r autopilot/requirements.txt
python -m pytest autopilot/tests -v
```

### Required Environment Variables (Never Commit `.env`)

- **Autopilot:** `GEMINI_API_KEY` (or `GOOGLE_API_KEY`), `DEVTO_API_KEY`, `CODERLEGION_API_KEY`, `BREVO_API_KEY`, `LINKEDIN_ACCESS_TOKEN`, `LINKEDIN_CLIENT_ID`, `LINKEDIN_CLIENT_SECRET`, `LINKEDIN_REFRESH_TOKEN`, `LINKEDIN_COMPANY_ID`
- **Algolia RAG Copilot:** `ALGOLIA_APP_ID`, `ALGOLIA_WRITE_API_KEY`, `ALGOLIA_SEARCH_API_KEY`, `ALGOLIA_AGENT_ID`, `ALGOLIA_INDEX_NAME`

---

## License

Licensed under the [MIT License](./LICENSE).
