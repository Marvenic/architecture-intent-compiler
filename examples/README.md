# Examples

Each folder is one input → output pair. `input.md` is the natural-language
business request; `output.ais` is the Architecture Intent Specification AIC emits.

| # | Request | Demonstrates |
|---|---------|--------------|
| [01](01-subscription-activation) | Activate subscription on payment | Baseline: system-triggered action, side-effect email, idempotent + transactional |
| [02](02-refund-order) | Admin refunds an order within 30 days | Role permission, multi-service coordination, window validation, restock side-effect |
| [03](03-invite-team-member) | Owner invites a team member | `UNKNOWN` handling — unspecified detail flagged in `NOTES`, never guessed |

## Adding an example

1. Create `examples/NN-short-slug/`.
2. Write the request in `input.md` (plain language, no architecture hints needed).
3. Write the compiled spec in `output.ais`, conforming to [`../AIS_SCHEMA.md`](../AIS_SCHEMA.md).
4. Add a row to the table above.

Good examples cover a distinct behavior: a new constraint, an ambiguity that must
become `UNKNOWN`, an async/event-driven flow, or a permissions edge case.
