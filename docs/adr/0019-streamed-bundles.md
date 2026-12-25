# 0019 — Large bundles, part two: streamed bundles under mela's own ceiling

**Status**: Accepted
**Date**: 2026-12-24 (v1.6.0)

## Context

[ADR-0014](0014-large-bundles-names-modes-limits.md) shipped everything about large bundles except
size. Two things in sankoch stood in the way, and both were filed there:

- its gzip decoders stopped at 16 MiB of output, whatever buffer the caller passed;
- they wrote into one contiguous buffer, so a reader had to hold the whole tar.

So a bundle whose tar was over 16 MiB neither packed nor installed, which left out the larger
Flutter engines. Every read of a bundle, however small, took a 16 MiB buffer from a heap that never
frees.

sankoch 2.10.2, which comes with cyrius 6.7.24, has neither limit. `gzip_decompress_capped` takes
the caller's ceiling, and `gzip_dec_init_drain` decodes through a 96 KiB ring that the caller
empties as it fills. Its encoder already took input in pieces.

With the 16 MiB gone, mela has to pick its own ceiling. The archive is read before the signature
is checked (the publisher's `key_id` is inside it), so mela's own limits are all that stands between
an unsigned file and the machine's memory and CPU time.

## Decision

**Bundles are read and packed as streams, and mela sets its own limits: 512 MiB of tar and 32,768
headers.** The format, the signature, the digest, the names, the modes and mela's own rules for a
malformed archive do not change. One rule of the gzip decoder under it does, with the toolchain
(§1).

### 1. Reading

The tar cursor of ADR-0014 §5 now pulls its bytes from the gzip stream. It holds sankoch's 96 KiB
ring, one header and one 64 KiB block.

- **The archive is still validated whole before anything is written.** `_agpkg_open` walks it to
  the end, reads the gzip stream out and checks its CRC-32 and length. Only then does the second
  pass inflate it again and write each file as it comes.
- That is two inflates per install, where v1.3.0 to v1.5.2 did one.
- **The verdict comes at the end.** Bytes taken from the stream are not verified until its trailer
  is, so nothing the walk reports is used before the walk has said the archive is whole.
- **A single byte after the gzip stream now counts.** If exactly one byte follows it and that byte
  is not zero, a newline for example, the bundle is refused. v1.5.2, built with cyrius 6.7.18,
  ignored that byte. The change is sankoch's (2.10.0) and has nothing to do with streaming:
  `gzip -d` reads such a byte as the start of another stream that is cut off, and sankoch now does
  the same. Zeros, and two or more bytes that do not start a gzip stream, are ignored as before.
  mela adds no exception: its packer never writes such a byte, and a file that `gzip -d` calls cut
  short is not one to install.

### 2. Limits

| Constant | Value | What it bounds |
|---|---|---|
| `AGPKG_MAX_PACKAGE_SIZE` | 100 MiB | the compressed bundle, as before; `agpkg_inspect(path)` now reads files up to this size (it stopped at 16 MiB) |
| `AGPKG_UNPACKED_MAX` *(new)* | 512 MiB | the whole inflated stream, what follows the end of the archive included |
| `AGPKG_ENTRIES_MAX` *(new)* | 32,768 | tar headers, extension entries included |
| `AGPKG_BUF_MAXLEN` | 16 MiB | one entry returned in memory by `agpkg_read_entry`, the manifest included; it was the ceiling on the whole tar |

- **512 MiB** is five times the compressed cap and the default of sankoch's own tar reader. It
  bounds what an install writes to disk. Memory does not follow it, since the tar is never held.
- **CPU time is bounded by the compressed size, and only loosely.** Reading through a bundle with
  100 MB of a real shared library in it took 0.75 s of CPU, and one with 512 MiB of zeros 0.49 s.
  But the time also follows the number of deflate blocks, and a block that holds nothing can be
  90 bits long. A bundle of 100 MiB made of 9.3 million such blocks, with a tar of 2,048 bytes at
  its end, took 104 s. It is within every limit above. v1.5.2 took 168 s for the same bytes, so
  this is not new. It was the slowest of six kinds of bundle tried; there may be slower ones. An
  unsigned bundle can cost this much before it is refused, and the threat model lists it as a known
  gap.
- **32,768 headers** is the most a 16 MiB archive could hold, at 512 bytes each. No bundle that
  installed before has more, and the higher ceiling lets an unsigned bundle make mela remember no
  more names than before.
- **One `path` is copied per PAX record block**, the last one. A 64 KiB block can hold 6,000 of
  them, and each used to cost an allocation.

### 3. Packing

`pack_flutter_app` sizes the archive from `stat`, then reads each file 64 KiB at a time into the
gzip encoder. It refuses what is over the installer's limits: a bundle over 100 MiB, a tar over
512 MiB, or more than 32,768 entries. A file that cannot be read, or that has changed size since
it was measured, fails the pack.

The compressed bundle itself is still held in memory, because sankoch's encoder writes into one
buffer. That is at most 100 MiB.

### 4. The tar reader stays mela's

ADR-0014 left open whether to switch to sankoch's `tar_open_gzip` once it streamed. It streams now,
under a ceiling the caller passes, and mela still does not use it. It has its own rules about which
paths are safe, which entries are errors and which are skipped, and the parity suite pins mela's:
strict octal fields, rejected duplicates, long names, skipped links. mela uses the decoder under
it.

## Consequences

- **Positive**
  - Bundles up to 512 MiB of tar pack and install. With a 100 MB engine (the start of a real
    shared library), packing takes 4.8 s of CPU and peaks at 29 MB of memory; extracting takes
    1.5 s and peaks at 28 MB. The bundle, 27 MB, is most of both.
  - Memory no longer follows the size of the content. With a 15 MB engine, packing peaks at 11 MB
    (34 to 36 MB in v1.5.2) and extracting at 11 MB (22 to 26 MB).
  - Reading a small bundle no longer takes a 16 MiB buffer.
- **Negative**
  - An install inflates twice. On the same toolchain that doubles the time to extract: 0.11 s to
    0.22 s of CPU for a 15 MB engine. v1.5.2 as released took 0.63 s for it, since it was built with
    cyrius 6.7.18, whose sankoch inflates more slowly.
  - A caller that relied on a refusal at 16 MiB of tar now gets an install up to 512 MiB. The
    storage quota (`registry_set_storage_quota`) is the control for disk space, and is checked on
    the extracted size before any write, as before.
  - An unsigned bundle whose tar is over 16 MiB used to be refused at that point, and is now read
    to its end first. The costliest bundle measured does not depend on that: see §2.
  - A bundle with one byte that is not zero after its gzip stream no longer installs (§1).
- **Neutral**
  - `agpkg_read_entry` returns 0 for an entry over 16 MiB. No such entry could be read before
    either: its archive was refused.
  - Entries from the reader (`tentry_data`) carry no data pointer. No public function returned
    them.

## Alternatives considered

- **`gzip_decompress_capped` with a larger buffer.** The smallest change, but an unsigned bundle
  could then make mela hold its whole tar.
- **Keep the tar in memory when it is small, and stream only large ones.** It saves the second
  inflate for small bundles, and puts two readers at the trust boundary where one is fuzzed.
- **Write while validating, into a staging directory renamed at the end.** One inflate, but it
  writes bytes that no check has passed yet, and the confinement of
  [ADR-0015](0015-confined-extraction-and-transparency-hash-v2.md) would have to cover the staging
  directory and the rename too.
- **A limit on the compression ratio.** sankoch offers one. Ordinary assets (zero padding, tables)
  compress past any ratio that would stop a bomb, and the ceiling already bounds what one inflates
  to. It would not stop the slow bundle of §2 either, which inflates to less than its own size.
- **A limit on CPU time.** The verdict on a bundle would then depend on the machine and its load. A
  service that reads bundles from strangers can put its own limit on the process.
- **No limit of our own.** The quota is off by default and is checked only after the signature, so
  nothing would bound what an unsigned file inflates to.
