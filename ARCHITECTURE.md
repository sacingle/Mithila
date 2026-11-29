# Architecture (proposal)

## Logical flow

```text
Experience clients
  Web / spreadsheet / chat / voice / approved agents
                    |
Workspace runtime and renderer
  Layout engine / component registry / workspace manager
                    |
Capability contracts and adapters
  OpenAPI APIs / optional MCP adapter / events
                    |
Business systems
  ERP / finance / CRM / HR / custom services

Cross-cutting: identity, authorisation, policy, audit, observability,
data protection, versioning, and tenant isolation.
```

## Main building blocks

### Workspace definition
A declarative, versioned description of layout, components, data views, and references to approved capabilities. It is configuration, not executable business logic.

### Component registry
A governed catalogue of components such as data grids, forms, detail panels, timelines, and action controls. Components declare supported inputs and behaviours.

### Capability layer
Business operations exposed through stable, documented contracts. The server enforces identity, authorisation, validation, business rules, and transaction integrity.

### Runtime
Loads a workspace definition, validates it, resolves approved components, and renders the selected experience. Saved workspaces should remain usable without an AI model at runtime.

### AI workspace editor
Turns a user's request into a proposed declarative change. It must validate against schemas and the approved component/capability catalog, show a preview, and preserve version history. It must not invent endpoints, permissions, field mappings, or business decisions.

## Security boundary

The workspace is a presentation and composition layer—not an authority.

- Never trust client-supplied permissions.
- Authorise every operation server-side.
- Do not expose direct database access to generated workspaces.
- Keep audit records independent of the AI generation process.
- Use explicit confirmation for consequential actions.
- Validate imports and exports under organisational policy.

## Protocol positioning

OpenAPI can describe HTTP capability contracts. MCP may be offered as an optional adapter for AI clients. Event standards can support asynchronous integration. None of these protocols alone defines a portable personal workspace format; that is an area Mithila may explore.

## Implementation approach

Start with a modular monolith and one vertical slice. Avoid premature microservices. Keep the specification vendor-neutral and treat cloud, model, and frontend technologies as replaceable implementation choices.
