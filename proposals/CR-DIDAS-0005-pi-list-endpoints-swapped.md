---
title: "CR-DIDAS-0005: Trust Protocol 2.0: list endpoints for piaTS and piTLS are in each other's sections"
cr: CR-DIDAS-0005
status: In consultation
aspects: [defects, documentation]
sectors: [cross-sector]
steward: DIDAS
updated: 2026-12-22
---

# CR-DIDAS-0005: Trust Protocol 2.0: list endpoints for piaTS and piTLS are in each other's sections

| Field | Value |
| --- | --- |
| Authors | Daniel Säuberli (DIDAS) |
| Created | 2026-12-21 |
| Primary aspect | Defects |
| Secondary aspects | Documentation |
| Sectors affected | Cross-sector |
| Discussion | [Issue 15](https://github.com/DIDAS-swiss/swiyu-change-requests/issues/15) |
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

The list endpoints for Protected Issuance Authorization Trust Statements
(piaTS) and Protected Issuance Trust List Statements (piTLS) each appear in the
other's retrieval section. An implementer who follows the reference from the
verifier flow finds the wrong endpoint. The requested outcome is that each
section lists the endpoints for its own statement type.

## Problem

The first table rows of two retrieval sections are swapped.

- Section "Retrieving Protected Issuance Authorization Trust Statements"
  ([line 606](https://github.com/swiyu-admin-ch/swiyu-admin-ch.github.io/blob/c7663258c51d5c506d2a7578ff6d806ae18d4af5/_specifications/trust-protocol-v2-0.md#L606)): the first row lists
  `/api/v2/protected-issuance-trust-list-statement/`, which "MUST return a List
  Response Object, The content objects are serialized Protected Issuance Trust
  List Statements" ([lines 615 to 617](https://github.com/swiyu-admin-ch/swiyu-admin-ch.github.io/blob/c7663258c51d5c506d2a7578ff6d806ae18d4af5/_specifications/trust-protocol-v2-0.md#L615-L617)).
- Section "Retrieving Protected Issuance Trust List Statements"
  ([line 705](https://github.com/swiyu-admin-ch/swiyu-admin-ch.github.io/blob/c7663258c51d5c506d2a7578ff6d806ae18d4af5/_specifications/trust-protocol-v2-0.md#L705)): the first row lists
  `/api/v2/protected-issuance-authorization-trust-statement/`, which returns
  "serialized Protected Issuance Authorization Trust Statements"
  ([lines 714 to 716](https://github.com/swiyu-admin-ch/swiyu-admin-ch.github.io/blob/c7663258c51d5c506d2a7578ff6d806ae18d4af5/_specifications/trust-protocol-v2-0.md#L714-L716)).

The other rows are in the correct section: `/{jti}` and `/latest` for the
piaTS, `/{jti}` and `/api/v2/protected-issuance-trust-list` for the piTLS.
The verifier flow instructs to fetch the issuer's piaTS "via Retrieving
Protected Issuance Authorization Trust Statements"
([line 308](https://github.com/swiyu-admin-ch/swiyu-admin-ch.github.io/blob/c7663258c51d5c506d2a7578ff6d806ae18d4af5/_specifications/trust-protocol-v2-0.md#L308)); an implementer who follows that
reference finds the piTLS list endpoint.

## Who is affected

Implementers of Trust Protocol 2.0: wallet providers, issuers, verifiers and
the operator of the Trust Registry. Divergent readings of a draft specification
lead to divergent implementations.

## Evidence

| Kind | Link | What it shows |
| --- | --- | --- |
| Glossary work | [DIDAS-swiss/didas-glossary#633](https://github.com/DIDAS-swiss/didas-glossary/issues/633), [#634](https://github.com/DIDAS-swiss/didas-glossary/issues/634), [#635](https://github.com/DIDAS-swiss/didas-glossary/issues/635) | Found while drafting entries for the trust list statements. The entries do not depend on the affected wording. |

## Requested outcome

Each retrieval section lists the endpoints for the statement type it names,
so that the references from the trust processes lead to the correct endpoint.

Swap the first rows of the two sections.

## Where the change may land

Assessment, for the swiyu team to decide: specification, Trust Protocol 2.0.
The defect is in one document and the correct wording is not expected to be
disputed. Per [ASPECTS.md](../ASPECTS.md#delimitation) it could also go
directly to the issue tracker of swiyu-admin-ch/swiyu-admin-ch.github.io. It is
raised here for two reasons: it affects issuers, wallets and verifiers that
implement the Trust Protocol; the steward decides the route.

## Trade-offs and open questions

No conflicts of goals known. The endpoint paths themselves are not
affected.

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
