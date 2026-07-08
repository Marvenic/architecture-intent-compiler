# Adapters

One-file install snippets that wire AIC into a specific tool. Every adapter is a
thin shim: it points the tool at [`../SYSTEM_PROMPT.md`](../SYSTEM_PROMPT.md),
[`../AIS_SCHEMA.md`](../AIS_SCHEMA.md), and (optionally) a project
[`AIC_PROFILE.md`](../AIC_PROFILE.md).

| Tool | File | Install target |
|------|------|----------------|
| Claude Code | [`../.claude/skills/aic/`](../.claude/skills/aic) | copy into your repo, run `/aic` |
| Claude (chat/API) | [`../SYSTEM_PROMPT.md`](../SYSTEM_PROMPT.md) | system prompt |
| Cursor | [`cursor.md`](cursor.md) | `.cursor/rules/aic.mdc` |
| Windsurf | [`windsurf.md`](windsurf.md) | `.windsurfrules` |
| Codex / AGENTS.md | [`agents.md`](agents.md) | `AGENTS.md` |
| GPT / Gemini / any LLM | [`generic.md`](generic.md) | system message |

The behavioral contract is identical across all of them — only the delivery
mechanism differs. If your tool loads a rules/instructions file, put the system
prompt there; otherwise paste it as the system message at the start of the session.
