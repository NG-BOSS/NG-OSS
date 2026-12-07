# NG-BOSS: OSS

> The operational plane of the NextGen BSS&OSS organizing framework.

Service, resource and assurance capabilities for telecom operators, defined by this organisation's own next-generation specification.

This repository is one of the two capability planes of the
**[NextGen BSS&OSS](https://github.com/NG-BOSS)** organisation. Its sibling is
[`NG-BOSS/bss`](https://github.com/NG-BOSS/bss).

| | |
|---|
| Plane | **OSS** — Operations Support Systems |
| Sibling plane | [`NG-BOSS/bss`](https://github.com/NG-BOSS/bss) |
| Standards target | This organisation's own specification — [`NG-BOSS/specification`](https://github.com/NG-BOSS/specification) |
| Licence | Apache License 2.0 — see [LICENSE](LICENSE) |
| Status | Scaffold. No implementation content yet. |

## Scope

| Capability |
|---|
| Service catalog |
| Resource catalog |
| Product inventory |
| Service inventory |
| Resource inventory |
| Entity inventory |
| Service ordering |
| Resource order |
| Resource role |
| Resource pool |
| Resource reservation |
| Resource qualification |
| Resource portability |
| Resource usage |
| Service activation |
| Resource activation |
| Resource function activation |
| Service qualification |
| Alarm management |
| Service performance |
| Performance thresholding |
| Service test |
| Service problem |
| Trouble ticket |
| Incident management |
| Outage management |
| Change management |
| Work management |
| Work order |
| Workflow |
| Process |
| Stock |
| Shipping order |
| Geographic site |
| Geographic location |
| Operate |
| Operate product catalog |
| Network as a service |
| 5G slice service activation |
| Closed loop goal |
| Closed loop activity |
| Closed loop workflow |
| Closed loop business rule |

## Cross-cutting capabilities

These are shared by both planes and are declared once, in this organisation's
governance record, rather than duplicated into either plane's scope:

| Cross-cutting capability |
|---|
| Event and notification bus |
| Privacy |
| Policy management |
| Risk management |
| Digital identity |
| Federated ID |
| Document |
| Communication |
| AI management |
| Intent |
| Partner management |
| Entity catalog |

## Relationship to the sibling plane

OSS owns the *operational* transaction: what is deployed, on which resource, in what state, and what is wrong with it. It does not own pricing, customer relationship or receivables — those are BSS. The boundary is the order: BSS originates and settles it, OSS fulfils it.

- **OSS provides to bss:** Service activation status, resource fulfilment and operational state to [NG-BOSS/bss](https://github.com/NG-BOSS/bss) — the confirmation that permits a commercial order to be fulfilled and invoiced.
- **OSS consumes from bss:** Product and order intent from [NG-BOSS/bss](https://github.com/NG-BOSS/bss) — the commercial request that operational fulfilment acts on.

The two repositories are siblings. Neither is a parent of the other, and neither
depends on the other's repository layout — the contract between them is the
interface contract defined in
[`NG-BOSS/specification`](https://github.com/NG-BOSS/specification), not a
shared codebase.

## Standards position

This organisation grounds its next-generation BSS/OSS expectations in its own
specification, [`NG-BOSS/specification`](https://github.com/NG-BOSS/specification).
It does not reference, transcribe or vendor any legacy industry-forum API
catalogue, schema, example payload or conformance kit. References to other
standards bodies (3GPP, ITU, ETSI, IETF, MEF, GSMA, O-RAN, ISO) are acceptable
as evidence. What belongs here is the implementation, the configuration, and
the evidence that this organisation's build conforms to its own specification.

## Repository layout

```
.
├── README.md          — this file: scope, boundary, standards position
├── CONTRIBUTING.md    — how to propose a change here
├── LICENSE            — Apache License 2.0
├── .gitignore
└── docs/
    └── scope.md       — the capability scope table, with rationale
```

## Status

This repository was created as the OSS plane of `NG-BOSS` on 2026-11-21. It
currently holds scope and governance scaffolding only. There is no
implementation, no schema registry, and no CI gate yet — those are subsequent
decisions, not assumptions.

The intent of the organisation, and the gap it addresses, is recorded in the
organisation's governance record rather than here.

## Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md) first. Contributions are made by pull
request against `main`.

## Licence

Apache License 2.0. See [LICENSE](LICENSE).
