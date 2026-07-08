# Architecture Intent Compiler (AIC)

**Compile business intent into a deterministic architecture spec — before a single line of code is written.**

AIC is a model-agnostic **AI Skill**. Instead of letting a coding agent interpret
business language directly (and improvise architecture on the fly), AIC inserts a
compilation step: it turns a natural-language request into a concise
**Architecture Intent Specification (AIS)**. Your coding agent — Claude Code,
Codex, GPT, Gemini, Cursor, Windsurf — then implements *that*.

AIC **never** generates production code. Its only job is turning business
language into architecture-aware intent.

```
Business Request  →  [ AIC ]  →  Architecture Intent Spec (AIS)  →  Coding Agent  →  Code
```

## Why

The usual flow forces one model to do four jobs at once — understand the
business, infer the architecture, pick patterns, and emit code — which produces
inconsistent results. AIC splits the first three off into a deterministic,
reviewable artifact, so every coding agent starts from the *same* spec.

| Without AIC | With AIC |
|-------------|----------|
| Agent guesses architecture per request | Architecture fixed in a versioned Profile |
| Non-deterministic output | Same request + profile ⇒ same AIS |
| Business logic buried in generated code | Intent captured in a reviewable spec |
| Model-specific results | Any model produces the same AIS |

## Repository layout

| File | Purpose |
|------|---------|
| [`SKILL.md`](SKILL.md) | Skill entry point + operating instructions (Claude / Claude Code) |
| [`SYSTEM_PROMPT.md`](SYSTEM_PROMPT.md) | Model-agnostic system prompt — paste into any LLM |
| [`AIS_SCHEMA.md`](AIS_SCHEMA.md) | The AIS output grammar and validity rules |
| [`AIC_PROFILE.md`](AIC_PROFILE.md) | Architecture Profile template (your project's authoritative stack/rules) |
| [`examples/`](examples/) | Full input → output pairs |
| [`adapters/`](adapters/) | One-file install snippets per tool (Cursor, Windsurf, Codex, Gemini, generic) |

## Install (per tool)

Pick your tool — each is a 30-second copy-paste. Details in [`adapters/`](adapters/).

- **Claude Code** — drop [`.claude/skills/aic/`](.claude/skills/aic) into your repo, then run `/aic <request>`.
- **Claude (chat / API)** — set [`SYSTEM_PROMPT.md`](SYSTEM_PROMPT.md) as the system prompt.
- **Cursor** — copy [`adapters/cursor.md`](adapters/cursor.md) into `.cursor/rules/aic.mdc`.
- **Windsurf** — copy [`adapters/windsurf.md`](adapters/windsurf.md) into `.windsurfrules`.
- **Codex / `AGENTS.md`** — copy [`adapters/agents.md`](adapters/agents.md) into your `AGENTS.md`.
- **GPT / Gemini / any LLM** — paste [`SYSTEM_PROMPT.md`](SYSTEM_PROMPT.md) as the system message; see [`adapters/generic.md`](adapters/generic.md).

Then add an [`AIC_PROFILE.md`](AIC_PROFILE.md) to your project root and fill in your stack.

## 60-second example

**Request**

> When a customer completes payment, activate the subscription and send a welcome email.

**AIS output**

```
AIC_VERSION: 1.0

ACTION
ActivateSubscription

ACTORS
Customer

INPUT
PaymentId

OUTPUT
Subscription

SERVICES
PaymentService
SubscriptionService
NotificationService

ENTITIES
Payment
Subscription

DATABASE
Subscription

EVENTS
SubscriptionActivated

VALIDATIONS
PaymentApproved

PERMISSIONS
System

SIDE_EFFECTS
WelcomeEmail

ERRORS
PaymentNotFound
PaymentNotApproved

CONSTRAINTS
Transactional
Idempotent

NOTES
None
```

That block is what you hand to your coding agent. See [`examples/`](examples/) for more.

## Core principles

1. Never generate source code.
2. Never invent architecture.
3. Never assume project conventions.
4. Always produce deterministic output.
5. Prefer `UNKNOWN` over guessing.
6. Produce the smallest valid specification.
7. Output is architecture-oriented, not implementation-oriented.

## Roadmap

```
Business Request → AIC → AIS → Architecture Validator (planned) → Code Generator → Code
```

An **Architecture Validator** will statically check an AIS against a Profile
(e.g. "every state mutation emits an event", "no action bypasses a service")
before code generation.

## Contributing

New examples are the highest-leverage contribution: add an `input.md` +
`output.ais` pair under `examples/`, following [`AIS_SCHEMA.md`](AIS_SCHEMA.md).
Adapters for additional tools are welcome in `adapters/`.

## License

MIT — see [`LICENSE`](LICENSE).
