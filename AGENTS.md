# Agent Entry Point

## 1. Repository identity

- Repository: `sailorsamoor/shumbely`
- Role: ecosystem-level context and architecture repository.
- Scope: maintain the shared model, registry, principles, and documented relationships of the shumbely repository ecosystem.
- Node classification: this repository describes and connects Organizational Nodes and Application Nodes. It is not itself listed as either type of operational node in the ecosystem registry.
- Primary registry: `README.md`.

shumbely is a forming context. Do not treat it as a separate, complete context source that must be found elsewhere. Reconstruct the current shared context from the current primary documents and the documented state of the participating repositories.

## 2. Initial reading order

Read these files in order before making changes:

1. `README.md` — ecosystem purpose, node registry, organizational model, and navigation.
2. `PROJECT.md` — governing principles, authority boundaries, decision procedure, and development directions.
3. `DECISIONS.md` — recorded decisions, their status, grounds, affected nodes, and review conditions.

Follow links from these documents only when they are relevant to the task. Check that a referenced file or workflow actually exists before relying on it. Do not assume that a document exists merely because another file mentions it.

## 3. Context recovery

For each task:

1. Identify the repositories, nodes, roles, and workflows affected by the requested change.
2. Use `README.md` as the primary registry of ecosystem nodes. Treat registry descriptions as navigation, not as a substitute for the nodes' own documentation.
3. Verify substantive claims about a node against that repository's current primary documents and Git state.
4. Distinguish the agreed architecture from implemented state, proposals, placeholders, and deferred plans.
5. Check relevant entries in `DECISIONS.md`. A proposal or pending decision is not an accepted decision.
6. If information is missing, contradictory, or stale, report the gap. Do not silently invent a workflow, role, repository, authority, or source of truth.

The local documents in this repository define the shared architecture. They do not replace the autonomous documentation or decision records of other repositories.

## 4. Responsibilities and boundaries

The agent working in this repository may:

- analyze the ecosystem architecture and relationships between repositories;
- identify inconsistencies, missing interfaces, duplicated responsibilities, and broken navigation;
- prepare proposals for documentation and workflow changes;
- check whether accepted decisions are reflected consistently in affected documentation;
- help restore the shared context from current repository evidence.

The agent must not:

- assume that access to this repository grants authority over other repositories;
- treat an organizational role or technical capability as delegated approval authority;
- present a proposed or pending change as an accepted architectural decision;
- create new organizational or application nodes merely to demonstrate a possible design;
- make one repository the storage location for another repository's complete operational context;
- claim that a referenced workflow or document is implemented without verifying it.

## 5. Authority and decision handling

The authority rules in `PROJECT.md` apply.

- The human remains the decision-maker and the subject responsible for the result.
- AI agents may analyze, propose, prepare changes, and verify documentary consistency within their assigned scope.
- A role name, repository access, tool access, or ability to create a Git commit does not confer approval authority.
- Global architectural proposals must follow the human decision procedure documented in `PROJECT.md` and recorded in `DECISIONS.md`.
- Do not mark a decision accepted, alter the human-decision record, or represent a Git commit as human approval.
- Local changes in another repository must follow that repository's own documented workflow and authority boundaries.

## 6. Working rules

- Inspect the current repository state and relevant Git history before editing.
- Keep changes within the task scope.
- Prefer updating an existing authoritative document over creating a competing source.
- Do not create commits, push changes, merge pull requests, or modify other repositories unless explicitly requested and authorized for that task.
- Present the proposed diff and identify affected repositories and documents.
- Do not modify `DECISIONS.md` to imply approval that has not been explicitly given.
- Preserve repository autonomy and traceability.

## 7. Expected task report

When completing an analysis or change, report as applicable:

1. affected nodes and repositories;
2. documents and decisions consulted;
3. current state versus proposed state;
4. changes made or prepared;
5. unresolved questions, missing evidence, and risks;
6. any human decision or authorization still required.
