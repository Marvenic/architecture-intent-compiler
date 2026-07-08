# Generic adapter (GPT, Gemini, or any LLM)

AIC is model-agnostic. Any chat or API model becomes an Architecture Intent
Compiler when given the system prompt.

## Chat UI (ChatGPT, Gemini, Claude, etc.)

1. Start a new conversation (or a Custom GPT / Gem / Project).
2. Paste the entire contents of [`../SYSTEM_PROMPT.md`](../SYSTEM_PROMPT.md) as the
   system instructions (or as the first message if no system field exists).
3. Optionally paste your [`AIC_PROFILE.md`](../AIC_PROFILE.md) so the compiler uses
   your real stack, roles, and constraint vocabulary.
4. Send business requests. Each reply is one AIS block.

## API (OpenAI / Gemini / Anthropic — same shape)

- System message = contents of [`../SYSTEM_PROMPT.md`](../SYSTEM_PROMPT.md).
- Optionally prepend the profile to the system message, delimited clearly, e.g.
  `--- ARCHITECTURE PROFILE ---` … `--- END PROFILE ---`.
- User message = the business request.
- Recommended sampling for determinism: temperature `0`, top_p `1`.
- Assistant message = the AIS block. Parse it with the grammar in
  [`../AIS_SCHEMA.md`](../AIS_SCHEMA.md) (section headers are ALL-CAPS lines; items
  are the lines beneath them).

## Validating output

An AIS is valid when: `AIC_VERSION:` is first; all 14 sections are present in
canonical order; empty sections carry a sentinel; and no source code / SQL / JSON /
prose appears. See [`../AIS_SCHEMA.md`](../AIS_SCHEMA.md) for the full rules.
