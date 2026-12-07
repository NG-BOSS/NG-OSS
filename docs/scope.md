# OSS capability scope

The scope of the **OSS** plane (`Operations Support Systems`) of the
[NextGen BSS&OSS](https://github.com/NG-BOSS)** organisation.

This file is the authoritative scope statement for this plane. The table in
[README.md](../README.md) is a rendering of it; where the two are read
together this file governs.

## Capability scope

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

Declared once for the organisation, shared by both planes. Listed here for
reference; the organisation's governance record is where these are owned.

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

## Boundary with the bss plane

OSS owns the *operational* transaction: what is deployed, on which resource, in what state, and what is wrong with it. It does not own pricing, customer relationship or receivables — those are BSS. The boundary is the order: BSS originates and settles it, OSS fulfils it.

- **OSS provides to bss:** Service activation status, resource fulfilment and operational state to [NG-BOSS/bss](https://github.com/NG-BOSS/bss) — the confirmation that permits a commercial order to be fulfilled and invoiced.
- **OSS consumes from bss:** Product and order intent from [NG-BOSS/bss](https://github.com/NG-BOSS/bss) — the commercial request that operational fulfilment acts on.

## Traceability

Each capability above is traced to the requirements of this organisation's own
specification, [`NG-BOSS/specification`](https://github.com/NG-BOSS/specification).
No external legacy API identifier set is referenced or transcribed.

Where a capability has no corresponding definition in the specification, it is
a gap in this scope rather than an omission from it, and should be raised as
an issue rather than implemented against an invented identifier.

## Change control

Amendments to this scope are pull requests against `main` and must state the
reason in the change description. The scope table is a contract between the
two planes and with any consumer of this organisation, so amending it is a
deliberate act.
