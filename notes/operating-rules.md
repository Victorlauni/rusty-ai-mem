# Operating & Safety Rules

These constraints are enforced across prompts, Git hooks, MCP tools, and operational scripts.

## Non-Negotiable Rules

1. **No Direct Commits to `main`:** Both `suiai/agent` and `suiai/memory` enforce a `.githooks/pre-commit` hook that blocks direct commits to `main`. Work on feature or proposal branches (e.g., `memory/proposal-YYYY-MM-DD`) and require human review to merge.
2. **No Unapproved Host Shell Commands:** The agent proposes exact PowerShell/CLI commands with their expected effect and waits for explicit human approval before executing host-modifying actions.
3. **No Secrets in Git or Markdown Memory:** Never commit `.env`, private keys, certificates, API tokens, or credentials. Both Git hooks and `memory_mcp_server.py` (`memory_propose_note`) block secret patterns. Store secrets only in untracked `.env` files or a secret manager.
4. **Per-App Computer Use Consent:** Keep `DSH_CUA_CONSENT=elicit` so Windows 11 desktop automation prompts for per-app human approval.
5. **Confirm Heavy Operations:** Pause for explicit confirmation before downloading multi-GB model weights, running `winget`, or performing admin-level installs.
6. **Phased Progression:** Complete and verify each phase in order before starting the next.

## Promotion & Evolution Gate

- Both `suiai/agent` and `suiai/memory` use Git's **SHA-256 object format** (`git init --object-format=sha256`, 64-character object IDs).
- Append-only datasets (`datasets/sft/`, `datasets/dpo/`) are tracked by DVC, never committed raw to Git.
- LoRA adapters are only promoted via `scripts/promote_release.py` after passing the `promptfoo` regression suite (`min_pass_rate: 0.90`).
- `agent-release.yaml` atomically pins base model SHA-256, adapter SHA-256, prompt/skill SHA-256, dataset DVC pointers, and `suiai/memory` commit SHA.
