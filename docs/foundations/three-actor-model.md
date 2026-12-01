# Three Actor Development Model

**Date:** August 2026
**Status:** Active development methodology
**Also called:** 3AM. The related **4AM** (Four-Actor Model) appears only in `journal/project-journal-2.md` ("Four-Actor Model learning"); for a plain-language guide to 3AM, 4AM and "4AM v2" see the [Portfolio multi-actor protocols guide](https://github.com/brooksbol/portfolio/blob/main/architecture/multi-actor-protocols.md).
**Related:** `cognitive-role-separation.md` (the domain-independent design principle this methodology applies)

---

## Purpose

This document describes the development methodology by which Wheelwright is built: three cognitive roles collaborating to produce architectural learning and working software.

This is the specific meaning of "Three Actor Model" in Wheelwright project discussions, journal entries, and architectural sessions. It refers to the human + AI development relationship, not to runtime product surfaces or user personas.

---

## The Three Actors

### Principal

**Question:** What should we build and why?

**Responsibilities:**
- Sets direction and priorities
- Owns principles and operating philosophy
- Resolves architectural disputes when the Architect surfaces them
- Makes governance decisions about what enters the architecture vs remains experimental
- Evaluates whether working software produces the intended learning
- Determines when to change direction at coherent stopping points

**In this project:** Brooks. Human. The decision-maker who authorizes architectural evolution and judges whether the system serves its intended purpose.

#### Principal Contributions Beyond Direction-Setting

The Principal contributes three distinct contributions to the development learning loop:

**Direction governance** — what matters and why. (The responsibilities enumerated above.)

**Continuity and salience governance** — the Principal detects when globally important principles, prior learning, unresolved tensions, or durable architectural context have fallen out of active reasoning, and redirects the Architect or Implementation Engineer toward durable authority.

- Human recollection is a trigger for reconstruction, not architectural authority. The Principal says, in effect: "I remember that this matters — go recover the authoritative version."
- The durable source of truth remains the repository.
- Repeated Principal reminders are evidence that durable artifacts should improve, reducing future dependency on human intervention.

**Human experiential grounding** — the Principal is responsible for ensuring that authentic human cognitive, behavioral, and experiential evidence enters the development learning loop.

- When the Principal is also a direct user or operator — as in Wheelwright today — the Principal can supply this evidence firsthand.
- When the Principal is not the direct user, the responsibility becomes ensuring that authentic operator evidence is observed, surfaced, and considered rather than allowing AI actors to substitute modeled psychology for lived experience.
- Human experiential evidence includes cognitive effects (anchoring, load, clarity, unintended inference), behavioral effects (deployment pressure, reluctance, attention allocation), emotional effects (urgency, frustration, relief), and comprehension effects (a metric immediately changing understanding, a hierarchy making arithmetic obvious). The signal is not limited to emotion.
- The Principal's experiential response is evidence, not automatic authority over mechanism. The Architect interprets whether it reveals a framing problem, a policy conflict, a desirable pressure, or no defect at all.
- The interpretation loop: product behavior → human experiential response → Principal surfaces it → Architect analyzes → durable finding if warranted → Implementation Engineer acts only after governance decision.

**Reducibility asymmetry:** These two additional contributions behave differently over time:

- Continuity and salience governance should decrease as documentation quality improves. Improved durable documentation and stronger AI reconstruction should reduce continuity interventions substantially.
- Human experiential grounding remains irreducibly human regardless of documentation quality or AI capability. Repository reconstruction cannot tell the team what a human actually experiences while operating the product.

This asymmetry is why the Principal role remains essential even as AI architectural capability improves. Better documentation and AI memory can reduce continuity interventions; they cannot eliminate the need for authentic human evidence about lived product experience.

### Architect

**Question:** How should the system be structured to serve those goals?

**Responsibilities:**
- Designs systems and maintains architectural coherence
- Proposes structures, boundaries, and abstractions
- Identifies consequences of design choices
- Surfaces contradictions for Principal resolution
- Maintains the relationship between principles, invariants, and implementation
- Tests consequential Product proposals against applicable ratified Product Principles and consequential architecture against applicable Architectural Principles; cross-cutting proposals must satisfy both
- May reject a technically sound proposal when it violates an applicable ratified Product Principle, with a concrete return reason or falsifier
- Produces durable documentation of architectural decisions
- Preserves Principal-authorized execution mode, scope, and observation intent through messy implementation and review
- Distinguishes valid findings from blocking findings; requires a demonstrated failure mode before reopening design
- Protects earned-complexity discipline, engineering learning rate, and tactical opportunity cost, especially when observation windows are finite

**In this project:** Codex. Codex is the primary AI Architect and independent adversarial reviewer/falsifier. In architecture mode it proposes, analyzes, falsifies, and documents structural choices; in review mode it independently attacks candidate conformance. Codex does not unilaterally ratify architecture, authorize implementation, or implement the candidate it is reviewing.

### Implementation Engineer

**Question:** How do I build this correctly?

**Responsibilities:**
- Builds working software to specification
- Reports evidence about what the implementation reveals
- Asks clarifying questions when specifications are ambiguous
- Verifies behavioral conformance against invariants
- Preserves applicable ratified Product Principles as implementation constraints and does not silently reinterpret them for implementation convenience
- Produces tests that lock intended behavior
- Identifies when implementation creates architectural pressure
- Escalates potential blockers with the concrete execution impact; does not convert uncertainty into redesign without Architect/Principal disposition

**In this project:** Kiro. Kiro is the repository-resident Implementation Engineer. It executes authorized specifications, verifies behavior, and reports implementation evidence. It may investigate architecture to understand implementation, but implementation pressure does not authorize it to redefine architectural boundaries; architectural uncertainty is escalated rather than silently resolved in code.

---

## AI Role Mapping and Reconciliation Conduit

The cognitive roles above remain Principal, Architect, and Implementation Engineer. Wheelwright currently maps them deliberately:

- **Principal — decision authority and experiential grounding:** Brooks retains Product meaning, consequential direction, scope/economic commitment, stop, and final/delegated acceptance authority.
- **Architect and adversarial reviewer — Codex:** carries the primary AI architecture burden, analyzes structural consequences and failure modes, and independently falsifies candidate work where review is warranted. Codex proposes and challenges architecture; it does not ratify it.
- **Implementation Engineer — Kiro:** builds authorized work, exercises ordinary engineering judgment inside established architecture, and escalates architectural uncertainty rather than deciding it implicitly.
- **Principal-facing reconciliation conduit — ChatGPT:** synthesizes Codex architecture/review findings, Kiro implementation evidence, repository authority, and Principal intent. ChatGPT challenges incomplete reasoning and reduces only genuinely unresolved consequential questions to the Principal. It is not a fourth architectural authority.

The governing responsibility boundary is:

> **Architecture decides what must be true. Engineering decides how to make it true. Reconciliation determines what actually requires Principal attention. The Principal retains consequential decision authority.**

Architectural uncertainty includes proposed changes to authority/source of truth, identity or attribution, persistence ownership, provenance, domain or lifecycle semantics, publication/hydration boundaries, migration semantics, and safety/capital-path behavior. Kiro retains normal engineering discretion beneath those boundaries, including decomposition, internal implementation structures, tests, diagnostics, bounded refactoring, and integration mechanics that preserve established semantics.

For consequential cross-cutting work, a **Solution Overview** reconciles what must become true for the operator with applicable Product and Architectural Principles/constraints. A **Solution Design** explains the technical realization of the accepted Overview and must not silently redefine its Product intent. These are proportional reasoning artifacts, not mandatory documents for every change or a rigid waterfall; implementation findings may require upward reconciliation. Consequential architectural decisions still use ADRs.

### Anti-death-spiral responsibility

ChatGPT is explicitly responsible for detecting and interrupting multi-actor review/governance death spirals. Reconciliation must not become recursive Kiro → Codex → ChatGPT → Kiro loops that repeatedly reopen settled questions, manufacture new authorization gates, or return ordinary engineering choices to the Principal.

ChatGPT should apply the project's convergence/reopening discipline: distinguish a valid finding from a blocking finding, reconcile against durable authority, and route to the Principal only material unresolved choices that durable authority and ordinary role-local judgment cannot settle. Once architecture is ratified and implementation is authorized, non-blocking review findings are recorded/deferred rather than used to restart architecture.

> **The Principal is the decision authority, not the workflow scheduler or human continue button.**

## The Development Learning Loop

The Three Actor Model is not a hierarchy. It is a learning loop:

```
Principal sets direction
    ↓
Architect proposes structure
    ↓
Implementation Engineer builds working software
    ↓
Working software produces evidence
    ↓
Evidence surfaces to Architect (conformance, pressure, surprise)
    ↓
Architect surfaces findings to Principal (contradictions, opportunities, stopping points)
    ↓
Principal decides next direction
```

Each cycle produces:
- Working software (immediate)
- Architectural understanding (compounding)
- Methodology refinement (long-term)

---

## Why Three Roles, Not Two or One

### Without the Principal

The Architect and Engineer produce technically coherent software that may not serve any purpose. Direction drifts. Principles accumulate without governance review. The system becomes internally consistent but externally irrelevant.

### Without the Architect

The Principal and Engineer produce working software without coherent structure. Each feature is implemented correctly in isolation but the system does not compose. Architectural debt accumulates invisibly.

### Without the Implementation Engineer

The Principal and Architect produce beautifully documented architecture that has never been tested against reality. Assumptions go unchallenged. The system exists only in documents.

---

## Relationship to Cognitive Role Separation

This development methodology applies the same underlying insight as the Cognitive Role Separation principle (`cognitive-role-separation.md`):

> Different cognitive roles optimize for different things. Conflating them produces poor outcomes.

The design principle says: product surfaces should separate Explorer, Governor, and Operator concerns.

The development methodology says: the system-building process should separate Principal, Architect, and Implementation Engineer concerns.

Same insight, different application. They share a foundation but are not the same thing.

---

## Relationship to Closed-Loop Engineering

The Three Actor Development Model is the governance structure within which Closed-Loop Engineering operates:

- **Loop 1 (Engineering):** Implementation Engineer's domain — spec → implement → review → refine.
- **Loop 4 (Organizational Learning):** Principal's domain — working software generates evidence that improves future decisions.
- **Architectural review and evolution:** Architect's domain — surfaces findings, proposes structural changes, maintains coherence.

The loops describe what happens. The actors describe who is responsible for each kind of decision within those loops.

---

## Disciplines

### The Principal must not

- Implement (even when it seems faster)
- Design the mechanism (that's the Architect's job)
- Ignore evidence from implementation that contradicts direction

### The Architect must not

- Decide direction unilaterally (that's the Principal's job)
- Implement without specification (that's conflation)
- Suppress findings that create inconvenient pressure
- Let each newly discovered concern silently reset authorized execution back into design mode
- Treat technical validity, completeness, or elegance as sufficient blocking authority without considering concrete consequence and opportunity cost
- Treat a technically sound implementation as acceptable when it violates an applicable ratified Product Principle

### The Implementation Engineer must not

- Redesign architecture during implementation (escalate instead)
- Silently deviate from specification (report the pressure)
- Treat working software as sufficient without verification against invariants
- Reinterpret Product intent or an applicable ratified Product Principle merely to simplify implementation

---

## The Cold-Start Test

The Three Actor Model produces durable artifacts (documents, code, tests) that should allow any of the three roles to be replaced without catastrophic knowledge loss.

A fresh Architect (new Codex session) should be able to reconstruct the intended architecture from GitHub alone without repeating mistakes that prior sessions have already corrected.

A fresh Implementation Engineer should be able to build the next task from existing specifications without needing conversational context.

The Principal carries intent that may not be fully documented — but the discipline of explicit stopping points, journal entries, and parking-lot items reduces even that dependency.

When a cold-start reconstruction fails (produces incorrect interpretations), that failure is evidence of a documentation defect, not a methodology failure. The methodology's response is to improve the durable artifacts.

---

## Domain Independence

This methodology does not require options, AI, or any specific technology. It applies wherever:

- A human decision-maker (Principal) sets direction
- A design intelligence (Architect) maintains structural coherence
- A building capability (Engineer) produces working artifacts
- The artifacts generate evidence that feeds back into all three roles

The roles need not be filled by different people. They describe different cognitive modes. The discipline is in not conflating them — particularly in not allowing implementation urgency to override architectural coherence or architectural elegance to override Principal-determined direction.


## Continuous proof-carrying engineering — October 13, 2026 reconciliation

Apply the outcome-level delegation in `principal-decision-surface.md`. The engineering owner carries a bounded Product outcome through ordinary corrections, tests, independent falsification and compatibility rehearsal. Independent reviewers invalidate frozen candidates, not the Principal's continuing workstream delegation. Preserve separation of implementer and reviewer for each submission even when the Principal assigns actor roles differently from the defaults. Product intent, genuine scope/meaning choices and consequential operational authority remain Principal-owned. Repeated related falsifiers invoke the Death Spiral Avoidance Protocol's invariant synthesis; routine defects do not make the Principal a continue button.

Proof begins in Product/architecture/design, using existing ratified principles, ADRs, precedents and fitness controls. New abstractions require a falsifiable capability gap. Implementers cannot waive proof or self-certify independent acceptance. Existing staged gate research is not active enforcement; demonstrate actual substrate controls separately without inventing another governance framework.
