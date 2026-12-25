# mela — Roadmap

> **Last Updated**: 2026-12-24 (v1.6.0) · Live status: [`state.md`](state.md) · History:
> [`../../CHANGELOG.md`](../../CHANGELOG.md) · Parity record: [`rust-parity.md`](rust-parity.md)
>
> Open work only. Shipped milestones (v0.1.0 port scaffold → v1.0.0 release → v1.6.0) are
> recorded in the CHANGELOG, not here. **v1.1.x** — the 2026-10-14 parity audit's fixes, the
> coverage catch-up, the divergence ADRs and the retirement of `rust-old/` — is complete
> (CHANGELOG 1.1.1–1.1.6). **v1.x** maps the backlog. Each item is self-contained, so an agent
> can pick one up cold.

## Working rules

- **One item per patch release** where practical. Each release: `cyrius build` + `cyrius test`
  green (plus `cyrius fuzz` / `cyrius bench` where the item touches them), then `VERSION`,
  CHANGELOG and [`state.md`](state.md).
- **Every fix lands with its regression test.**
- **Public API is frozen** ([`../api/`](../api/)). Additive changes are fine. Changing what a
  listed function accepts or returns needs an ADR, including a bug fix that starts rejecting
  input that used to be accepted. CI checks names and arities against
  [`../api-surface.snapshot`](../api-surface.snapshot) (v1.5.0); semantics are still the ADR's job.
- **The parity record is the oracle** since `rust-old/` was retired (v1.1.6): `tests/mela.tcyr`,
  the GNU tar and transport checks, [`rust-parity.md`](rust-parity.md) and ADR-0011–0020. A
  behavior change needs an ADR; a parity assertion is never weakened without one.
- **Toolchain bumps** follow cyrius's *Moving a pin* procedure (`ecosystem-migration.md`):
  `cyrius lib sync --full --relock`, `cyrius deps`, `cyrius distlib`, then
  `cyrius deps --locked`.

---

## v1.x — Mapped backlog

Ordered by value to the trust boundary. Version numbers are a plan, not a promise. Re-sequence
here first when something lands early.

**Re-sequenced at v1.2.0 (2026-10-28):** v1.2.0 shipped as the cyrius 6.7.18 / agnostik 2.0.0
bump, so each milestone below moved up one minor. ADR-0008, ADR-0012, ADR-0013, the ADR index and
[`rust-parity.md`](rust-parity.md) still use the old numbers in places. Read their "v1.2.0" as
Large bundles (part one shipped as v1.3.0, streaming as v1.6.0) and their "v1.3.0" as Hardening
residuals (now v1.4.0).

### Large bundles — what is left after v1.6.0

v1.6.0 streams bundles both ways under mela's own ceiling, with sankoch 2.10.2's drain decoder
([ADR-0019](../adr/0019-streamed-bundles.md)). The tar is never held whole. The compressed bundle
still is, in two places:

- **Packing.** sankoch's gzip encoder writes into one buffer, up to `AGPKG_MAX_PACKAGE_SIZE`. An
  encoder that is drained as it fills, as the decoder is, would let `pack_flutter_app` write
  straight to the file. Not filed with sankoch yet: 100 MiB is bearable until something needs more.
- **Installing.** `pipeline_install` takes the bundle as bytes. An added form that takes a path would
  need the signature and the digest computed over a file. Neither gate needs it for bundles of up to
  100 MiB.

### CPU time of an unsigned bundle (measured for v1.6.0)

`pipeline_install` reads the whole archive before it checks the signature, because the publisher's
`key_id` is in `manifest.json` inside it. The limits bound memory and disk but not the time: a hostile
bundle of 100 MiB, made of empty deflate blocks, takes 104 s of CPU before mela can refuse it
([ADR-0019](../adr/0019-streamed-bundles.md) §2). v1.5.2 took 168 s for the same bytes. Two ways out:

- **A detached, signed manifest**, so the signature is checked before anything is inflated. That
  changes the bundle format and needs a decision.
- **A cheaper block start in sankoch.** For 16 MB of the same blocks `gzip -t` takes 1.4 s of CPU and
  mela 15 s. Not filed with sankoch yet.

### Stores over 1 MiB (found 2026-12-24)

`registry_save_index` and `rstore_save` write a file of any size, but the loaders refuse one over
1 MiB (`REG_INDEX_MAXLEN`, `RATINGS_MAXLEN`). So a store can grow until the next start refuses it: at
about 8,000 short ratings, or about 2,500 installed packages. The file is intact, and raising the
constant opens it. To decide: raise the limits, or make a save over the limit fail and leave the
last readable file in place.

### Install without a readable sandbox profile (found for v1.6.0)

`pipeline_install` never reads `sandbox.json`. A bundle without one, or with one that does not decode,
installs, and only a consumer that calls `pipeline_extract_sandbox` first gets a 0 for it. Since
v1.6.0 mela's own packers make no such bundle
([ADR-0020](../adr/0020-stored-text-is-utf-8.md)). To decide: refuse such a bundle at install, which
also refuses bundles that install today, or leave it to the consumer as the threat model now says.

### Large `.ark` downloads (asked by ark, 2026-12-10)

`mela_fetch_artifact` is how ark downloads its packages, and it stops at `RC_DOWNLOAD_MAX_BYTES`, 100 MiB, and after
`DOWNLOAD_TIMEOUT_SECS`, 300 seconds. Both were chosen for mela's own bundles. ark takes packages of up to 2047 MiB, and is to
take larger ones (zugot's roadmap, "Packages over 2 GB").

- **Let the caller give the size and the time.** An added form leaves the frozen one as it is. The body already goes to
  the disk in pieces, so memory is not a reason for a limit.
- **Say why it failed.** Every failure returns 0, so ark reports a package that is too large as "offline or server
  unavailable".

### Proposed — log follow-ups from v1.5.2 (each needs a maintainer decision)

v1.4.0's three trust follow-ups are done: key continuity (v1.5.1, ADR-0016), the `key_id` check
(v1.5.2, ADR-0017) and log checkpoints (v1.5.2, ADR-0018). ADR-0018 gives the checks and formats.
These are what it leaves to the consumer, listed in the threat model's *Known gaps*:

- **Transport for checkpoints.** `remote_client` endpoints to fetch a registry's checkpoint and the
  proof from a size, and to post a checkpoint to a witness. Needs the registry's API agreed first.
- **A freshness policy.** An optional maximum checkpoint age in `ckpt_policy_new`, so a frozen view
  is refused rather than left to each consumer.
- **Install bound to the log.** A `pipeline_install` variant that takes an accepted log and
  checkpoint, and refuses a bundle whose digest is not logged for that version. The guide shows how
  to do it with gate 2 today.
- **Inclusion proofs for light clients.** Proving one entry without the entries since a checkpoint
  needs a Merkle tree over the log, which changes its structure. Only worth it if logs outgrow
  linear proofs.

### v1.7.0 — Targets beyond x86_64 Linux

*(Planned as v1.6.0 until Large bundles, part two took that number.)*

- **aarch64:** the whole suite passes under qemu-user (v1.6.0, run by hand:
  `cyrius test --aarch64 --timeout 3000`). Put that in CI (agnostik's precedent).
- **agnos:** builds today (v1.0.5 routed filesystem calls through `xunlink` / `xrmdir` /
  `xmkdir`). Since v1.6.0 the suite builds for agnos too. It passes under mirshi, which runs an
  agnos program on a Linux kernel, and so does the live transport check, over loopback HTTP (both
  run by hand). Two `chmod` checks are skipped: agnos has no chmod. That exercises mela's agnos
  code paths: the registry, the keyring loader, confined extraction and sandhi's client. Not
  validated yet: the same on the agnos kernel, with its own filesystem and network stack, and
  DNS and TLS. Then a CI step.

### Later — features (unscheduled)

- **Advanced discovery:** recommendations, federated marketplaces.
- **Paid distribution:** integrate `mudra` (asset identity / ownership) and `vinimaya` (transfers
  / escrow / settlement) behind a thin internal boundary, with interim stubs first. Blocked until
  those repos exist. The free-distribution path must never block on them.
- **Signature throughput:** `ed25519_verify` is about 1.4 ms with cyrius 6.7.24's sigil, a sixth of
  what it was ([`../benchmarks-rust-v-cyrius.md`](../benchmarks-rust-v-cyrius.md)). That is fine per
  install, but still a DoS factor for any server-side bulk verify. Anything faster is a `sigil`
  optimisation, tracked upstream.
