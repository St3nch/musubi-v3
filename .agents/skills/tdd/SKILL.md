---
name: tdd
description: Behavior-first red-green development for Musubi implementation tickets.
---

# TDD — Musubi mode

TDD is optional method, not authority. Use it where a public seam can express the accepted behavior clearly.

Before writing tests:
- read the accepted ticket/remediation finding set and relevant Musubi authority;
- identify the public seam under test;
- treat a seam already accepted in the ticket/spec/Steward assignment as pre-agreed;
- if the seam itself is a consequential unresolved design choice, stop and surface it.

## Good tests

Tests verify behavior through public interfaces, not implementation details. Expected values come from the accepted contract, a known-good literal/example, or an independent source of truth.

See [tests.md](tests.md) and [mocking.md](mocking.md).

Low-level tests are appropriate when the low-level function is itself a security/resource boundary and the test exercises its actual contract.

## Anti-patterns

- implementation-coupled mocks of Musubi internals;
- tautological expected values;
- testing through a side channel instead of the intended interface;
- horizontal "all tests first, all implementation later";
- tests that make unavailable/unknown/conflict states silently green.

## Loop

1. Red: write one failing behavior/regression test at the selected seam.
2. Green: implement only enough to pass.
3. Repeat with the next accepted slice/finding.
4. Refactoring is deliberate and must preserve the accepted contract.

Final admission evidence still follows VedaOps Engineering Workflow v1 and binds to the exact stable candidate.
