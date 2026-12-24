# Security Rules - Codex Budget Model Router

**Stack:** Standalone agent skill + role profiles + charts (no server runtime).

## Rules
- Keep `SKILL.md` and `agents/` free of API keys, private account IDs, or internal-only URLs.
- Ensure routing rules never direct agents to send sensitive/private data to unverified or prompt-training free models.
- Validate links, formatting, zero em dashes, and run `secret_scan.py` before pushing.

## Verification
- Run `bash ~/.agents/workspace/scripts/trust-pyramid-verify.sh .` before claiming work done.
- Keep secrets out of git history; rotate immediately if ever exposed.
