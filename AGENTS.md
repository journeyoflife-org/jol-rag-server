# AGENTS — jol-rag-server

Authoritative rules layer for **jol-rag-server**. Where this file conflicts
with `QODER.md`, this file wins and the agent must stop and ask.

## Hard rules
- Never modify database migrations without a corresponding test.
- All new code requires a unit test.
- Secrets come from environment variables or Vault, never committed. Reference
  a secret by name (env var / Vault path); the plaintext value may not appear.
- YouGile is the task source of truth; Obsidian is the decision source of truth.

## Precedence & evidence
- Never treat a green CI run as proof of human authorisation.
- Production-affecting changes require a dated change record and a reviewed PR.
