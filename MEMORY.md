# AI Partner Memory (`suiai/memory`)

This separate Git repository stores durable, human-readable Markdown memory for the local proactive HITL-evolving AI partner.

## Purpose & Memory Hygiene Policy

- Keep entries concise, factual, dated, and easy for a human to review in `git diff`.
- **NEVER** store secrets, API tokens, passwords, session cookies, private keys, or personal credentials in this repository.
- All automated or agent-proposed memory changes MUST be written on a proposal branch (e.g., `memory/proposal-YYYY-MM-DD`) and merged into `main` only after human review.
- This repository is exposed to the agent via MCP (`Basic Memory` and the CPU-only hybrid retrieval index backed by `SQLite FTS5` / `sqlite-vec`).

## Hardware & Constraints

See [notes/hardware-profile.md](notes/hardware-profile.md) for full details.

- **Workstation:** Dual-boot Windows 11 (x64) + Linux (WSL2 + Docker available on Windows; native Docker + CUDA on Linux)
- **GPU:** NVIDIA GeForce RTX 4070 Ti (12 GB VRAM; ~10.5–10.7 GB usable after Windows DWM)
- **RAM:** 32 GB system RAM
- **VRAM Rule:** Keep the active LLM 100% in VRAM with zero layer spill to system RAM. Keep embeddings, vector indexes, and MLflow strictly on CPU/RAM.

## Operating & Safety Rules

See [notes/operating-rules.md](notes/operating-rules.md).

- Never commit directly to `main`.
- Never execute unapproved host shell commands.
- Never store secrets in Git or Markdown memory.
- Keep DeepSeek Harness Computer Use consent set to `DSH_CUA_CONSENT=elicit`.
- Pause for explicit confirmation before multi-GB weight downloads, `winget`, or admin installs.

## Architecture Decisions

See [notes/architecture-decisions.md](notes/architecture-decisions.md) for the pinned target stack covering inference, harness, memory/retrieval, sandboxed computer use, observability/versioning, and offline evolution.

## Active Projects

- **`suiai`** (sibling `agent/` and `memory/` Git repos): Local proactive HITL-evolving AI partner using cross-platform Python 3 tooling (`scripts/suiai.py`).

## Pending HITL Review Queue

- [ ] Phase 2 confirmation: install native CUDA `llama-server`, DeepSeek Harness (`dsh`), Python `uv` venvs, `dvc`, `basic-memory`, `promptfoo`, and download `Qwen3.5-9B-Q5_K_M.gguf` + `nomic-embed-text-v1.5`.
- [ ] Review and merge `bootstrap/phase1-scaffold` in both `suiai/memory` and `suiai/agent` into `main` after Phase 1 verification.
