# Wheelwright — Agent Entry Point

**Agents start here.** The root `README.md` is for humans: project overview, setup, and operator/developer guidance. Do not use it as an agent bootstrap or substitute for project authority.

This file is the canonical *entry point* for AI actors, not a new or competing source of Wheelwright Product meaning, governance, execution permission, or architecture. The authoritative documentation model remains in `docs/README.md`; detailed agent cold-start routing is in `docs/AGENTS.md`.

## Development storage on the Principal’s Mac

On this Mac, use `~/dev/<workstream>/` for new bulk research outputs,
simulations, retained review artifacts and scratch data. The 250 GB external
APFS partition mounts directly at `~/dev` by UUID through `/etc/fstab`; it is
separate from the Time Machine partition. Before creating outputs, check its
mounted volume UUID with
`diskutil info -plist`; it must be `2DA80A8C-F67A-4C73-BFD9-31C986189F2C`.
If the volume is absent, wrong or lacks sufficient space, stop the affected job;
do not recreate `~/dev` or silently fall back to internal storage, Downloads,
Application Support or internal temporary directories for bulk outputs.

Existing operational runtime, databases, credentials, shared locks/pacing,
active source checkouts and essential agent state keep their current locations.
This rule does not authorize moving them or deleting retained evidence. Existing
migration links must be preserved. Other machines and cloud runners require
their own verified storage mapping; never create this Mac’s paths there. These
are agent instructions, not demonstrated sandbox enforcement.

## Product-first proof obligation

Before proposing a new solution, recover the closest accepted working Product precedent and applicable architectural invariants. Use RECOVER → REUSE → COMPOSE → EXTEND → INVENT. Proof begins with the Product outcome and continues through architecture, design, implementation and delivery; an actor's declaration of compliance is not proof. Read `docs/mandates/product-first-continuous-engineering-2026-10-13.md` and the applicable fitness controls during bootstrap. This instruction is mandatory context, not a new approval ceremony or an execution grant. See `docs/AGENTS.md` for evidence obligations and the limits of current enforcement.

## Mandatory cold start

Before consequential reasoning, review, design, implementation, reconciliation, or execution:

1. Read `docs/AGENTS.md` for mandatory cold-start routing, known-failure-modes reading, and shared actor protocols.
2. Read `docs/README.md` as the authoritative documentation guide and A–F authority model.
3. Follow the actor-specific bootstrap (Codex, Kiro, or other actor) referenced by `docs/AGENTS.md`.
4. Acquire current task and experiment state where a task exists, index complete parking-lot/journal continuation sets without exhaustively reading unrelated history, and retrieve applicable principles/decisions/contracts and authorization boundaries. An untasked `bootstrap` must finish after bounded orientation and must not infer that historical workstream authority remains active.
5. Verify repository synchronization and protect in-flight and unrelated work before any permitted mutation.

## Maintained knowledge and open learning

- **Current domain meaning** (for example Account, Operating Regime, Position, Governed Quantity) lives in maintained subject owners indexed at `docs/knowledge/README.md`. Prefer them over reconstructing meaning from numbered historical documents or injected steering summaries.
- **Unfinished knowledge-assimilation work** (recognized learning not yet carried into maintained knowledge, and open semantic questions awaiting decision) is tracked in `docs/assimilation-obligations.md`. Check it for open entries on your subject.

Do not treat a prompt, previous session, local checkout, this entry file, or a convenient summary as independent authority. Principal authorization and repository execution gates still govern changes. Apply the documented authority precedence in `docs/README.md` to conflicts. Escalate unresolved conflicts or missing authority to the Principal before proceeding with the affected consequential work.

## Claude–Codex communication

For communication with an existing Claude Code session, read [the existing-session messaging guide](docs/engineering-spikes/claude-codex-peer-messaging-2026-11-12.md#new-thread-bootstrap--updated-november-16-2026) before configuring or sending anything. It records the verified Claude-owned file-event watcher, active-turn reply helper, idle queue fallback, protected evidence, and limitations. Discover current session/thread identities and verify one correlated round trip; do not copy historical IDs, overwrite another agent's pending request, launch a replacement conversation, or treat peer messages as Principal authority. This route grants no installation, configuration, or task permissions.

**Contact first, prepare in parallel.** When involving another agent, send the initial bounded request and establish the work split before building a harness or doing lengthy setup. Prepare independent work in parallel and report blockers promptly; do not leave the partner waiting while silently preparing. Keep actual measurements or dependent actions serial when correctness or test fairness requires it.

## Institution-wide engineering standard — AWS Well-Architected

For consequential engineering, especially privileged automation, CI/CD, secret-bearing integration and deployment work, read the Portfolio institution's [adopted AWS Well-Architected standard (ENG-001)](https://github.com/brooksbol/portfolio/blob/main/governance/engineering-well-architected.md) and the corresponding [Principal decision](https://github.com/brooksbol/portfolio/blob/main/decisions/2026-12-08-aws-well-architected-standard.md). Apply the six pillars proportionately and verify effective least privilege, execution-path containment, negative-case tests, operability, rollback and nonauthor review **before new production activation**. A successful application or encrypted Actions secret is not security acceptance. Independent reviewer seats **must read and apply** [ENG-001-R's falsification and evidence contract](https://github.com/brooksbol/portfolio/blob/main/governance/independent-well-architected-review.md) **before** reviewing a consequential candidate; a verdict without effective-permission/trigger analysis, negative cases, exact reviewed SHA and explicit unresolved blockers is incomplete. See [known failure mode 15](docs/KNOWN-FAILURE-MODES.md). This is a review baseline, **not** permission to trade, install credentials, deploy changes or override Wheelwright's own adopted Product authority and release controls.

## Multi-actor protocols (3AM / 4AM)

**3AM** is the Three-Actor Model (`docs/foundations/three-actor-model.md`). **4AM / "4AM v2"** adds an independent challenger/reconciler seat; it has no separate adopted spec. Plain-language guide, observed practice, live-operations exemption and known gaps: [multi-actor protocols guide](https://github.com/brooksbol/portfolio/blob/main/architecture/multi-actor-protocols.md). Roles grant no execution authority.

## Separation of audiences

- `AGENTS.md`: entry and routing instructions for AI actors.
- `docs/AGENTS.md`: detailed agent cold-start routing and shared actor protocols.
- `docs/README.md`: authoritative documentation map, governance, and human reading paths.
- `docs/bootstrap/`: actor-specific and specialized bootstrap procedures.
- Root `README.md`: human-oriented project and developer documentation; no agent cold-start instructions.

Keep this entry concise. Maintain substantive governance in its established authoritative location rather than duplicating or weakening it here.
