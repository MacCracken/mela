# mela — Current State

> Refreshed every release. CLAUDE.md is preferences/process/procedures
> (durable); this file is **state** (volatile).

## Version

**1.6.0** — Large bundles, part two, on cyrius 6.7.24 (2026-12-24, ADR-0019, ADR-0020).
- **Bundles are streamed both ways.** A tar of up to 512 MiB (`AGPKG_UNPACKED_MAX`) packs and
  installs; it was 16 MiB. The tar is never held whole: it is inflated once to validate it, then
  again to extract it. At most 32,768 headers (`AGPKG_ENTRIES_MAX`).
- **cyrius 6.7.24:** sigil 3.14.9, sankoch 2.10.2, sandhi 1.14.10 and bayan 1.11.7 from the stdlib;
  agnostik 2.0.1.
- **Stricter text (ADR-0020):** its JSON parser refuses raw control characters, text that is not
  UTF-8, and `-0` for an integer. A rating, an index record or a log entry whose text is not UTF-8
  is refused when it is added, so it cannot make the whole store unreadable. The index records each
  install directory, so a registry's root path has to be UTF-8 too. A bundle is packed only if its
  manifest and sandbox profile can be read back, and `pipeline_publish` refuses one whose manifest
  it cannot read; it used to log such a bundle as `unknown`.
- **One more kind of bundle is refused:** one with a single byte that is not zero after its gzip
  stream (sankoch 2.10, as `gzip -d`).
- **Beyond x86_64 Linux:** the suite passes as aarch64 under qemu-user, and as an agnos program
  under mirshi (run by hand, not in CI).
- 1551/1551; 360 public fns; coverage 91% (327/359).

**1.5.2** — The two remaining trust follow-ups (2026-10-28).
- **A key counts only under the `key_id` it derives (ADR-0017).** `keyring_load_dir` skips a key
  file with a mismatched entry. Gate 1, succession and checkpoint signatures pass over such an
  entry, however the keyring was built.
- **Transparency checkpoints (ADR-0018):** the log signs checkpoints of its chain head, and
  witnesses cosign them. A client moves only to a checkpoint that a consistency proof shows extends
  its last one, so truncation, rollback and forks are refused.
- New guide: `docs/guides/transparency-checkpoints.md`.
- 1358/1358; 360 public fns; coverage 90% (324/359).

**1.5.1** — Publisher key continuity on upgrade (2026-10-28, ADR-0016). An upgrade must be
published under the installed version's key, a successor the keyring declares (`succeeds`,
transitive), or a key the operator approved for that one install (`registry_allow_key_change`).
`pipeline_install` checks it after both gates and before any write.
`registry_key_continuous` lets a consumer ask first. 1195/1195; 339 public fns.

**1.5.0** — API and build hygiene (2026-10-28).
- `docs/api-surface.snapshot` (335 public fns) is committed, and CI fails on any difference from
  it.
- Zero build warnings from `src/` on x86_64, aarch64 and agnos.
- `assert` / `bench` moved to `[test] stdlib`, so the production binary is 17,272 B smaller.
- No behavior change; 1146/1146.

**1.4.0** — Hardening residuals (2026-10-28, ADR-0015).
- Extraction is confined: on Linux it walks the install dir with `openat` + `O_NOFOLLOW`, fails
  on any symlink, and never writes into an existing inode (agnos: path checks).
- New transparency entries hash with a tagged, length-prefixed v2 preimage; v1 logs still import
  and verify.
- The threat model, audit status and SECURITY.md are refreshed, and
  `docs/guides/keyring-provenance.md` is new.

1146/1146; coverage 89% (299/334).

**1.3.0** — Large bundles, part one (2026-10-28, ADR-0014). Long names: the reader takes the
ustar prefix, GNU `L` and PAX `path`, and the writer uses the prefix to 256 bytes. Files extract
0755 or 0644 by the owner-execute bit, and the packer keeps a source's execute bit. A 100 MiB
bundle cap is checked first; the quota is checked on both sizes before any write; the ceiling is
16 MiB (sankoch's gzip limit; was 8); install inflates once. Streaming waited on sankoch, and
came in v1.6.0.
1075/1075; coverage 89% (296/332).

**1.2.0** — cyrius 6.7.18 (2026-10-28). agnostik 2.0.0 (its accessor rename: two calls in
`src/manifest.cyr`); sigil 3.13.15 / sankoch 2.8.9 / sandhi 1.13.7 from the stdlib. `dist/mela.cyr`
now needs agnostik ≥ 2.0.0 in the consumer. 979/979; builds for agnos and aarch64.

**1.1.6** — `rust-old/` retired (2026-10-15): the Rust oracle is deleted; the parity suite,
`rust-parity.md` and ADR-0011/0012/0013 are the oracle. The Rust-vs-Cyrius benchmark comparison is
filled in from the Rust original before its deletion. v1.1.x is complete.

**1.1.5** — every divergence from rust-old decided (2026-10-15, ADR-0013): strict decoding in every
decoder, Unicode text handling, Rust-era ratings files refused; semver overflow, scale-factor text,
messages and `installed_size` matched. 979/979.

**1.1.4** — Rust test coverage closed (2026-10-15): 202 of rust-old's 204 tests covered, 2 N/A with
the reason recorded; chain checks, signature edge cases, rotation and codec fields asserted.
894/894; coverage floor 88%.

**1.1.3** — audit defects D6–D12 fixed (2026-10-15): artifacts stream with Rust's timeouts,
redirects, User-Agent and a 100 MiB cap; publish sends its signature; sandbox presets get their
data dir; the packer fails instead of truncating and walks assets recursively; install extracts
before recording and a corrupt index refuses to open; a manifest needs a valid category
(ADR-0012). 626/626; live transport check in CI.

**1.1.2** — CI runs the gates (2026-10-14): `cyrius deps --locked`, test, fuzz, bench (smoke),
`cyrius coverage --min 76`, and the new GNU tar cross-check (`scripts/tar-crosscheck.sh`,
ADR-0008). No `src/` change.

**1.1.1** — audit defects D1–D5 fixed (2026-10-14): the tar reader validates the whole archive
before use (a crafted bundle no longer crashes `pipeline_install` pre-signature), uninstall no
longer follows symlinks, rating scores and KeyVersions decode fail-closed, `keyring_load_dir`
replaces the keyring (ADR-0011). 553/553.

**1.1.0** — cyrius 6.7.9 (2026-10-14). agnostik 1.12.0; sigil 3.13.11 / sankoch 2.8.3 /
sandhi 1.10.9 from the stdlib. No `src/` change; 492/492; builds for agnos and aarch64. One bench harness:
`tests/mela.bcyr` under `cyrius bench`.

**1.0.5** — JSON lookups migrated to `bayan_json_v_obj_get_by_cstr` (2026-10-14); zero
deprecation warnings at build. Filesystem calls go through the portable `xunlink` / `xrmdir` /
`xmkdir` bridges, so `dist/mela.cyr` compiles for agnos too.

**1.0.4** — cyrius 6.6.20 (2026-10-14). sigil / sankoch / sandhi now come in as stdlib
leaves; agnostik is the only package dep. `lib/` byte-identical to the 6.6.20 snapshot; 492/492.

**1.0.0** — Marketplace trust boundary, released (2026-06-18). Every v1.0 gate is met: full
Rust→Cyrius port with function-level parity (492/492 tests + fuzz), both trust gates enforced
end-to-end, security audit + frozen public API, reproducible `dist/mela.cyr`, and **ark green as
the downstream consumer** (the v1.0 consumer gate). No deferred seams. `rust-old/` is retired
*after* v1.0 once coverage ≥ the Rust suite is confirmed. The format-agnostic fetch primitive that
unblocked ark landed in 0.9.5 (below).

**0.9.5** — Format-agnostic artifact fetch (consumable by ark) (2026-06-18). Adds
**`mela_fetch_artifact(c, name, version, dest_path)`** — the consumer-facing download primitive:
fetches over the sandhi transport and writes the body **verbatim to a caller-chosen path**, making
**no assumption about the artifact type**. `rc_download` (mela's agent flow) now builds on it but
keeps its `.agnos-agent` convention. This unblocks **ark**, whose packages are takumi `.ark`
binaries (not mela `.agnos-agent` bundles): ark passes its own `.ark` cache path and interprets the
bytes with its own installer. All four remote flows are real over sandhi: search/fetch
(GET+parse+cache), **download** (GET+write to cache), **publish** (POST+auth+parse), check_updates
(per-package diff). **Uninstall removes the extracted files** (recursive `_rmtree`), and **keyring
disk `load()` is implemented** (`keyring_load_dir` + `KeyVersion` JSON codec, closing ADR-0003).
mela ships `dist/mela.cyr`; on-disk extraction + both trust gates enforced. **No deferred seams
remain.** 6208 lines of Rust preserved at `rust-old/` (retired after v1.0, once coverage ≥ Rust suite).

## Toolchain

- **Cyrius pin**: `6.7.24` (in `cyrius.cyml [package].cyrius`). `lib/` is the full 6.7.24 stdlib
  snapshot (`cyrius lib sync --full`) plus the agnostik bundle; `cyrius deps --locked` passes.

## Source

- Rust reference: retired at v1.1.6 (6208 lines; in git history before that release). The parity
  record ([`rust-parity.md`](rust-parity.md)) and the parity suite replace it.
- Cyrius port: **all 9 modules complete** —
  - `src/category.cyr` — `MarketplaceCategory` (`cat_name` / `cat_parse`, Rust `Display`/`FromStr`).
  - `src/manifest.cyr` — `PublisherInfo`, `MarketplaceManifest` (`validate` / `qualified_name`),
    `is_valid_semver`, and the JSON codec (`*_to_json` / `*_from_json`, wire format = ADR-0001).
  - `src/depgraph.cyr` — `DepNode`, `DependencyGraph` (`add` / `len` / `is_empty` /
    `check_missing` / `detect_cycle` / Kahn `resolve`).
  - `src/trust.cyr` — Ed25519 sign/verify + SHA-256 hashing (via `sigil`), hex codec,
    `KeyVersion` (`is_valid_at` / `verifying_key`) + its JSON codec, `PublisherKeyring` with
    on-disk `keyring_load_dir` (scans `*.json`, each a `Vec<KeyVersion>` — ADR-0003 resolved).
  - `src/transparency.cyr` — `LogEntry` + `TransparencyLog`: SHA-256 hash-chained append-only
    log (`compute_hash` / `verify_self` / `append` / `verify_chain` / `find` /
    `entries_for_package` / `latest`), JSON codec re-verifying the chain on import (ADR-0004).
    Since v1.4.0, entries carry a hash version: new ones are v2 (ADR-0015), and v1 entries still
    verify.
  - `src/local_registry.cyr` — `InstalledMarketplacePackage` + `LocalRegistry`: install/record/
    query/search/remove (**uninstall recursively removes the extracted files via `_rmtree`**),
    `index.json` persisted via `fs` (ADR-0005), signature-verify gate.
  - `src/remote_client.cyr` — `RegistryClient`: url_encode / sanitize / validate, URL builders,
    response types + JSON codec, offline guards, fs response cache, and **real HTTP+HTTPS
    transport via `sandhi`** (`_rc_http_get` → `sandhi_http_get_auto`: DNS + TLS + HTTP/1.1-or-H2;
    rc_search/rc_fetch_manifest do the live online flow). Proven live against localhost + example.com.
  - `src/sandbox_profiles.cyr` — `SandboxPreset`, `PredefinedProfile` (+ Landlock/Network rules),
    Photis Nadi / Aequi / per-preset builders, `validate_profile`, JSON codec (ADR-0007).
  - `src/ratings.cyr` — `RatingStore` (dedup), `add_rating`/`get_ratings`/`get_stats` (f64 avg)/
    `top_rated`, filters, save/load JSON via `fs` (ADR-0007).
  - `src/flutter_packaging.cyr` — Flutter manifest/layout/launch/env + `validate_flutter_manifest`
    + `determine_backend` (pure).
  - `src/flutter_agpkg.cyr` — `PackFlutterConfig`, build-dir validation, `generate_manifest`/
    `generate_sandbox_profile`, and the `.agnos-agent` packer/inspector (`sankoch` gzip +
    hand-rolled ustar, ADR-0008). The reader is a cursor (`_tar_cur_next`) that reads the ustar
    prefix, GNU `L` and PAX records; extraction validates the whole archive, then writes each file
    0755 or 0644 (ADR-0014), confined below the destination with `openat` + `O_NOFOLLOW`
    (ADR-0015). Since v1.6.0 the cursor pulls from the gzip stream and the packer writes into one
    (ADR-0019).
  - `src/pipeline.cyr` — **end-to-end flow**: `pipeline_package` / `pipeline_publish` (sign +
    transparency log) / `pipeline_install` enforcing **both trust gates** (signature + digest),
    then **extracting the bundle to disk** under the install dir (ADR-0009, ADR-0005).
    `agpkg_extract_to_dir` / `agpkg_read_entry` do the on-disk unpack. Since v1.3.0 it refuses a
    bundle over 100 MiB first and checks the quota on both sizes before any write.
    Since v1.5.1 an upgrade must keep its publisher key (ADR-0016).
  - `src/transparency.cyr` — the hash-chained log, and since v1.5.2 signed checkpoints, witness
    cosignatures and consistency proofs (`tlog_checkpoint`, `ckpt_advance`, ADR-0018).
  - `src/main.cyr` wires all twelve source modules.
- **Packaged as a library**: `dist/mela.cyr` (`[lib]` + `cyrius distlib`, ADR-0010) — what ark
  consumes via `[deps.mela]`.
- **Transport is complete** (no caveats): HTTP, HTTPS, and DNS all via `sandhi`.

## Tests

**1551/1551** tests green (`tests/mela.tcyr` — groups across the 9 modules, plus `pipeline`
(end-to-end), `hardening` (zip-slip), `tar-reader` (v1.1.1: checksum, strict octal, bounds,
duplicate names, the D1 crash input), `install-txn` (v1.1.3: fail-closed index, save rollback), `strict-decode` (v1.1.5: serde rules,
Unicode), `long-names` / `file-modes` / `install-limits` (v1.3.0, ADR-0014), `streamed-bundles` (v1.6.0,
ADR-0019: the limits, damaged and cut streams, bytes after the stream, the packer's bytes), `bundle-texts`
(v1.6.0, ADR-0020: what is not packed and not published), `confinement` /
`transparency-v2` / `keyring-provenance` (v1.4.0, ADR-0015), `key-continuity` (v1.5.1,
ADR-0016), `key-id-derivation` (v1.5.2, ADR-0017), `log-checkpoints` / `checkpoint-guide` (v1.5.2,
ADR-0018), `transport` (HTTP logic),
`extraction` (on-disk unpack),
`keyring-load` (disk `load()` + `KeyVersion` JSON round-trip), and `registry-uninstall-fs` (files
gone after uninstall)). `trust` has SHA-256 + RFC 8032 Ed25519 KAT vectors; `registry-persist`
/ `ratings-persist` do real on-disk round-trips; `agpkg-archive` packs + inspects a gzipped-ustar
`.agnos-agent` (cross-validated against the system `tar` both directions); `pipeline` runs
package→sign→log→verify→install and rejects tampered / digest-mismatch / untrusted / wrong-key.
Fuzz harness at `tests/mela.fcyr` covers every external-data parser (survive arbitrary bytes),
including a byte sweep over an archive with a PAX record, a GNU `L` entry and a ustar prefix
(v1.3.0), one over a cosigned checkpoint's JSON that also checks no changed checkpoint still
verifies (v1.5.2), and one over a gzipped bundle: with any byte changed or the end cut off it is
refused, or it still reads the same (v1.6.0).
Benchmarks at [`tests/mela.bcyr`](../../tests/mela.bcyr) (`cyrius bench`) /
[`docs/benchmarks-rust-v-cyrius.md`](../benchmarks-rust-v-cyrius.md). `cyrius test` is the gate.

## Dependencies

Direct (declared in `cyrius.cyml`):

- `[test] stdlib` (test / bench / fuzz compiles only, v1.5.0) — assert, bench.

- stdlib — string, fmt, alloc, vec, str, syscalls, io, args, hashmap, tagged, result,
  fnptr, trait, bayan (JSON codec), chrono, fs, freelist, slice, process, sakshi, ct, keccak,
  thread, thread_local, random, net, async, atomic, mmap, dynlib, fdlopen, regression,
  http, tls, ws, plus the folded stdlib bundles:
  - **sigil** (3.14.9) — Ed25519 + SHA-256 + hex (trust gate).
  - **sankoch** (2.10.2) — gzip/deflate/lz4 (the `.agnos-agent` packer; tar is hand-rolled
    ustar, ADR-0008). mela reads through its streaming decoder and packs through its streaming
    encoder (ADR-0019).
  - **sandhi** (1.14.10) — HTTP/HTTPS client (DNS resolver + TLS) backing the `remote_client`
    transport (ADR-0006).
- **agnostik** (`dist/agnostik.cyr`, tag 2.0.1) — shared-types crate; supplies the `AgentManifest`
  (2.x accessor names, `AgentManifest_<field>`). A consumer of `dist/mela.cyr` needs agnostik ≥ 2.0.0 and,
  since v1.6.0, cyrius ≥ 6.7.23.
- `dist/mela.deps` (consumer-facing sidecar) lists the stdlib leaves the bundle needs:
  thread_local, unicode, sigil, fs, sandhi, sankoch, freelist (v1.6.0), syscalls (v1.3.0:
  `sys_fchmod`, `STAT_MODE`). unicode came in through sigil → bayan with cyrius 6.7.18; 6.7.24's
  sigil and bayan include neither, so the sidecar names it.

## Consumers

- **ark** — first downstream consumer (package pull). ark 1.5.4 declares
  `[deps.mela] tag = "1.5.2" modules = ["dist/mela.cyr"]` on cyrius 6.7.18 and vendors that bundle
  unchanged; its suite passes with it (753/753). Moving to mela 1.6.0 also needs cyrius 6.7.23 or
  later.
  - `src/marketplace.cyr` calls `registry_client_new` + `mela_fetch_artifact` to download,
    `sanitize_filename` for the cache path, and `manifest_from_json` for the latest version;
    `src/ark_package.cyr` can take its trusted signer keys from a mela keyring directory.
  - Division of labor: mela validates name/version + builds URLs + fetches via its client; ark's
    native installer materializes the `.ark`.
  - The v1.0 consumer gate was met with mela 0.9.5 (2026-06-18, 263 ark tests). daimon was the
    alternative consumer, and was not needed for it.

## Next

See [`roadmap.md`](roadmap.md). **v1.1.x is complete**: the 2026-10-14 parity audit's twelve
defects are fixed, 202 of the Rust original's 204 tests are covered (2 N/A), every divergence is
decided (ADR-0013) and `rust-old/` is retired. CI runs test, fuzz, bench, an 88% coverage floor
(327/359 at v1.6.0), the API-surface snapshot (v1.5.0), the GNU tar cross-check and a live
transport check.

**v1.3.0** shipped Large bundles, part one, and **v1.6.0** part two (streaming, and bundles over
16 MiB). **v1.4.0** shipped the hardening residuals; its three trust follow-ups are
done: key continuity on upgrade (v1.5.1), and the `key_id` check and log checkpoints (v1.5.2).

**v1.5.0** shipped API and build hygiene. The **v1.x** backlog after it maps aarch64 and agnos
runtime (v1.7.0), and the unscheduled features (discovery, paid distribution).
