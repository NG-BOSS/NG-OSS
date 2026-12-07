# Contributing to NG-BOSS/oss

This repository is the **OSS** plane of the
[NextGen BSS&OSS](https://github.com/NG-BOSS)** organisation.

## Scope discipline

This repository accepts contributions that serve the OSS capability scope
declared in [README.md](README.md) and [docs/scope.md](docs/scope.md).

- A contribution that implements a capability in the scope table belongs here.
- A contribution that belongs to the sibling plane
  ([`NG-BOSS/bss`](https://github.com/NG-BOSS/bss)) belongs there.
- A contribution that is a cross-cutting capability declared by the
  organisation belongs to the organisation's governance record, not to either
  plane repository.

If you are unsure which of the three applies, open an issue and ask before
writing code. Getting the plane right at the start costs far less than
relocating a merged capability later.

## Standards

- Behaviour is defined by this organisation's own specification
  ([`NG-BOSS/specification`](https://github.com/NG-BOSS/specification)). The
  capability a change implements is declared in the scope table.
- **Do not reference any legacy industry-forum asset in this repository —
  including API identifiers, schemas, example payloads or conformance kits.**
  The exclusion list is enforced by the validator in
  [`NG-BOSS/specification`](https://github.com/NG-BOSS/specification); a
  contribution containing a prohibited reference is rejected.
- Where an implementation deviates from the organisation's specification, the
  deviation must be stated explicitly in the change description and be
  traceable to a specific field of that specification.

## Change process

1. Open an issue describing the capability or change. A proposal for a new
   capability in scope should state the capability in the scope table it
   implements.
2. Branch from `main`, one capability per pull request.
3. Open a pull request. Describe what changed and how it is evidenced.
4. A pull request that changes the declared scope table must state the reason
   in the description — the scope table is the organisation's contract, so
   changing it is a deliberate act, not an incidental edit.

## Licensing

Contributions are accepted under the Apache License 2.0, matching
[LICENSE](LICENSE). By opening a pull request you confirm that you have the
right to contribute the material under that licence.

## Conduct

Be precise, be kind, and assume the other party is competent. Technical
disagreement is settled by evidence — a specification citation, a test, or a
reproduction — not by seniority.
