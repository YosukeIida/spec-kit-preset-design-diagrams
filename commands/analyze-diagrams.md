## Diagram consistency (design-diagrams preset)

Run this pass with the other detection passes and report its findings in the same table under the category "Diagrams".

- Every Key Entity in spec.md appears in the `erDiagram` in data-model.md, and every entity in the diagram has a field table.
- Every `stateDiagram-v2` transition names a cause (user story, FR ID, event or timer) that exists in spec.md or plan.md. Flag unreachable states and states that are not final but have no way out.
- Every user story that involves UI maps to at least one row of the Screens table in plan.md, and every Screens row names an existing user story.
- Every boundary-crossing flow in contracts/ has a `sequenceDiagram` that shows a failure path.

Severity: a missing diagram for something the feature adds or changes is HIGH; every other diagram finding is MEDIUM.
