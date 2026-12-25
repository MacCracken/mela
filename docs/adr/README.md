# Architecture Decision Records

Decisions about mela — what we chose, the context, and the consequences we accept. Use these when a future reader would reasonably ask *"why did we do it this way?"*

## Conventions

- **Filename**: `NNNN-kebab-case-title.md`, zero-padded to four digits. Never renumber.
- **One decision per ADR.** If a decision supersedes a prior one, add a new ADR and set the old one's status to `Superseded by NNNN`.
- **Status lifecycle**: `Proposed` → `Accepted` → (optionally) `Superseded` or `Deprecated`.
- Use [`template.md`](template.md) as the starting point.

## ADR vs. architecture note vs. guide

| Kind | Lives in | Answers |
|---|---|---|
| ADR | `docs/adr/` | *Why did we choose X over Y?* |
| Architecture note | `docs/architecture/` | *What non-obvious constraint is true about the code?* |
| Guide | `docs/guides/` | *How do I do X?* |

## Index

- [0001 — Manifest wire format is JSON](0001-manifest-wire-format-json.md) — *Accepted* · the
  hand-written manifest codec targets serde-JSON parity; category serializes as the PascalCase
  variant name, not the `Display` form.
- [0002 — Agent version is a mela-owned Str descriptor](0002-agent-version-as-str-descriptor.md) —
  *Accepted* · agnostik is wired as the agent body, but version stays a validatable `Str` (its
  `Version` struct can't be empty/invalid), so `validate()` keeps the oracle's version checks.
- [0003 — Trust: epoch-i64 time, explicit `now`, deferred keyring load](0003-trust-time-and-deferred-keyring-load.md) —
  *Accepted* · key validity windows use `i64` epochs (not chrono); `get_current_key` takes an
  explicit `now` for deterministic trust; the disk `load()` defers to the fs milestone. *(v0.9.4:
  `keyring_load_dir` loads from disk.)*
- [0004 — Transparency log timestamp is an i64 epoch](0004-transparency-timestamp-epoch.md) —
  *Accepted* · `LogEntry.timestamp` is an explicit `i64` epoch (not chrono), hashed as its
  decimal form and serialized as a JSON int; the chain stays self-consistent + tamper-evident.
  *(v1.4.0: new entries hash it as 8 bytes in the v2 preimage of 0015.)*
- [0005 — Registry on-disk index format + tarball-extraction deferral](0005-registry-index-format-and-tarball-deferral.md) —
  *Accepted* · `index.json` is a name→record JSON object (manifest nested via the ADR-0001 codec);
  install operates on an already-extracted manifest, with gzip/tar extraction deferred to v0.8.0
  (`sankoch`). *(v0.9.2: `pipeline_install` extracts the bundle.)*
- [0006 — Remote client HTTP/TLS transport is a deferred seam](0006-remote-client-transport-seam.md) —
  *Superseded by the v0.9.2 implementation* · URL building, response-type JSON codec, offline
  guards, and response cache port now; the live `sandhi`/`tls` transport (`_rc_http_get`) defers to
  the v0.9.0 end-to-end wiring. *(v0.9.2: it is real, over `sandhi`.)*
- [0007 — Ratings f64 averages, i64 timestamps; Landlock/Network rule types](0007-ratings-f64-and-sandbox-rule-types.md) —
  *Accepted* · `average_score` uses real f64 builtins (store persists integer scores, recomputes
  stats); `created_at` is an i64 epoch; `LandlockRule`/`NetworkRule` defined in `sandbox_profiles`
  until `flutter_agpkg` (v0.8.0).
- [0008 — Packaging: sankoch gzip + hand-rolled ustar; system-tar cross-validation](0008-packaging-gzip-ustar-and-cross-validation.md) —
  *Accepted* · gzip via `sankoch`, ustar tar hand-rolled (sankoch is compression-only); the
  format is cross-validated against the system `tar` both directions (rust-old can't be built).
- [0009 — End-to-end pipeline + trust-gate enforcement](0009-end-to-end-pipeline-and-gate-enforcement.md) —
  *Accepted* · `src/pipeline.cyr` wires package→sign→log→verify→install; both trust gates
  (signature + digest) are enforced at install. *(v0.9.2: install now extracts to disk.)*
- [0010 — Ship mela as a consumable library (dist bundle)](0010-library-packaging-dist-bundle.md) —
  *Accepted (v0.9.2)* · `[lib]` + `cyrius distlib` → `dist/mela.cyr`; the bundle ark consumes via
  `[deps.mela]`. Proven by a dist-only consumer running the full pipeline.
- [0011 — Fail-closed decoding for keys, ratings and bundles](0011-fail-closed-decoding-at-the-trust-boundary.md) —
  *Accepted (v1.1.1)* · the tar reader validates the whole archive (checksum, strict octal, bounds,
  no duplicate names); out-of-range rating scores and incomplete KeyVersions are rejected, not
  defaulted; `keyring_load_dir` replaces the keyring so a deleted key file is revoked.
- [0012 — Fail-closed install, packaging and transport](0012-fail-closed-install-and-transport.md) —
  *Accepted (v1.1.3)* · artifacts stream to disk with Rust's timeouts, redirects, User-Agent and a
  100 MiB cap; publish sends `X-Package-Metadata` (+ `rc_publish_signed`); the packer and install
  report failure instead of truncating or recording half an install; a corrupt index refuses to
  open; a manifest needs a valid category.
- [0013 — Every remaining divergence from rust-old, decided](0013-decided-divergences-from-rust-old.md) —
  *Accepted (v1.1.5)* · strict decoding in every decoder (Rust serde rules); Rust-written ratings
  files refused; Unicode lowercasing and filename sanitizing as Rust; semver overflow, scale-factor
  text, validation messages and `installed_size` matched; normalized archive metadata, compact JSON
  and stricter path containment kept; file modes (v1.2.0) and the hash preimage (v1.3.0) deferred.
  *(v1.3.0: 0014 decides the file modes. v1.4.0: 0015 changes the hash preimage and refuses
  symlinks inside the destination.)*
- [0014 — Large bundles, part one: long names, file modes and size limits](0014-large-bundles-names-modes-limits.md) —
  *Accepted (v1.3.0)* · the reader takes the ustar prefix, GNU `L` and PAX `path` (the writer uses
  the prefix, to 256 bytes); files extract 0755 or 0644 by the owner-execute bit; a 100 MiB bundle
  cap and the quota on both sizes, before any write; a 16 MiB ceiling (sankoch's) and one inflate
  per install. Streaming waits on sankoch. *(v1.6.0: amended by 0019. The tar is streamed, up to
  512 MiB, and an install to disk inflates the bundle twice.)*
- [0015 — Confined extraction and transparency hash v2](0015-confined-extraction-and-transparency-hash-v2.md) —
  *Accepted (v1.4.0)* · extraction walks the install dir with `openat` + `O_NOFOLLOW`, fails on any
  symlink and never writes into an existing inode (agnos: path checks); new log entries hash with an
  unambiguous, tagged, length-prefixed v2 preimage, v1 entries still verify, and versions never go
  back within a log.
- [0016 — Publisher key continuity on upgrade](0016-publisher-key-continuity-on-upgrade.md) —
  *Accepted (v1.5.1)* · an upgrade must be published under the installed version's key, a
  successor the keyring declares (`succeeds`, transitive), or a key approved for that one install
  (`registry_allow_key_change`); checked in `pipeline_install` after both gates, before any write.
- [0017 — A key counts only under the key_id its public key derives](0017-key-id-must-derive-from-the-key.md) —
  *Accepted (v1.5.2)* · `keyring_load_dir` skips a key file with an entry whose `key_id` is not its
  key's; gate 1, succession and checkpoint signatures pass over such an entry however the keyring
  was built (`kv_key_id_derives`).
- [0018 — Transparency checkpoints, witness cosignatures and consistency proofs](0018-transparency-checkpoints-witnesses-and-consistency.md) —
  *Accepted (v1.5.2)* · the log signs checkpoints of its hash-chain head; a client moves only to a
  checkpoint a consistency proof shows extends its last one, with k witness cosignatures if it
  asks; truncation, rollback and forks are refused, and two signed heads of one size are evidence.
- [0019 — Large bundles, part two: streamed bundles under mela's own ceiling](0019-streamed-bundles.md) —
  *Accepted (v1.6.0)* · the tar is inflated through a 96 KiB ring and never held whole, validated to
  its last byte and then inflated again to extract; mela's own limits are 512 MiB of tar and 32,768
  headers; the packer reads its files in pieces; one entry comes back in memory up to 16 MiB; one
  byte that is not zero after the gzip stream is refused, as `gzip -d` refuses it.
- [0020 — Text that mela stores or packs is UTF-8](0020-stored-text-is-utf-8.md) —
  *Accepted (v1.6.0)* · cyrius 6.7.24's JSON parser refuses text that is not UTF-8, so a rating, an
  index record or a log entry with such text is refused when it is added, and cannot make the whole
  store unreadable. A registry's root path has to be UTF-8 too. A bundle is not packed if its
  manifest or sandbox profile could not be read back, and `pipeline_publish` refuses one whose
  manifest it cannot read instead of logging it as `unknown`.
