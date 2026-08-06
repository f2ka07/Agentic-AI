# Agentic-AI — course starter

This is the **only** working tree for the course. Clone or unzip it. Do not invent your own folders.

```
Agentic-AI/
  apps/
    api/          # FastAPI agent API (later)
    workers/      # queue / GPU / render workers (later)
  infra/
    pulumi/       # Pulumi goes HERE (lesson 01 starts here)
  docs/           # notes
```

## Quick start

1. Clone or unzip this starter.
2. Open a terminal in `Agentic-AI`.
3. Confirm tools: `pulumi version`, `python --version`, `aws --version`.
4. Lesson 01: `cd infra\pulumi` then `pulumi new aws-python -y`.

Full setup notes: `../STUDENT-SETUP.md`.
