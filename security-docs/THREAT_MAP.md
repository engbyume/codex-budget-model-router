# Threat Map - Codex Budget Model Router

| Attack Surface | Where It Lives | Mitigation |
| --- | --- | --- |
| Routing sensitive data to training-enabled free models | Free-tier fallback rules in `SKILL.md` | Explicitly document ZDR / no-training checks and ban confirmed training endpoints. |
| Outdated model/pricing guidance causing cost spikes | Tier tables and `charts/` | Re-audit model pricing/limits regularly and mark dates clearly. |
| Unsafe permission escalation in agent profiles | `agents/` definitions | Keep least-privilege defaults and preserve user approval gates. |

## Penetration Testing / Verification
- Scope dynamic testing (e.g., Strix / `securitymaxxing`) only to owner-authorized local or staging environments before real users onboard.
