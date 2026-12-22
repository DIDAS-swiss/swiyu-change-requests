---
title: "CR-DIDAS-0004: Trust Protocol 2.0: open draft note in the `reason` field of the Non-Compliant Actor Object"
cr: CR-DIDAS-0004
status: In consultation
aspects: [defects, documentation]
sectors: [cross-sector]
steward: DIDAS
updated: 2026-12-22
---

# CR-DIDAS-0004: Trust Protocol 2.0: open draft note in the `reason` field of the Non-Compliant Actor Object

| Field | Value |
| --- | --- |
| Authors | Daniel Säuberli (DIDAS) |
| Created | 2026-12-21 |
| Primary aspect | Defects |
| Secondary aspects | Documentation |
| Sectors affected | Cross-sector |
| Discussion | [Issue 14](https://github.com/DIDAS-swiss/swiyu-change-requests/issues/14) |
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

The `reason` field of the Non-Compliant Actor Object ends with "MAY be
localized (Frage)", an open editorial note. Implementers cannot tell whether
the reason may be provided in several languages. The requested outcome is a
decision stated in the specification.

## Problem

In the section "Non-Compliance Trust List Statement (ncTLS)", the row
`reason` of the Non-Compliant Actor Object ends with "MAY be localized (Frage)"
([line 965](https://github.com/swiyu-admin-ch/swiyu-admin-ch.github.io/blob/c7663258c51d5c506d2a7578ff6d806ae18d4af5/_specifications/trust-protocol-v2-0.md#L965)).

- The text contains an editorial note in German ("Frage"), so it is open
  whether localisation is permitted.
- "MAY" is not in uppercase bold, unlike the key words elsewhere in the table
  and unlike `vct_name` in the Protected Issuance Authorization Object
  ("**MAY** be localized.", [line 928](https://github.com/swiyu-admin-ch/swiyu-admin-ch.github.io/blob/c7663258c51d5c506d2a7578ff6d806ae18d4af5/_specifications/trust-protocol-v2-0.md#L928)).

## Who is affected

Implementers of Trust Protocol 2.0: wallet providers, issuers, verifiers and
the operator of the Trust Registry. Divergent readings of a draft specification
lead to divergent implementations.

## Evidence

| Kind | Link | What it shows |
| --- | --- | --- |
| Glossary work | [DIDAS-swiss/didas-glossary#633](https://github.com/DIDAS-swiss/didas-glossary/issues/633), [#634](https://github.com/DIDAS-swiss/didas-glossary/issues/634), [#635](https://github.com/DIDAS-swiss/didas-glossary/issues/635) | Found while drafting entries for the trust list statements. The entries do not depend on the affected wording. |

## Requested outcome

Implementers know whether the `reason` of a non-compliant actor may be
provided in several languages and can display it accordingly.

Either "**MAY** be localized.", matching `vct_name` and `reason` of the
Protected Issuance Authorization Object, or deletion of the sentence if
localisation is not permitted.

## Where the change may land

Assessment, for the swiyu team to decide: specification, Trust Protocol 2.0.
The defect is in one document and the correct wording is not expected to be
disputed. Per [ASPECTS.md](../ASPECTS.md#delimitation) it could also go
directly to the issue tracker of swiyu-admin-ch/swiyu-admin-ch.github.io. It is
raised here for two reasons: it affects issuers, wallets and verifiers that
implement the Trust Protocol; the steward decides the route.

## Trade-offs and open questions

- Localised reasons help holders understand a warning in their language.
  They also require wallets to select a language and the issuer of the
  statement to maintain translations.

Question for the consultation: whether wallet providers need localised
reasons.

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
