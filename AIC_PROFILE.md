# Architecture Profile

The Architecture Profile is the **authoritative source** for a project's stack,
patterns, and rules. When this file is present, AIC references its declarations
instead of inventing alternatives, and it names services/roles using this
vocabulary.

Copy this file into the root of your project, fill it in, and keep it in version
control next to your code. One profile per project. If no profile exists, AIC
falls back to `UNKNOWN` for any stack-dependent detail — it never guesses a stack.

> This file does **not** change what an AIS *is*. It only constrains the
> vocabulary (service names, roles, constraints) AIC is allowed to use, so that
> the downstream coding agent maps the spec onto your real architecture.

---

## STACK

```
Backend        = <e.g. NestJS>
Language       = <e.g. TypeScript>
ORM            = <e.g. Prisma>
Database       = <e.g. PostgreSQL>
Validation     = <e.g. Zod>
Events         = <e.g. EventEmitter | Kafka | BullMQ>
Queue          = <e.g. BullMQ>
Storage        = <e.g. S3>
Email          = <e.g. Resend>
Auth           = <e.g. JWT>
Logging        = <e.g. OpenTelemetry>
```

## PATTERNS

```
- Repository
- Dependency Injection
- Clean Architecture
```

## ROLES

Declare the permission vocabulary AIC may use in the `PERMISSIONS` section.

```
- System        # machine/automated trigger
- Admin
- Owner
- Member
- Customer
```

## RULES

Hard constraints AIC must honor when producing the AIS. These typically surface
as `CONSTRAINTS` entries or as guidance the downstream coder must not violate.

```
- Never use raw SQL
- Always use the Repository pattern
- Always validate inputs with the declared Validation library
- Always emit a domain event on state change
- Always use dependency injection
- Never bypass services (no direct data access from controllers)
- All state mutations are transactional
- Externally triggered write actions must be idempotent
```

## CONSTRAINT VOCABULARY

The stable set of `CONSTRAINTS` tokens AIC may emit for this project. Extend as needed.

```
Transactional | Idempotent | Async | AtLeastOnce | Auditable | RateLimited | Tenant-Isolated
```

---

### How AIC uses this profile

- `SERVICES` are named after real services in your architecture where the request
  maps onto them; otherwise a neutral domain-service name is used.
- `PERMISSIONS` are drawn from `ROLES`, or `System`.
- `CONSTRAINTS` are drawn from `CONSTRAINT VOCABULARY` and `RULES`.
- If the request needs a capability the profile does not cover, AIC emits
  `UNKNOWN` and flags it in `NOTES` — it does not introduce a new tool.
