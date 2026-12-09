# ADR 008: Component Boundaries

## Context

The system needs a component model that covers UI, application routing, domain logic, persistence, refund coordination, and external integrations.

## Alternatives

1. **A single backend module**: simpler, but mixes unrelated domains.
2. **Internal modular components**: separates responsibilities while keeping one deployment boundary.
3. **One microservice per use case**: too much operational complexity for the current scope.

## Decision

Use Pika-8 Web inside the Pika-8 Hub boundary, together with API Gateway / Backend, Game Service, Library Service, Review Service, Refund API, Data Access, and Pika-8 Database.

Use these interfaces:

- `I_WebApp`, `I_ApplicationAPI`
- `I_GameCatalog`, `I_LibraryManagement`, `I_ReviewManagement`, `I_Refund`
- `I_AuthValidation`, `I_PaymentOperations`
- `I_DataPersistence`, `I_Database`
- `I_Notification`, `I_ExternalAPI` for future use

## Consequences

- Protected operations must validate tokens through Auth Service.
- Refund API coordinates auth, transaction/library data, and payment status.
- Component and interface names must stay synchronized with the requirements and diagrams.
