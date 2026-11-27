# Changelog

## [Unreleased]

### Changed

- The Docker image now runs PHP 8.6 (it was PHP 8.5). The PHAR and the
  library still support PHP 8.5 and are now also tested on PHP 8.6.

## [1.6.0] — 2026-10-28

This release aligns the parser with the fixes shipped in
[python-opentimestamps v0.5.0](https://github.com/opentimestamps/python-opentimestamps/releases/tag/python-opentimestamps-v0.5.0)
and [opentimestamps-client v0.8.0](https://github.com/opentimestamps/opentimestamps-client/releases/tag/opentimestamps-client-v0.8.0).
Of the issues they fix, three applied here; the others (calendar redirects,
whitelist bypass, unbounded varuints, oversized calendar responses, the Git
GnuPG wrapper) were already guarded against or out of scope.

### Security

- **A repeated operation within a node is rejected.** A fork whose two
  branches started with the same operation was parsed by binding the second
  branch over the first, silently dropping the first branch and its
  attestations. Such a proof is malformed (no serializer writes it) and now
  raises a `SerializationException`.
- **A calendar response must end with its timestamp.** Bytes after the
  timestamp in a calendar answer are now a calendar failure, as they already
  were in an `.ots` file.
- **Bitcoin block heights are bounded to 32 bits.** A proof naming a larger
  height raises a `SerializationException` (`BitcoinAttestation::MAX_HEIGHT`),
  so ElephStamp and the reference client accept the same proofs.

### Changed

- Documentation: Keccak-256 as a *file* hash is now described as an
  ElephStamp extension. The reference client refuses such proofs (an explicit
  error since `ots` 0.8.0, a crash before); ElephStamp keeps reading,
  upgrading and verifying them. See
  [README](README.md#one-extension) and [LIBRARY.md](LIBRARY.md#keccak-256).

## [1.5.0] — 2026-09-25

### Added

- **Batch upgrades and verifications.** `ElephStamp::upgradeMany()` polls a
  list of receipts in one pass, related or not, and returns one
  `UpgradeReport` per receipt: a calendar is asked once per distinct
  commitment, so the receipts of a `stampMany()` batch cost a single request
  per calendar, and the answers are checked against the blockchain in one
  batch. `ElephStamp::verifyMany()` and `Verifier::verifyMany()` do the same
  for verification, with an optional file per receipt, fetching the chain
  tip once and each block header once. See
  [LIBRARY.md](LIBRARY.md#upgrading-several-receipts-at-once).

### Changed

- `elephstamp upgrade` and `elephstamp verify` handle several proofs in one
  pass: one calendar request per commitment, one header fetch per block,
  however many proofs share them. Reports, JSON output and exit codes are
  unchanged.
- `Verifier::checkAnchors()` (and so every upgrade and verification) fetches
  a block header once per batch however many attestations name it, and does
  not ask again for a block the source could not provide.

## [1.4.0] — 2026-09-24

### Added

- **Ready-made CLI builds.** A standalone `elephstamp.phar` is attached to
  every GitHub release, with its SHA-256 checksum and a signed build
  provenance attestation (`gh attestation verify`). See
  [CLI-INSTALL.md](CLI-INSTALL.md#standalone-phar).
- **A Docker image of the CLI**, `julienboudry/elephstamp`, is published on
  Docker Hub for every release (`linux/amd64`, `linux/arm64`,
  `linux/riscv64`), built from that same PHAR on the Debian-based PHP image
  and attested the same way. See [CLI-INSTALL.md](CLI-INSTALL.md#docker-image)
  for volume mounting, running as your own user, and building it yourself.
- **Choice of hash algorithm.** `elephstamp stamp --hash=sha256|sha1|ripemd160|keccak256`
  chooses the algorithm a proof commits to the file with, for files as well
  as for `--digest`, whose expected length follows. The default stays
  SHA-256; the algorithm is never guessed from a digest's length.
- `HashOperation::fromName()` and `HashOperation::names()` resolve a hash
  operation from its name (`sha256`, `sha1`, `ripemd160`, `keccak256`), e.g.
  to feed the `hashOperation` constructor argument from user input.
- Keccak-256 is now computed, through the new `kornrunner/keccak` dependency
  (the Ethereum variant, not SHA3-256). A `keccak256` edge anywhere in a
  proof, Bitcoin path included, is verified and upgraded like any other
  operation instead of leaving its subtree unverifiable; proofs whose file
  hash is `keccak256` can be read, stamped and verified. As a file hash it
  holds the whole file in memory and runs at pure-PHP speed.
- `NativeHashOperation`, the base of the PHP-backed hash operations
  (`Sha1`, `Sha256`, `Ripemd160`), which hash files as a stream.
- **What the calendars received.** `elephstamp tree` groups the calendar
  branches under a `submitted to the calendars` node and flags the client's
  random nonce `(privacy nonce)`; a proof stamped with `--no-nonce` reads
  `(the file digest itself, no nonce)` instead. Proofs with a single calendar
  branch are drawn as before.
- `elephstamp info` reports the same digest on a new *Submitted digest* line,
  saying whether it hides the file digest behind a privacy nonce and whether
  it is the root of a multi-file batch; `info --json` carries it as
  `submission` (`digest`, `privacy_nonce`, `batch`), or `null` when a single
  calendar branch does not show it.
- `CalendarWhitelist::resolve()` returns the normalized URL to contact for an
  allowed calendar URI, or `null` when it is not allowed.
- The `curl` extension is now suggested in `composer.json` and recommended
  in the installation docs: with it, calendars, block explorers and nodes are
  contacted through curl (faster concurrent requests, HTTP/2) rather than PHP
  streams. It stays optional; the Docker image ships it.

### Changed

- The calendars a client stamps with (`calendarUrls`) are now always allowed
  to be contacted by `upgrade()`, on top of the upgrade whitelist. A private
  calendar no longer has to be listed again in `upgradeWhitelist`; passing
  `upgradeWhitelist: []` now means "only my own calendars".
- **Stricter upgrade whitelist patterns.** A glob must now be anchored to a
  domain: it has to be followed by at least two literal labels, the last one
  not numeric. Patterns such as `https://*`, `https://*.example` or
  `https://10.0.0.*`, which would let a hostile proof reach any host or a
  private network, now throw an `InvalidInputException` (the CLI's `-l` exits
  `1`). A pattern without a host is refused too. Hosts written without a glob,
  IP addresses included, are unaffected.
- **Strict URL parsing in the upgrade whitelist.** Patterns and proof URIs are
  now parsed as RFC 3986 (PHP's native URI extension) instead of
  `parse_url()`, and `upgrade()` contacts each calendar at the normalized URL
  it checked rather than at the raw URI from the proof, so no difference
  between URL parsers can send a request to another host. URIs the strict
  parser rejects (a backslash, a non-ASCII host) are skipped, and so are
  patterns: they now throw an `InvalidInputException`. An explicit `:443` is
  now treated as no port.
- `HashOperation::hashData()`, `hashStream()` and `hashChunks()` are now
  abstract: a custom hash operation implements them, or extends
  `NativeHashOperation` and names a PHP `hash()` algorithm as before.
- Documentation reorganised for newcomers: installing the CLI (PHAR, Docker,
  Composer, shell completion) now has its own guide, `CLI-INSTALL.md`; the
  README carries the library's installation and a fuller quick tour of both
  the CLI and the library; `LIBRARY.md` and `CLI.md` focus on usage, with a
  proper heading for every sub-part.

### Fixed

- `elephstamp verify --digest` now expects the digest in the algorithm the
  proof declares, instead of always a SHA-256 one: a SHA-1 or RIPEMD-160 proof
  can be checked against its 40-character digest. The error message names the
  expected length and algorithm.

## [1.3.0] — 2026-09-23

### Added

- **Verification against your own Bitcoin node.**
  `Verify\BitcoinRpcBlockHeaderSource` fetches block headers from any node
  speaking the Bitcoin Core JSON-RPC protocol (`getblockhash`,
  `getblockheader`, `getblockcount`), including a pruned node or a hosted RPC
  provider. Credentials go in the URL, as a user and password, or as the path
  to Bitcoin Core's `.cookie` file. Plain `http` is accepted for local and
  private hosts only; anything else must be `https`. The raw header's proof
  of work is checked locally, as with explorers, and a node can be
  cross-checked with explorers through `CrossCheckingBlockHeaderSource`.
- CLI: `verify` and `upgrade` gain `--node`, `--node-user`, `--node-password`
  and `--node-cookie`. `--node` alone replaces the explorer; together with
  `--explorer`, every source must agree.

### Changed

- CLI: the *Block headers* line of the `verify` report reads "trusted for
  block headers only" and no longer calls the source a third party, since it
  may now be your own node.
- CLI: `--json` is now a documented contract: the document is identical at
  every verbosity and every hash in it is complete. The JSON samples in
  `CLI.md` used to show abbreviated hashes the tool never actually produced.

## [1.2.0] — 2026-09-22

### Added

- **Calendar answers are verified before being merged.** `upgrade()` and
  `upgradeWithReport()` take two new parameters, `$verify` (default `true`)
  and `$requiredConfirmations`. An attestation returned by a calendar is now
  checked against the blockchain before it is merged into the proof; an answer
  that fails the check is not merged and the calendar stays pending.
- `Upgrade\UpgradeOutcome::Unconfirmed` (the block a calendar names is still
  too shallow) and `Upgrade\UpgradeOutcome::Unverifiable` (the answer could
  not be checked).
- `Upgrade\CalendarUpgradeResult::verified()`, `confirmations()` and
  `claimedBlockHeight()`.
- `Verify\Verifier::checkAnchors()` is now public: it checks a batch of
  Bitcoin attestations, whether they come from a receipt or from a calendar
  answer about to be merged. The chain tip is fetched once per batch.
- `Receipt::$path` — the `.ots` file a receipt was loaded from or last saved
  to, `null` for a receipt that never touched the disk. Set by `fromPath()`,
  `fromSplFileObject()` and `saveToPath()`.
- `Receipt::save()` — write the receipt back to its own file.
- CLI: `upgrade` gains `--no-verify`, `--min-confirmations`, `--explorer`/`-e`
  (repeatable, to require several explorers to agree) and `--explorer-url`.

### Changed

- The verification verdict is more tolerant: an attestation that disagrees no
  longer invalidates the whole proof when another attestation is verified.
  Disagreements are listed in `Verify\VerificationReport::mismatches()`.
- CLI: `--timeout` now also caps block explorer requests, not just calendars.
- `FakeCalendarClient` can reproduce the new upgrade scenarios (unconfirmed
  and unverifiable answers).
- Clearer package description in `composer.json`.

## [1.1.0] — 2026-09-19

### Added

- **The `elephstamp` command-line tool** (`bin/elephstamp`, Symfony Console)
  with the `stamp`, `upgrade`, `info`, `tree` and `calendars` commands,
  per-calendar reports and JSON output. Commands obtain their client through
  the `Console\ClientFactory` seam, so they can be tested against a fake
  calendar. `Console\Inspection\ProofInspector` provides the display analysis,
  built only from the public API.
- **Verification against the Bitcoin blockchain**: the `verify` command and
  the `Verify\` API — `Verifier`, `VerificationReport`, `Verdict`,
  `AnchorVerification` and `AnchorOutcome`.
- The `Verify\BlockHeaderSource` seam, with an Esplora driver
  (`EsploraBlockHeaderSource`, behind the `Explorer` enum for mempool.space
  and blockstream.info), `CrossCheckingBlockHeaderSource` to require several
  sources to agree, and `FakeBlockHeaderSource` for tests.
- `Verify\BlockHeader::fromRawHeader()` recomputes the block hash and checks
  the proof of work — this is what bounds the trust put in an explorer.
- `Exception\BlockSourceException`.
- `Upgrade\UpgradeReport`, `CalendarUpgradeResult` and `UpgradeOutcome`:
  `upgrade()` became a thin wrapper over the new `upgradeWithReport()`.
- Bitcoin transaction decoding: `Bitcoin\TransactionParser`, `AnchorLocator`,
  `BitcoinAnchor` and `BitcoinTransaction`.

### Changed

- Documentation split in three: `README.md` is now a short entry point, with
  the PHP API guide in `LIBRARY.md` and the command-line guide in `CLI.md`.
- Test suite moved from Pest 4 to Pest 5.

## [1.0.0] — 2026-07-15

First release.

### Added

- Wire format, byte-compatible with the reference implementation:
  `Serialization/`, `Operation/` (SHA-1, SHA-256, RIPEMD-160, Keccak-256,
  Append, Prepend, Reverse, Hexlify), `Attestation/`, `Timestamp`,
  `DetachedTimestampFile` and `Merkle/`. Round-trips are validated against
  genuine reference-client fixtures.
- The `ElephStamp` facade: stamping one or several files in a single Merkle
  tree, m-of-n calendar threshold, `upgrade()` and `Status`.
- The `Calendar\CalendarClient` batch seam, with a concurrent
  `HttpCalendarClient` built directly on the Symfony HTTP client (no PSR HTTP
  abstractions), and `FakeCalendarClient` for a deterministic, network-free
  fake mode with an explicit pending → confirmed lifecycle.
- `Random\RandomSource` (`CryptoRandomSource`, `DeterministicRandomSource`),
  on top of PHP's `Random\Randomizer`.
- Hardening: HTTPS-only `CalendarWhitelist` with port handling,
  case-insensitive and deduplicated calendar URLs, and an SSRF guard on the
  URIs embedded in an untrusted `.ots`; a receipt size cap
  (`Receipt::MAX_RECEIPT_BYTES`); a single calendar's transport error is
  captured in its `CalendarResponse` and can never abort a batch.
- GitHub Actions CI and Dependabot configuration.

[Unreleased]: https://github.com/CondorcetVote/Elephstamp/compare/v1.6.0...HEAD
[1.6.0]: https://github.com/CondorcetVote/Elephstamp/compare/v1.5.0...v1.6.0
[1.5.0]: https://github.com/CondorcetVote/Elephstamp/compare/v1.4.0...v1.5.0
[1.4.0]: https://github.com/CondorcetVote/Elephstamp/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/CondorcetVote/Elephstamp/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/CondorcetVote/Elephstamp/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/CondorcetVote/Elephstamp/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/CondorcetVote/Elephstamp/releases/tag/v1.0.0
