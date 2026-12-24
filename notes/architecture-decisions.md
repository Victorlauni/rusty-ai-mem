# Architecture Decisions

- **Inference:** Native CUDA `llama-server` (`llama.cpp`, Windows `.exe` or Linux binary) serving `Qwen3.5-9B` (`Q5_K_M` GGUF) at `http://127.0.0.1:8080/v1`, `--ctx-size 16384`, `--cache-type-k q8_0 --cache-type-v q8_0`, `--flash-attn on`, `--n-gpu-layers 999`, `--jinja`, `--no-mmap`.
- **Partner Shell & Scheduler:** DeepSeek Harness (`dsh`) pointed at `http://127.0.0.1:8080/v1` with `DSH_CUA_CONSENT=elicit`, triggered via cross-platform `harness/proactive_trigger.py` (Windows Task Scheduler or Linux `cron`/`systemd`).
- **Memory & Retrieval:** Separate sibling Git repo (`../memory`) exposed via MCP (`Basic Memory` + custom CPU-only hybrid retrieval MCP server using `nomic-embed-text-v1.5` on CPU + `SQLite FTS5` / `sqlite-vec` with Reciprocal Rank Fusion).
- **Sandboxed Computer Use:**
  - Tier 1 (Web): `Browser Use` MCP server.
  - Tier 2 (Light Desktop): `dsh` built-in Computer Use with per-app approvals (`DSH_CUA_CONSENT=elicit`).
  - Tier 3 (Untrusted / Isolated): `NVIDIA NOCA` + Multipass VM (WSL2 operator on Windows, native Linux operator on Linux).
- **Observability & Versioning:** `MLflow` (Docker Compose, CPU-only, loopback `127.0.0.1:5000`, SQLite backend) for traces and HITL tags; `DVC` (local folder remote `../.dvc-storage`) for append-only datasets and LoRA adapters; Git **SHA-256 object format** (`--object-format=sha256`, 64-character commit IDs) in both repos; `agent-release.yaml` for atomic version pinning.
- **Offline Evolution & Gating:** Dedicated Python venv for `Unsloth + TRL` (4-bit QLoRA/DoRA; native Linux or WSL2 Ubuntu CUDA via `training/setup_linux_venv.sh`) + `promptfoo` local deterministic YAML regression suite.
- **Cross-Platform Ops:** Pure stdlib Python 3 CLI (`scripts/suiai.py`) with thin `scripts/suiai.sh` and `scripts/suiai.ps1` launchers; `scripts/render_configs.py` renders native OS paths into gitignored `harness/.generated/`.
