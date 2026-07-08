# Architecture Intent Specification (AIS) — Schema v1.0

The AIS is a plain-text, line-oriented format. It is intentionally not JSON or
YAML: it must be trivially readable by humans and by any LLM, and it must
diff cleanly in version control.

## Document shape

```
AIC_VERSION: <semver>      # required header, exactly one, first non-blank line

<SECTION>
<item>
<item>
                            # one blank line separates sections
<SECTION>
<item>
```

- A **section header** is an ALL-CAPS keyword alone on its line.
- Section **items** are the non-blank lines beneath a header, one value per line.
- Sections appear in the **canonical order** below. Do not reorder.
- Sentinel values: `UNKNOWN` (information not derivable) and `None` (section
  genuinely empty). Use `System` for `PERMISSIONS` when no human role is involved.

## Canonical section order

| # | Section | Cardinality | Empty sentinel | Meaning |
|---|---------|-------------|----------------|---------|
| — | `AIC_VERSION:` | exactly 1 | — | Spec version, e.g. `1.0` |
| 1 | `ACTION` | exactly 1 | `UNKNOWN` | The single business operation, as one `VerbNoun` token |
| 2 | `ACTORS` | 0..n | `None` | Who initiates or is affected (roles, systems) |
| 3 | `INPUT` | 0..n | `UNKNOWN` | Inbound data required to perform the action |
| 4 | `OUTPUT` | 0..n | `UNKNOWN` | The primary result entity/value produced |
| 5 | `SERVICES` | 0..n | `None` | Domain/application services the action coordinates |
| 6 | `ENTITIES` | 0..n | `None` | Business entities referenced |
| 7 | `DATABASE` | 0..n | `None` | Entities persisted or mutated by this action |
| 8 | `EVENTS` | 0..n | `None` | Domain events emitted on success |
| 9 | `VALIDATIONS` | 0..n | `None` | Preconditions that must hold |
| 10 | `PERMISSIONS` | 0..n | `System` | Roles/actors authorized to perform it |
| 11 | `SIDE_EFFECTS` | 0..n | `None` | Observable effects beyond persistence (email, webhook, file) |
| 12 | `ERRORS` | 0..n | `None` | Named failure modes |
| 13 | `CONSTRAINTS` | 0..n | `None` | Architectural guarantees (Transactional, Idempotent, Async…) |
| 14 | `NOTES` | 0..n | `None` | UNKNOWN-flagging or ambiguity notes; else `None` |

## Token conventions

- **ACTION**: PascalCase `VerbNoun`, singular. `ActivateSubscription`, `RefundOrder`.
- **Entities / Services / Events / Errors**: PascalCase, no spaces.
  Events are past-tense (`SubscriptionActivated`). Errors are noun phrases
  describing the failure (`PaymentNotFound`, `PaymentNotApproved`).
- **Constraints**: single adjectives/nouns from a small stable vocabulary —
  `Transactional`, `Idempotent`, `Async`, `AtLeastOnce`, `Auditable`, `RateLimited`.
- **Permissions**: role names from the Architecture Profile, or `System` for
  machine-triggered actions.
- One concept per line. Never comma-separate multiple values on one line.

## Validity rules

1. `AIC_VERSION:` present and first.
2. All 14 sections present, in canonical order, even if their value is a sentinel.
3. No section is silently omitted — empty sections carry their sentinel.
4. No source code, SQL, JSON, or prose appears anywhere in the document.
5. Every `ERROR` must be justified by a `VALIDATION`, an `INPUT` lookup, or a
   `SERVICE` dependency — do not invent failure modes.
6. `DATABASE` ⊆ `ENTITIES`.
7. Determinism: the mapping (request, profile) → AIS is a pure function.

## Minimal example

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
