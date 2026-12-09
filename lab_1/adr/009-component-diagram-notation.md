# ADR 009: Name Clarification

## Context

The previous component model used Pika-8 Hub for both the UI component and the system boundary. This conflicts with the use-case and sequence terminology, which identifies Pika-8 Web as the browser-facing application.

## Alternatives

1. Keep Pika-8 Hub as both a system name and a UI component.
2. Rename the UI component Pika-8 Web and reserve Pika-8 Hub for the enclosing system boundary.

## Decision

Rename the UI interface from `I_HubApp` to `I_WebApp`. Pika-8 Web requires `I_ApplicationAPI`.

## Consequences

- The component diagram uses Pika-8 Hub only for the system subgraph.
- Pika-8 Web is the actor-facing component in the architecture and sequence models.
- Interface and component names must remain consistent in `spec.md`, `spec_architecture.md`, and `component_architecture.mmd`.
