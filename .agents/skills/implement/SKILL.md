---
name: implement
description: Implement one accepted Musubi ticket or bounded in-scope remediation from an exact Steward-nominated base.
disable-model-invocation: true
---

# Implement — Musubi mode

Implementation starts only when all are true:
- one final accepted Musubi ticket or bounded in-scope remediation exists;
- the Steward supplied an exact base/candidate for this pass;
- the workspace is clean at that subject;
- one Writer is designated;
- blockers are satisfied;
- canonical VedaOps Engineering `WORKFLOW.md`, current Engineering Next operational guidance, this repository's `README.md` / `AGENTS.md`, the admitted assignment and applicable Product authority have been read.

For initial ticket implementation, the nominated base will normally be the accepted ticket start commit.

For resumed remediation, the Steward may nominate the latest reviewed candidate as the immediate fixed point. Do not force a return to the original ticket base when doing so would confuse the actual diff under review.

## Loop

1. Re-read the accepted ticket/remediation finding set and relevant authority.
2. Reconcile premises against the exact nominated base. Stop on material mismatch instead of coding around it.
3. Use `tdd` where a useful accepted seam exists.
4. Implement only the accepted vertical slice or finding set. Do not anticipate future tickets.
5. Run bounded feedback checks during work.
6. Preserve least authority, provenance, fail-closed behavior, and Musubi's source/inference/authorization distinctions.
7. Create a stable candidate commit.
8. Run canonical admission checks on the exact candidate.
9. Use `code-review` against the exact nominated base and accepted ticket/finding set.
10. Remediate material in-scope findings and renew affected evidence.
11. Return a candid Writer report.

The Writer report must identify candidate/base, checks, limitations, possible false greens, authority/caller influence, architecture coupling, deferred findings, and anything the Steward should independently verify.

No implementation skill authorizes push, merge, provider spend, deployment, production mutation, Product decisions, or scope expansion.
