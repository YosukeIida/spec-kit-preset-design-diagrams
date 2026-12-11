## Design diagrams (design-diagrams preset)

Apply these rules while writing the Phase 1 artifacts, before the Completion Report. They add diagrams to the files Phase 1 already writes; create no other files. Write every diagram as a Mermaid code block so it renders on GitHub and stays diffable.

### Draw only what this change touches

- In an existing codebase the code is the source of truth for what already exists. Draw an entity, state, flow or system only when this feature adds or changes it, or when a reader needs it to follow the change. For each existing part you draw, name the file that defines it.
- When a diagram would be empty for this feature, leave it out and write one line saying why (for example, "No entity has a lifecycle in this feature").

### data-model.md

1. Open with a logical ERD in an `erDiagram` block. Use crow's-foot multiplicities and the entity names from the spec's Key Entities. Put each attribute on its own line. Directly under the diagram, write one line naming the entities this feature adds and the ones it changes. Mermaid accepts `%%` comments only on a line of their own, so never put one after a statement.
2. After the diagram, give each entity a field table:

   | Field | Type | Required | Source | Notes |
   |---|---|---|---|---|

   Source is one of: user input, derived, external (name the system), default. Do not store a derived field; say how it is derived instead.
3. For each entity with a lifecycle, add a `stateDiagram-v2`. Label every transition with its cause: a user story, an FR ID, an event or a timer. Every state must be reachable, and every state that is not final must have a way out.
4. An app without a database still has entities: what it holds (settings, drafts, caches) and the shape of the records it reads from other systems. Draw those.

### contracts/

- For each flow that crosses a boundary (network, another process, an OS service), put a `sequenceDiagram` in that contract's file. Show whether each call is synchronous, its timeout, and what happens when it fails.

### plan.md

- If the feature adds or changes an external system or a deployable unit, add a context diagram (`flowchart`, C4 level 1 or 2) under Technical Context.
- If the feature adds or changes UI, add a `## Screens` section. Keep the heading `## Screens` when the plan is written in another language, and add the translation after it (`## Screens（画面）`): the screen-flow mock finds the table by this heading.

  | Screen | User stories | Visible states | Mock |
  |---|---|---|---|

  Visible states lists what the user can see change (for example: empty, loading, error, sending). Mock links the screen mock when one exists, otherwise "none".

### Done when (additional)

- [ ] data-model.md opens with an `erDiagram`, or one line saying why there is none
- [ ] every entity with a lifecycle has a `stateDiagram-v2` with labelled transitions
- [ ] every boundary-crossing flow has a `sequenceDiagram` with its failure path
- [ ] plan.md has a Screens section if the UI changes
