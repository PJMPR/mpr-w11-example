# GitHub Copilot instructions

## Product and domain

This repository is a demonstrator for the **Fantasy Convention Schedule** bounded context. It models scheduling accepted convention program items, rescheduling them, assigning rooms, cancelling them, and detecting room and speaker conflicts.

Use the repository documentation as the source of truth:

- [`README.md`](../README.md) for scope and documentation entry points;
- [`docs/domain.md`](../docs/domain.md) for the bounded context, use cases, rules, invariants, and Ubiquitous Language;
- [`docs/domain-model.md`](../docs/domain-model.md) for aggregate boundaries, entities, value objects, policies, and domain events;
- [`docs/architecture.md`](../docs/architecture.md) for layers, dependency rules, technology direction, and testing strategy.

Items marked **Propozycja do zatwierdzenia** or listed under **Decyzje wymagajace akceptacji** are proposals, not approved requirements. Do not silently implement or present them as decisions.

## Technology and architecture

- Use Java and Spring Boot, following the documented DDD and ports-and-adapters direction.
- Keep the domain model free of Spring, persistence, HTTP, messaging, and other infrastructure concerns.
- Dependencies point inward: inbound adapters call the application layer; the application layer coordinates the domain and output ports; outbound adapters implement those ports. The domain depends on none of the outer layers.
- `domain` owns aggregates, entities, value objects, domain policies, domain events, and domain errors.
- `application` owns use-case handlers, transaction orchestration, authorization, idempotency, aggregate loading/saving through ports, and event collection/publication. It must not reimplement domain invariants.
- `adapters.in` validates transport format and maps external contracts to application commands and results.
- `adapters.out` implements persistence and external integrations.
- `bootstrap` owns Spring Boot startup, wiring, profiles, security, migrations, and observability configuration.
- Do not choose unresolved versions, persistence technology, deployment shape, messaging, outbox, security rules, or integration strategy without an approved repository decision.

Keep REST, UI, and persistence-specific guidance in local instructions close to those areas rather than expanding this global file.

## Domain language and coding standards

- Name code after the Ubiquitous Language in `docs/domain.md`. Preserve distinctions such as `ScheduledEvent` (a program item) versus `EventRescheduled` (a domain event). Avoid ambiguous names such as bare `Event`.
- Make state changes through the `Schedule` aggregate root; do not expose mutation of its internal `ScheduledEvent` entities in ways that bypass invariants.
- Prefer immutable designs. Use Java records where appropriate for DTOs and simple value objects, provided their invariants and framework requirements remain explicit.
- Prefer constructor injection. Avoid field injection.
- Limit Lombok to cases where it provides clear value; do not use it to hide domain behavior, invariants, constructors, or equality semantics.
- Keep domain validation in the domain model. Boundary validation may reject malformed input but is not a replacement for business rules.

## Testing and verification

- Unit-test domain behavior without Spring or a database, especially invariants, boundary conditions, conflicts, atomic changes, cancellation, and value-object semantics.
- Test application use cases with fakes where practical and mocks only when the interaction itself is the contract.
- Add focused integration tests for outbound adapters and infrastructure behavior, such as persistence, migrations, optimistic locking, transactionality, serialization, and external clients, when those adapters exist.
- Cover every new or changed behavior with an appropriate test, including failure paths and invariant preservation.
- Run the relevant test suite after changes. This repository currently has no build tool or executable test configuration, so there is no supported build or test command yet. Once configuration is added, use only commands defined by the checked-in wrapper/build files and update this instruction accordingly.

## Change discipline

- Make the smallest change that satisfies the requested behavior.
- Preserve public contracts unless the task explicitly requires a coordinated contract change.
- Do not add dependencies, frameworks, architectural layers, or abstractions without a demonstrated need and alignment with an approved decision.
- Do not expand the bounded context into program submission, ticketing, attendee registration, billing, publication, notifications, or other documented out-of-scope concerns.
- Keep documentation and implementation consistent, but do not convert unresolved proposals into implementation decisions.
