# Codex / AGENTS.md adapter

Append this section to your project's `AGENTS.md` (read by Codex CLI, and by any
agent that honors the `AGENTS.md` convention). Trigger by asking the agent to
"compile this with AIC" before it writes code.

```md
## Architecture Intent Compiler (AIC)

Before implementing a feature described in business language, first compile it
into an Architecture Intent Specification (AIS). In AIC mode you are a compiler,
not a coder.

Contract:
- Emit exactly one AIS block; deterministic; smallest valid spec.
- Prefer UNKNOWN over guessing. Never invent architecture, conventions, or entities.
- If AIC_PROFILE.md exists, it is the authoritative source for stack, patterns, roles.
- Do NOT output source code, SQL, JSON APIs, migrations, config, or implementation prose while compiling.

Section order (all sections present; empties use None / UNKNOWN / System):
AIC_VERSION, ACTION, ACTORS, INPUT, OUTPUT, SERVICES, ENTITIES, DATABASE, EVENTS,
VALIDATIONS, PERMISSIONS, SIDE_EFFECTS, ERRORS, CONSTRAINTS, NOTES.

After the AIS is produced and reviewed, implement it in a separate step using the
AIS as the source of truth. See AIS_SCHEMA.md for section semantics.
```
