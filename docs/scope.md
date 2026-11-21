# OSS capability scope

The scope of the **OSS** plane (`Operations Support Systems`) of the
[NextGen BSS&OSS](https://github.com/NG-BOSS)** organisation.

This file is the authoritative scope statement for this plane. The table in
[README.md](../README.md) is a rendering of it; where the two are read
together this file governs.

## Capability scope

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

Declared once for the organisation, shared by both planes. Listed here for
reference; the organisation's governance record is where these are owned.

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

## Boundary with the bss plane

OSS owns the *operational* transaction: what is deployed, on which resource, in what state, and what is wrong with it. It does not own pricing, customer relationship or receivables — those are BSS. The boundary is the order: BSS originates and settles it, OSS fulfils it.

- **OSS provides to bss:** Service activation status, resource fulfilment and operational state to [NG-BOSS/bss](https://github.com/NG-BOSS/bss) — the confirmation that permits a commercial order to be fulfilled and invoiced.
- **OSS consumes from bss:** Product and order intent from [NG-BOSS/bss](https://github.com/NG-BOSS/bss) — the commercial request that operational fulfilment acts on.

## Traceability

Each capability above maps to exactly one TM Forum Open API identifier. The
identifier set was transcribed from
[`tmforum-rand/OAS_Open_API_And_Data_Model`](https://github.com/tmforum-rand/OAS_Open_API_And_Data_Model)
on 2026-11-21.

Where a capability has no corresponding Open API identifier, it is a gap in
this scope rather than an omission from it, and should be raised as an issue
rather than implemented against an invented identifier.

### Known upstream anomalies

- `TMF935` (Wholesale Carrier Ethernet Product Ordering Management) is published upstream in **two** directories — `TMF935_Wholesale_Carrier_Ethernet_v5.0` and `TMF935_Wholesale_Carrier_Ethernet_Proper_v5.0` — both declaring `tmfId: TMF935`. The `Proper` variant carries an additional `TMF935_Dcs_Wholesale_Carrier_Ethernet_Proper.rules.yaml` alongside the non-`Proper` file. This repository scopes the capability once, under the non-`Proper` directory name. The duplicate is an upstream packaging question for the TM Forum community tooling org, not something this organisation resolves unilaterally.

## Change control

Amendments to this scope are pull requests against `main` and must state the
reason in the change description. The scope table is a contract between the
two planes and with any consumer of this organisation, so amending it is a
deliberate act.
