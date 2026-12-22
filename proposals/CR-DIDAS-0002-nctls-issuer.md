---
title: "CR-DIDAS-0002: Trust Protocol 2.0: issuer of the Non-Compliance Trust List Statement is stated inconsistently"
cr: CR-DIDAS-0002
status: In consultation
aspects: [defects, documentation]
sectors: [cross-sector]
steward: DIDAS
updated: 2026-12-22
---

# CR-DIDAS-0002: Trust Protocol 2.0: issuer of the Non-Compliance Trust List Statement is stated inconsistently

| Field | Value |
| --- | --- |
| Authors | Daniel Säuberli (DIDAS) |
| Created | 2026-12-21 |
| Primary aspect | Defects |
| Secondary aspects | Documentation |
| Sectors affected | Cross-sector |
| Discussion | [Issue 12](https://github.com/DIDAS-swiss/swiyu-change-requests/issues/12) |
| Upstream | none yet |

## Governance

| Item | Value |
| --- | --- |
| Steward | DIDAS, provisional (see [STEWARDS.md](../STEWARDS.md)). Scope confirmed; every claim checked against the current specification and referenced in *Sources* (2026-12-22). |
| Working groups consulted | Technology (horizontal working group: trust infrastructure, wallets, protocols and credential formats) |
| Consultation period | From the publication of this status, at least 14 days; planned end 2027-01-12, extended because of the holidays |
| Councils | TBD |
| Council decisions | pending |
| Cross-sector consolidation | pending |
| Steering Circle | Not expected: a defect in one specification document. |
| Early notice | Not requested; no known deadline. |

## Summary

The section on the Non-Compliance Trust List Statement (ncTLS) names the
Trust Registry as the provider of the statement in its introduction and a trust
statement issuer as its signer in the `kid` row. Implementers cannot tell which
actor signs the ncTLS. The requested outcome is a specification that names the
signer and the publishing component.

## Problem

The section "Non-Compliance Trust List Statement (ncTLS)" names two
different actors as its source.

- The introduction says: "This statement is provided by a trust registry,
  identified in the swiss-profile-trust, as a means to warn actors of known bad
  actors in the ecosystem." ([line 948](https://github.com/swiyu-admin-ch/swiyu-admin-ch.github.io/blob/c7663258c51d5c506d2a7578ff6d806ae18d4af5/_specifications/trust-protocol-v2-0.md#L948))
- The `kid` row says: "This statement **MUST** be issued by an trust statement
  issuer identified in the Swiss Profile Trust." ([line 953](https://github.com/swiyu-admin-ch/swiyu-admin-ch.github.io/blob/c7663258c51d5c506d2a7578ff6d806ae18d4af5/_specifications/trust-protocol-v2-0.md#L953))

The first names the component that publishes the statement. The second names
the actor that signs it. The text does not say whether the Trust Registry signs
the ncTLS or only publishes a statement signed by a trust statement issuer.

## Who is affected

Implementers of Trust Protocol 2.0: wallet providers, issuers, verifiers and
the operator of the Trust Registry. Divergent readings of a draft specification
lead to divergent implementations.

## Evidence

| Kind | Link | What it shows |
| --- | --- | --- |
| Glossary work | [DIDAS-swiss/didas-glossary#633](https://github.com/DIDAS-swiss/didas-glossary/issues/633), [#634](https://github.com/DIDAS-swiss/didas-glossary/issues/634), [#635](https://github.com/DIDAS-swiss/didas-glossary/issues/635) | Found while drafting entries for the trust list statements. The entries do not depend on the affected wording. |

## Requested outcome

Implementers can tell from the specification which actor signs the ncTLS and
which `kid` to expect when they validate it. They can also tell which component
publishes it.

Proposed wording, for the swiyu team to decide: "This statement is issued by a
trust statement issuer identified in the Swiss Profile Trust and published
through the Trust Registry, as a means to warn actors of known non-compliant
actors in the ecosystem."

## Where the change may land

Assessment, for the swiyu team to decide: specification, Trust Protocol 2.0.
The defect is in one document and the correct wording is not expected to be
disputed. Per [ASPECTS.md](../ASPECTS.md#delimitation) it could also go
directly to the issue tracker of swiyu-admin-ch/swiyu-admin-ch.github.io. It is
raised here for two reasons: it affects issuers, wallets and verifiers that
implement the Trust Protocol; the steward decides the route.

## Trade-offs and open questions

- If the Trust Registry is meant to sign the ncTLS, the `kid` row is the
  passage to correct instead. The Swiss Profile Trust then has to identify the
  Trust Registry as a signer.

Question for the consultation: none expected; the swiyu team states the
intended signer.

## Sources

Checked on 2026-12-21, re-checked by the steward on 2026-12-22.

| Document or component | Version and status as stated | Commit checked | Date checked |
| --- | --- | --- | --- |
| [Trust Protocol](https://github.com/swiyu-admin-ch/swiyu-admin-ch.github.io/blob/c7663258c51d5c506d2a7578ff6d806ae18d4af5/_specifications/trust-protocol-v2-0.md) | 2.0, draft - content is under review and may still change, last edited 2026-12-15 | `c766325` | 2026-12-22 |

The discussion issue cites commit `1a8d3ed`. The commits up to `c766325`
change only the HTML markup of the document; the passages cited here are
unchanged and moved by up to 15 lines.

## Community input

Filled in by the steward at the end of the consultation.

| Working group, council or participant | Position | Main points |
| --- | --- | --- |
| | | |

## Outcome

Filled in after the swiyu team has responded.
