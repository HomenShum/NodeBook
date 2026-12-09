# NodeBook Agent Requirement Document

**Decision in one line:** Let a notebook user research and edit connected notes with a reviewable, reversible proposal instead of a blind model write.

**Evidence and status:** Code and repository evidence at [source baseline](https://github.com/HomenShum/NodeBook/tree/f53dd4b873a19f116950ea1425aa8b189e0c6515). This is a design and verification document, not release acceptance or approval. Items under proposed gates are not outcomes.

## 1. Business problem, current workflow and alternatives

Users manually research notes, change related nodes one at a time and inspect the graph to confirm what moved. Prefer deterministic note operations for fully specified edits. Agent assistance earns its place when exploration or reasoning reduces work without weakening ownership, citation or Undo. No current time-saved baseline was measured.

## 2. Scope, triggers and platform

Next.js hosts graph and Lexical editor with optimistic sync through the bounded Convex persistence layer. Authenticated `/api/query` supplies the agent path and streams typed events; notebook tools execute, reject or undo a checkpoint via proposal lifecycle and graph operations. Auth0 subject identifies the user, and Convex owns authoritative transactions, checks and storage.

### System context (current)

```mermaid
flowchart LR
  U["Notebook user"] --> B["Graph and Lexical editor"]
  B --> Q["Authenticated agent query"]
  Q --> E["Typed stream, evidence and proposals"]
  B --> S["Convex sync and transactions"]
  A["Auth0 identity"] --> Q
  A --> S
```

### Execution flow (current)

```mermaid
flowchart TD
  R["User asks to organize or research"] --> Q["Build authorized notebook context"]
  Q --> P["Show result and pending change if applicable"]
  P --> K{"User reviews checkpoint"}
  K -->|Reject| N["Reject, no notebook operation"]
  K -->|Approve| V{"Digest, source and version still valid?"}
  V -->|No| R2["Surface conflict and preserve source"]
  V -->|Yes| C["Apply; record forward and inverse updates"]
  C -->|User requests Undo| I["Apply inverse through checkpoint flow"]
```

## 3. Guardrails, human review and governance

Viewing/requesting research and approving a write are distinct. Require matching checkpoint ID and digest, identity and source versions before applying; reject stale/divergent replay rather than silently applying. Preserve inverse updates, observable receipts and bounded failure states. Agent text is not authoritative notebook state.

```mermaid
flowchart LR
  A["Agent suggestion"] --> H["Human checkpoint decision"]
  H --> T["Owner-scoped transaction"]
  T -->|Conflict or failure| F["Explicit error, no false success"]
  T -->|Success| R["Receipt and Undo path"]
```

## 4. Evaluation and acceptance

| Gate | Expected observable evidence |
| --- | --- |
| Ownership | Deny cross-user and unauthenticated mutations; bounded authenticated reads return the correct notebook. |
| Proposal lifecycle | Compare before/after on actual graph, test stale-source and divergent replay, reject path, one apply receipt, durable reload and exact Undo. |
| Production evidence | Exercise signed source migration and count/digest checks, live browser and concurrent edits on exact deployed commit. |

Local replay/checks for reviewers (run in isolation):

```sh
yarn typecheck
yarn lint
yarn test
yarn test:convex
yarn build
```

**Evidence limitations:** The August 2 production audit names a historical deployment only; it is not proof of current production or current legacy parity.

## 5. Ownership, rollout, risks and timeline

App owner owns proposal UX and exclusions; Convex operator owns migration, backup and restoration; a notebook reviewer approves high-risk writes. Shadow validated proposals with no writes, canary a small authorized group, and keep deterministic edits available as rollback. Collect approval, conflict and Undo success metrics before expanding.

## 6. Evidence map

- [Repository architecture](../CLAUDE.md)
- [Authenticated query entry](../src/app/api/query/route.ts)
- [Checkpoint tools](../src/app/query/notebookTools.ts)
- [Proposal application](../src/app/query/applyProposal.ts)
- [Recorded production audit](NODEAGENT_COMPLETION_AUDIT.md)
- [Legacy inventory](NODEAGENT_LEGACY_PARITY_INVENTORY.md)

Method reference: [Anthropic's agent delivery playbook](https://claude.com/resources/articles/how-anthropics-engineers-turn-ideas-into-ai-agents), adapted to the repository's actual role and evidence.
