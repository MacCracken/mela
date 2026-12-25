# Mela

> **मेला** (Hindi: *fair / marketplace / gathering*) — the app & agent marketplace for AGNOS.

**Mela** is AGNOS's marketplace layer: discovery, distribution, and **trust verification**
for desktop applications *and* AI agents. The design goal — every artifact it serves is
Ed25519-signed, SHA-256-integrity-checked, and recorded in an append-only transparency log:
a package manager's convenience with a supply-chain auditor's guarantees.

- **Type**: binary + library — **Rust → Cyrius port**, complete (the Rust original was retired at
  v1.1.6; [`docs/development/rust-parity.md`](docs/development/rust-parity.md) records what it specified)
- **License**: GPL-3.0-only
- **Genesis repo**: [agnosticos](https://github.com/MacCracken/agnosticos)
- **Status**: released (v1.0.0, 2026-06-18; now v1.6.0) — binary **and** library (`dist/mela.cyr`) — see [`docs/development/state.md`](docs/development/state.md)

> **v1.0 — released.** All 9 Rust modules are ported to Cyrius (the 6208-line
> Rust implementation was the **parity oracle** until v1.1.6, when it was retired; its tests and
> every intentional change from it are recorded in the parity suite and
> [`docs/development/rust-parity.md`](docs/development/rust-parity.md)). The end-to-end publish→verify→install flow is wired with **both trust gates
> enforced**, a pre-release [security audit](docs/audit/) + [threat model](docs/development/threat-model.md)
> are in place, and the public API is frozen ([`docs/api/`](docs/api/)). The trust properties below
> are **shipped and tested** (1551 assertions at v1.6.0), not aspirations.
> [`docs/development/state.md`](docs/development/state.md) tracks live status.

## Why Mela

A sovereign OS still needs a front door for software. Mela is that front door, built so the
*trust* properties are structural rather than bolted on:

- **Nothing unsigned ships.** Every package and every agent carries an Ed25519 publisher
  signature; unsigned artifacts are rejected, not warned about.
- **Integrity is verified on every download** (SHA-256), not assumed.
- **Publication is transparent.** An append-only, verifiable transparency log (CT-style)
  records what was published, by whom, and when — so a malicious or compromised publisher
  can't quietly backdate or disappear an artifact. Signed checkpoints, witness cosignatures and
  consistency proofs let clients refuse a truncated or forked log.
- **Capability is explicit.** Each app ships a sandbox profile declaring exactly what it may
  touch; the marketplace surfaces those capabilities before install, not after.
- **Agents are first-class.** Mela distributes AI agents alongside apps — the same trust,
  discovery, and sandboxing surface serves both.

## What's inside

The marketplace surface — ported module-by-module from the Rust original (retired at v1.1.6) to
Cyrius under `src/`:

| Module / type | Role | Cyrius port |
|---------------|------|-------------|
| `lib.rs` → `category` + `manifest` + `depgraph` | `MarketplaceCategory`, `MarketplaceManifest`, `PublisherInfo`, the `DependencyGraph` resolver | ✅ `src/{category,manifest,depgraph}.cyr` |
| `trust` | Ed25519 signature verification, publisher trust, SHA-256 integrity gating | ✅ `src/trust.cyr` (sigil; RFC 8032 KAT) |
| `transparency` | Append-only, hash-chained transparency log of published artifacts | ✅ `src/transparency.cyr` |
| `local_registry` | On-device registry — installed/cached artifacts, local index, query | ✅ `src/local_registry.cyr` (fs-backed) |
| `remote_client` | Remote marketplace client — search / fetch / download / publish (real HTTP+HTTPS+DNS via `sandhi`) | ✅ `src/remote_client.cyr` |
| `sandbox_profiles` | Per-app capability/sandbox profiles surfaced before install | ✅ `src/sandbox_profiles.cyr` |
| `ratings` | Ratings & reviews | ✅ `src/ratings.cyr` |
| `flutter_packaging` / `flutter_agpkg` | Flutter app → `.agnos-agent` build + gzip/ustar archive | ✅ `src/flutter_{packaging,agpkg}.cyr` (sankoch) |
| *(wiring)* `pipeline` | End-to-end publish→sign→log→verify→install, both gates enforced | ✅ `src/pipeline.cyr` |

All 9 Rust modules ported; the parity suite is green (1551 assertions at v1.6.0) and every
external-data parser is fuzzed. See
[`docs/api/`](docs/api/) for the frozen public surface and
[`docs/benchmarks-rust-v-cyrius.md`](docs/benchmarks-rust-v-cyrius.md) for hot-path numbers.

## Consuming mela (e.g. ark)

mela ships a single-file bundle at `dist/mela.cyr` (regenerate with `cyrius distlib`). To depend on it:

```toml
# consumer cyrius.cyml
[deps.mela]
git = "https://github.com/MacCracken/mela.git"
modules = ["dist/mela.cyr"]
# plus mela's own deps:
[deps.agnostik]   # dist/agnostik.cyr, tag 2.0.0 or later (mela ≥ 1.2.0 uses its 2.x accessor names)
# cyrius 6.7.23 or later (mela ≥ 1.6.0 uses its sankoch and includes its unicode modules)
# and the stdlib leaves in dist/mela.deps (sigil, sankoch, sandhi, fs, freelist, thread_local, syscalls, unicode)
```

```cyrius
include "lib/thread_local.cyr"   # required if you call the trust/pipeline path (sigil crypto bank)
include "dist/mela.cyr"
# now: cat_parse(...), manifest_validate(...), pipeline_install(reg, keyring, bundle, sig, 64, hash, now), …
```

See [`docs/api/`](docs/api/) for the frozen surface. (Verified: a program including only
`dist/mela.cyr` runs the full publish→verify→install pipeline.)

## Where it sits

- **Consumers**: [`ark`](https://github.com/MacCracken/ark) (pulls marketplace packages),
  [`daimon`](https://github.com/MacCracken/daimon) (agent discovery).
- **Depends on**: [`agnostik`](https://github.com/MacCracken/agnostik) (shared types), plus the
  stdlib-folded [`sigil`](https://github.com/MacCracken/sigil) (Ed25519/SHA-256),
  [`sankoch`](https://github.com/MacCracken/sankoch) (gzip) and
  [`sandhi`](https://github.com/MacCracken/sandhi) (HTTP/HTTPS client).
- **Planned — not yet scaffolded**: `mudra` (asset identity / ownership primitives) +
  `vinimaya` (atomic transfers / escrow / settlement), the value/transaction cluster for
  **paid distribution**. Neither repo exists yet; the paid-distribution surface is future work
  and will run against **interim stubs** until they land. See
  [`docs/architecture/overview.md`](docs/architecture/overview.md) § *Planned boundaries*.
- **Recipes**: [`zugot`](https://github.com/MacCracken/zugot) (takumi build recipes).

See [`docs/architecture/overview.md`](docs/architecture/overview.md) for the module map and data flow.

## Quick start

```sh
# Build + test the Cyrius port
cyrius deps                              # resolve [deps.*] into lib/
cyrius build src/main.cyr build/mela     # build
cyrius test                              # parity tests (tests/mela.tcyr)
cyrius bench                             # hot-path benchmarks (tests/mela.bcyr)
```

The Rust original was the parity oracle until v1.1.6, when it was retired. Its 204 tests are
covered by `tests/mela.tcyr` (202, plus 2 recorded as not applicable), and every behavior mela
changed is recorded in [`docs/development/rust-parity.md`](docs/development/rust-parity.md) and
ADR-0011/0012/0013.

A guided walkthrough lives in [`docs/guides/getting-started.md`](docs/guides/getting-started.md).

## Documentation

- [`docs/api/`](docs/api/) — **frozen public API reference** (what consumers build against)
- [`CHANGELOG.md`](CHANGELOG.md) — what changed, per version
- [`docs/architecture/overview.md`](docs/architecture/overview.md) — module map, data flow, trust model
- [`docs/development/roadmap.md`](docs/development/roadmap.md) — open work: the v1.x backlog
- [`docs/development/state.md`](docs/development/state.md) — live status snapshot
- [`docs/development/rust-parity.md`](docs/development/rust-parity.md) — the parity record: what the retired Rust original specified, and every change from it
- [`docs/development/threat-model.md`](docs/development/threat-model.md) + [`docs/audit/`](docs/audit/) — trust boundaries, controls, audit findings
- [`docs/guides/keyring-provenance.md`](docs/guides/keyring-provenance.md) — distributing, rotating and pinning trusted publisher keys
- [`docs/benchmarks-rust-v-cyrius.md`](docs/benchmarks-rust-v-cyrius.md) — hot-path benchmarks
- [`docs/adr/`](docs/adr/) — architectural decision records
- [`SECURITY.md`](SECURITY.md) — vulnerability reporting

## License

GPL-3.0-only. Part of the [AGNOS](https://github.com/MacCracken/agnosticos) ecosystem.
