---
name: code-review
description: Review an exact Musubi candidate against repository standards and accepted work, while challenging architecture/premises and checking Musubi authority seams.
---

# Code Review — Musubi mode

Review an immutable candidate against an exact fixed point.

## Required inputs

- exact candidate/head;
- exact implementation start commit or Steward-nominated remediation base;
- accepted ticket/spec/finding set;
- this repository's `README.md` / `AGENTS.md` and the admitted assignment;
- current Musubi authority;
- canonical VedaOps Engineering `WORKFLOW.md` and relevant Engineering Next operational guidance;
- project engineering profile and coding standards when present.

The Writer report is evidence, not a substitute for direct diff/test inspection.

## Three lenses

### Standards
Does the change follow documented repository/engineering rules? Treat ordinary code smells as judgment calls, not automatic violations.

### Spec / accepted work
Does the change implement the accepted ticket or remediation finding set completely and only within scope?

### Architecture / premise challenge
Even if the change is compliant, ask whether the selected seam, abstraction, dependency, or mechanism is materially worse than a simpler available approach. Surface meaningful alternatives with migration cost and timing. Do not manufacture redesign work merely because an alternative exists.

Keep these lenses distinct so style cannot hide wrong Product behavior, spec fidelity cannot hide unsafe engineering, and compliance cannot make architecture unquestionable.

## Musubi seam inventory

Check where relevant:
1. project authority remains native and read-only;
2. retained/historical/inference/current truth do not collapse;
3. candidate vs curated knowledge does not collapse;
4. missing/ambiguous/unauthorized/unavailable states fail honestly;
5. provenance/content identity/limitations remain walkable;
6. retrieved text is data, never executable instruction;
7. no hidden mutation, shell, arbitrary filesystem, provider, or project-control route appears;
8. preview-before-write remains intact for semantic Musubi mutation;
9. exact evidence subjects and truncation/partial states are honest;
10. speculative future capability has not entered scope.

Report concrete findings with descriptive severity, false greens, uncertainties, and any architecture/premise concern. Challenge unnecessary complexity, tests and repeated verification. Require additional adversarial proof only for a material unproven risk under AGENTS.md.

Writer self-review is feedback. It does not satisfy a separate independent-review requirement.

Review does not authorize mutation, push, merge, deployment, provider calls, or Product acceptance.
