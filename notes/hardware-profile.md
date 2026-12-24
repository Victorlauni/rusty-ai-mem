# Hardware Profile & VRAM Budget

- **OS:** Dual-boot **Windows 11 (x64)** and **Linux (x64)**. Operational scripts are pure stdlib Python 3 (`scripts/suiai.py`) so the same workflows run identically on both OSes.
- **GPU:** NVIDIA GeForce RTX 4070 Ti (`12282 MiB` total VRAM; ~10.5–10.7 GB usable after Windows DWM/compositor overhead).
- **System RAM:** 32 GB.

## Hard VRAM Rule

1. The active LLM (`Qwen3.5-9B`, `Q5_K_M` GGUF) MUST stay **100% resident in VRAM** (`--n-gpu-layers 999`, `--no-mmap`). Never spill transformer layers to system RAM.
2. Context budget is pinned at `--ctx-size 16384` with quantized KV cache (`--cache-type-k q8_0 --cache-type-v q8_0`) and `--flash-attn on`.
3. `scripts/start_inference.py` enforces a free VRAM gate (`min_free_vram_mib: 9000`) before starting `llama-server`.
4. Embeddings (`nomic-embed-text-v1.5`), vector indexes (`SQLite FTS5` / `sqlite-vec`), and observability (`MLflow`) MUST run strictly on **CPU/RAM** (`CUDA_VISIBLE_DEVICES=""`, no GPU reservation in Docker Compose).
5. Offline training (`Unsloth` + `TRL` 4-bit QLoRA/DoRA) MUST NOT run concurrently with `llama-server`. Training scripts verify `127.0.0.1:8080` is stopped before allocating CUDA memory.
