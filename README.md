# forgrok

Personal knowledge base and working repository for collaboration with Grok, local agents (Withnail / Hermes), and high-protein source material.

The knowledge base is called **Tsuioku** (追憶 — recollection). This GitHub repository is the remote mirror. The canonical working copy lives on the T470s (`st-pancras-station`) at `~/local-side/`; the X230 is a second working copy that pulls from here.

## Quick orientation

- **[STRUCTURE.md](STRUCTURE.md)** — authoritative directory map and design principles
- **[STATUS.md](STATUS.md)** — living operational snapshot
- **[BOOT.md](BOOT.md)** — session-start instructions for Grok
- **[08-skills/](08-skills/)** — executable processes (Voight-Kampff, node creation, GitHub inspection, …)

`ZHO-SCHEMA.md` is a historical compiler schema from the pre-renumbering `groki/` layout. It is not the current directory map.

### Main areas

| Path | Purpose |
|------|---------|
| `00-inbox/` | Temporary staging only |
| `00-meta/` | Startup and naming conventions |
| `01-core/` | Stable knowledge, memory protocols, ZHO doctrine |
| `02-infrastructure/` | Hermes-pi, Emacs helpers, hardware, tools, procedures |
| `03-knowledge/` | Non-project slices (transcripts) |
| `03-projects/` | Active projects (Withnail, AI Agent Consulting, Tarot Today, …) |
| `04-sources/` | Curated high-protein external content |
| `06-raw/` | Unprocessed material |
| `07-sessions/` | Session exports and VK summaries |
| `08-skills/` | Reusable skill nodes |
| `99-archive/` | Superseded or low-value material |

## Working copy

Changes are made on the T470s canonical copy, committed in small logical units, and pushed here.

## Related systems

- **Withnail** — autonomous CEO/COO agent running on hermes-pi (local model + SOUL.md)
- **Hermes Agent** — local agent framework (Ollama + Telegram gateway)
- **org-roam** — primary personal knowledge graph tooling
- **Skill System** — executable processes under `08-skills/`
