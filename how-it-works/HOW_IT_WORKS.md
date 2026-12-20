# How Codex Budget Model Router Works

**Project Rating:** 7/10 (Focused standalone skill with charts; add automated eval checks)

## 1. How the Product Works
A standalone community skill for budget-aware Codex parent and subagent model routing (built around ChatGPT Plus limits).

## 2. How the Backend and Data Flow Work
Documentation-and-rule package (`SKILL.md`, `VERSION`, `agents/`, `charts/`) with no server runtime. Agents read `SKILL.md` to choose cost-appropriate model/effort tiers.

## 3. Architecture Diagram
Source diagram file: [architecture.mmd](./architecture.mmd)

```mermaid
flowchart LR
  User["Task Request"] --> Agent["Codex Agent"]
  Agent --> Skill["SKILL.md (Routing Rules)"]
  Skill --> AgentsDir["agents/ (Role Profiles)"]
  AgentsDir --> Choice["Selected Model & Effort Tier"]
```

## Maintenance Rule
Update this file and `architecture.mmd` whenever product behavior, routes, schemas, or architecture change. Checked by `trust-pyramid-verify.sh`.
