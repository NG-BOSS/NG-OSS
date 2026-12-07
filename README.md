# NG-BOSS: OSS

> The operational plane of the NextGen BSS&OSS organizing framework.

Service, resource and assurance capabilities for telecom operators, aligned to TM Forum Open APIs.

This repository is one of the two capability planes of the
**[NextGen BSS&OSS](https://github.com/NG-BOSS)** organisation. Its sibling is
[`NG-BOSS/bss`](https://github.com/NG-BOSS/bss).

| | |
|---|---|
| Plane | **OSS** — Operations Support Systems |
| Sibling plane | [`NG-BOSS/bss`](https://github.com/NG-BOSS/bss) |
| Standards target | TM Forum Open APIs (RESTful Open API family) |
| Licence | Apache License 2.0 — see [LICENSE](LICENSE) |
| Status | Scaffold. No implementation content yet. |

## Scope

| Capability | TM Forum Open API |
|---|---|
| Service catalog | `TMF633` — Service_Catalog |
| Resource catalog | `TMF634` — Resource_Catalog |
| Product inventory | `TMF637` — Product_Inventory |
| Service inventory | `TMF638` — Service_Inventory |
| Resource inventory | `TMF639` — Resource_Inventory |
| Entity inventory | `TMF703` — Entity_Inventory |
| Service ordering | `TMF641` — Service_Ordering |
| Resource order | `TMF652` — Resource_Order |
| Resource role | `TMF768` — Resource_Role |
| Resource pool | `TMF685` — Resource_Pool |
| Resource reservation | `TMF716` — Resource_Reservation |
| Resource qualification | `TMF761` — Resource_Qualification |
| Resource portability | `TMF689` — Resource_Portability |
| Resource usage | `TMF771` — Resource_Usage |
| Service activation | `TMF640` — Service_Activation |
| Resource activation | `TMF702` — Resource_Activation |
| Resource function activation | `TMF664` — Resource_Function_Activation |
| Service qualification | `TMF645` — Service_Qualification |
| Alarm management | `TMF642` — Alarm |
| Service performance | `TMF628` — Performance |
| Performance thresholding | `TMF649` — Performance_Thresholding |
| Service test | `TMF653` — Service_Test |
| Service problem | `TMF656` — Service_Problem |
| Trouble ticket | `TMF621` — Trouble_Ticket |
| Incident management | `TMF724` — Incident |
| Outage management | `TMF777` — Outage_Management |
| Change management | `TMF655` — Change |
| Work management | `TMF713` — Work_Management |
| Work order | `TMF697` — Work_Order |
| Workflow | `TMF782` — Workflow |
| Process | `TMF701` — Process |
| Stock | `TMF687` — Stock |
| Shipping order | `TMF700` — Shipping_Order |
| Geographic site | `TMF674` — Geographic_Site |
| Geographic location | `TMF675` — Geographic_Location |
| Operate | `TMF931` — Operate |
| Operate product catalog | `TMF936` — Operate_Product_Catalog |
| Network as a service | `TMF909` — Network_as_a_Service |
| 5G slice service activation | `TMF924` — DCS_5GSlice_Service_Activation |
| Closed loop goal | `TMF755` — Closed_Loop_Goal |
| Closed loop activity | `TMF756` — Closed_Loop_Activity |
| Closed loop workflow | `TMF757` — Closed_Loop_Workflow |
| Closed loop business rule | `TMF758` — Closed_Loop_Business_Rule |

## Cross-cutting capabilities

These are shared by both planes and are declared once, in this organisation's
governance record, rather than duplicated into either plane's scope:

| Cross-cutting capability | TM Forum Open API |
|---|---|
| Event and notification bus | `TMF688` — Event |
| Privacy | `TMF644` — Privacy |
| Policy management | `TMF723` — Policy_Management |
| Risk management | `TMF696` — Risk_Management |
| Digital identity | `TMF720` — Digital_Identity |
| Federated ID | `TMF691` — Federated_ID |
| Document | `TMF667` — Document |
| Communication | `TMF681` — Communication |
| AI management | `TMF915` — AI_Management |
| Intent | `TMF921` — Intent |
| Partner management | `TMF668` — Partnership |
| Entity catalog | `TMF662` — Entity_Catalog |

## Relationship to the sibling plane

OSS owns the *operational* transaction: what is deployed, on which resource, in what state, and what is wrong with it. It does not own pricing, customer relationship or receivables — those are BSS. The boundary is the order: BSS originates and settles it, OSS fulfils it.

- **OSS provides to bss:** Service activation status, resource fulfilment and operational state to [NG-BOSS/bss](https://github.com/NG-BOSS/bss) — the confirmation that permits a commercial order to be fulfilled and invoiced.
- **OSS consumes from bss:** Product and order intent from [NG-BOSS/bss](https://github.com/NG-BOSS/bss) — the commercial request that operational fulfilment acts on.

The two repositories are siblings. Neither is a parent of the other, and neither
depends on the other's repository layout — the contract between them is the
TM Forum Open API surface, not a shared codebase.

## Standards reference

The API identifiers in the scope tables above are the authoritative TM Forum
Open API identifiers, transcribed from the published inventory in
[`tmforum-rand/OAS_Open_API_And_Data_Model`](https://github.com/tmforum-rand/OAS_Open_API_And_Data_Model)
(read 2026-11-21).

**This repository does not carry TM Forum specification content.** API schemas,
examples and conformance test kits remain upstream under their own licence and
are referenced, not reproduced. What belongs here is the implementation, the
configuration, and the evidence that this organisation's build conforms.

## Repository layout

```
.
├── README.md          — this file: scope, boundary, standards reference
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
