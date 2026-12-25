# 0020 — Text that mela stores or packs is UTF-8

**Status**: Accepted
**Date**: 2026-12-24 (v1.6.0)

## Context

[ADR-0013](0013-decided-divergences-from-rust-old.md) §1 made every decoder as strict as serde, as
far as the JSON parser under it allowed. The parser in cyrius 6.7.18 let three things through that
serde refuses: raw control characters inside a string, text that is not UTF-8, and `-0` for an
integer. cyrius 6.7.24's parser refuses all three. mela follows it without a change of its own.

The encoders escape control characters and never write `-0`, but they write any other byte as it
is. A mela `Str` is any bytes, where a Rust `String` is always UTF-8. So with the stricter parser a
caller could store text that mela itself would then refuse to read, and the refusal covers the
whole file:

- one rating with such a review, and `rstore_load` returns 0 for the store;
- one package recorded with such a description, and the registry no longer opens. Each record also
  holds the package's install directory, so a registry under a path that is not UTF-8 does the same
  with its first package;
- one such log entry, and `tlog_from_json` refuses the exported log.

With cyrius 6.7.18 all three were read back.

In a bundle, the new parser alone would do this with such text:

- **In the manifest.** The bundle still packs, and `pipeline_install` refuses it. `pipeline_publish`
  signs it, cannot read the manifest back, and logs `unknown` 0.0.0 with an empty `key_id`, its
  fallback for any bytes it cannot read. The log only grows, so that entry stays. v1.5.2 logged the
  real name, version and key.
- **In the sandbox profile.** The bundle packs and installs, but `pipeline_extract_sandbox` returns 0
  for it, so what it asks for is not disclosed. v1.5.2 disclosed it.

## Decision

**Text that is not UTF-8 is refused where it would enter a store or a bundle, not where it is read.**

- `rstore_add_rating` returns 0 and adds nothing.
- `tlog_append` returns 0 and appends nothing. Until now it always returned an entry.
- `registry_save_index` returns a negative error and leaves the file on disk as it was.
  `registry_install` treats that like any failed save: the insert is undone and it returns 0.

**The packer reads back what it has just encoded.** `pipeline_package` and `pack_flutter_app` return
0, and `pack_flutter_app` writes nothing, unless mela's own decoders take the manifest and the
sandbox profile. Besides text that is not UTF-8, that refuses a `category` outside the enum, and a
manifest or a profile over `AGPKG_BUF_MAXLEN`, 16 MiB, which `agpkg_read_entry` would not return.

**`pipeline_publish` returns 0 for a bundle whose manifest it cannot read,** whatever the reason. It
signs nothing, logs nothing and leaves `sig_out` as it was. The packer's check does not cover a
bundle that v1.5.2 or another tool packed, nor one with a byte after its gzip stream
([ADR-0019](0019-streamed-bundles.md) §1). The `unknown` entry is gone for all of them.

`pipeline_package` now has more reasons to return 0, so every call that takes its bundle answers 0
for that 0: `pipeline_publish`, `pipeline_install`, `pipeline_extract_manifest`,
`pipeline_extract_sandbox`, `rc_publish` and `rc_publish_signed`. They read address 0 before, and
crashed.

The decoders keep the parser's rules. mela does not repair or replace bad bytes in what it reads.

A package from a bundle brings no such text: its manifest was decoded, so it is UTF-8. The registry's
own path can. **Under a root path that is not UTF-8, `pipeline_install` refuses every bundle** and
removes the files it extracted, where v1.5.2 installed them.

## Consequences

- **Positive**
  - No text that goes into a store can make the saved file unreadable.
  - Every entry that `pipeline_publish` logs carries the name, version and `key_id` of the bundle's
    own manifest.
  - A bundle that mela packs discloses what it asks for.
  - The decoders match serde on the three inputs above, as ADR-0013 intended.
- **Negative**
  - A file written before v1.6.0 that holds such text is refused after the upgrade. That takes a
    package or a rating whose text was not UTF-8, a registry path that is not, or a file edited by
    hand. The file is not overwritten: convert it to UTF-8 and it opens.
  - A registry has to live under a path that is UTF-8. One that does not has to be moved, with the
    new path written into each record's `install_dir`: uninstall removes the directory named there.
  - A caller of `tlog_append` that passes text from outside has to check for 0, and so does every
    caller of `pipeline_package` and `pipeline_publish`: after a 0 the signature buffer holds no
    signature.
  - A bundle that v1.5.2 packed with such text in its manifest no longer installs. Correct the text
    and pack it again.
- **Neutral**
  - The encoders themselves still write such text: a checkpoint, a key file, or a manifest or a
    sandbox profile that does not go through the packer. The reader refuses each of them alone, and
    nothing already stored is lost.
  - A log from an earlier version may hold `unknown` 0.0.0 entries. They still load and verify.
  - `pipeline_install` still does not look at the sandbox profile. A bundle from another packer
    whose `sandbox.json` is missing or does not decode installs, as in v1.5.2 (see the threat
    model).
  - A store can still be saved too large to read: the 1 MiB read limits are not checked when saving
    (see the roadmap).

## Alternatives considered

- **Replace bad bytes with U+FFFD when saving.** The log hashes its text, so an entry would stop
  verifying, and a changed package name would point at another package.
- **Check in the encoders.** They return a `Str`, with no way to fail that callers look for.
- **Leave it to the caller.** The one who passes the bad text is not the one who loses the store.
- **Check only the text when packing.** Decoding the whole object costs little and leaves no gap
  between what the packer accepts and what the reader does.
- **Keep the `unknown` entry for bundles that never had a readable manifest.** Nobody can find the
  package by such an entry, and mela installs none of those bundles.
  [ADR-0012](0012-fail-closed-install-and-transport.md) refused to pack what the installer would
  reject for the same reason: by then it is published, signed and logged as valid.
