---
title: "CR-DIDAS-0003: Trust Protocol 2.0: description of the Non-Compliant Actor Object copied from the Protected Issuance Authorization Object"
cr: CR-DIDAS-0003
status: In consultation
aspects: [defects, documentation]
sectors: [cross-sector]
steward: DIDAS
updated: 2026-12-22
---

# CR-DIDAS-0003: Trust Protocol 2.0: description of the Non-Compliant Actor Object copied from the Protected Issuance Authorization Object

| Field | Value |
| --- | --- |
| Authors | Daniel Säuberli (DIDAS) |
| Created | 2026-12-21 |
| Primary aspect | Defects |
| Secondary aspects | Documentation |
| Sectors affected | Cross-sector |
| Discussion | [Issue 13](https://github.com/DIDAS-swiss/swiyu-change-requests/issues/13) |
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

The Non-Compliant Actor Object is described as defining "the scope of the
state authorization", a description that fits the Protected Issuance
Authorization Object. The requested outcome is a description of what the object
contains.

## Problem

In the section "Non-Compliance Trust List Statement (ncTLS)", the
description of the Non-Compliant Actor Object reads "Defines the scope of the
state authorization." ([line 959](https://github.com/swiyu-admin-ch/swiyu-admin-ch.github.io/blob/c7663258c51d5c506d2a7578ff6d806ae18d4af5/_specifications/trust-protocol-v2-0.md#L959))

This is the description pattern of the Protected Issuance Authorization Object
("Defines the scope and descriptive details of the authorization.",
[line 923](https://github.com/swiyu-admin-ch/swiyu-admin-ch.github.io/blob/c7663258c51d5c506d2a7578ff6d806ae18d4af5/_specifications/trust-protocol-v2-0.md#L923)). An entry in a list of
non-compliant actors does not define the scope of an authorisation.

## Who is affected

Implementers of Trust Protocol 2.0: wallet providers, issuers, verifiers and
the operator of the Trust Registry. Divergent readings of a draft specification
lead to divergent implementations.

## Evidence

| Kind | Link | What it shows |
| --- | --- | --- |
| Glossary work | [DIDAS-swiss/didas-glossary#633](https://github.com/DIDAS-swiss/didas-glossary/issues/633), [#634](https://github.com/DIDAS-swiss/didas-glossary/issues/634), [#635](https://github.com/DIDAS-swiss/didas-glossary/issues/635) | Found while drafting entries for the trust list statements. The entries do not depend on the affected wording. |

## Requested outcome

The object description states what a Non-Compliant Actor Object contains.

Proposed wording, for the swiyu team to decide: "Identifies an actor listed as
non-compliant, the time of listing and the reason."

## Where the change may land

Assessment, for the swiyu team to decide: specification, Trust Protocol 2.0.
The defect is in one document and the correct wording is not expected to be
disputed. Per [ASPECTS.md](../ASPECTS.md#delimitation) it could also go
directly to the issue tracker of swiyu-admin-ch/swiyu-admin-ch.github.io. It is
raised here for two reasons: it affects issuers, wallets and verifiers that
implement the Trust Protocol; the steward decides the route.

## Trade-offs and open questions

No conflicts of goals known. The proposed wording has to match the
claims of the object as the swiyu team finalises them.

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
