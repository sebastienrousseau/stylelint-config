# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- CI checks that the README keeps the portfolio template's sections.

### Changed

- The README follows the portfolio template, and its logo comes from cloudcdn.pro.

### Fixed

- `stylelint-config-standard` is a declared peer dependency, so npm installs it.
  Without it Stylelint could not load the rules. The install steps name it for
  package managers that do not install peers.
- The documentation no longer lists indentation and quote rules. They were
  removed in 0.0.7.
- The documentation header no longer shows a second search button that did
  nothing: the site's security policy blocks its inline script. The working
  search button, Ctrl+K and Cmd+K are unchanged.

## [0.0.10] - 2026-11-26

### Fixed

- The publish and security workflows run on Node 22. 0.0.9 raised
  `engines.node` to `>=22` for Stylelint 18, but its publish ran the
  tests on Node 20, where they failed (`Set.prototype.union` is Node
  22+), so 0.0.9 was never published to npm. 0.0.10 is the first npm
  release since 0.0.7: it requires Node 22 or newer (0.0.7 allowed 20)
  and is tested against Stylelint 18; the `stylelint` peer range is
  still `>=16.0.0`.

### Changed

- Requires `@sebastienrousseau/config-kit` 0.0.10, whose tarball checks
  read npm 12's `npm pack --json` output.
- The shared workflows are pinned to config `2e0b4fd`, whose OSV scan
  honours `.github/security-exceptions.json`.
- Development dependencies: `stylelint` 18.1.0 and
  `stylelint-config-standard` 41.1.0, and the GitHub Actions group.

## [0.0.9] - 2026-11-16

### Changed

- Synchronize version to 0.0.9 across the config family and merge dependency updates.

### Security

- `package-lock.json` moves fast-uri 3.1.7 to 3.1.9 and source-map-js 1.2.1 to 1.2.2 (Dependabot alerts: high, moderate).

## [0.0.7] - 2026-09-10

### Added

- `engines.node` declaring the supported floor. The README and its badge advertised
  a floor that no manifest stated; CI now proves it across Node 20, 22, 24 on
  Linux, macOS and Windows.
- Shared conformance suite via `@sebastienrousseau/config-kit`, replacing the
  per-repository boilerplate. It checks packaging, declared types against runtime
  shapes, dependency resolvability, tarball contents, licence headers, version
  coherence and documentation links.
- `.github/CODEOWNERS`, `.pre-commit-config.yaml`, `docs/packaging.md` and
  `docs/adr/` architecture decision records.
- `sideEffects: false`, so bundlers can drop the package when it is unused.

### Changed

- `index.mjs` now re-exports `index.cjs` instead of duplicating it, which makes the
  two entrypoints identical by construction.
- CI, publish, security and docs workflows are thin callers of reusable workflows in
  `sebastienrousseau/config`, so a gate added once applies to the whole family.
- The release pipeline no longer marks the npm publish step `continue-on-error`; a
  failed publish now fails the job instead of reporting green.

### Fixed

- `index.d.ts` is asserted against the runtime export shape in CI.
- Removed the `indentation`, `max-empty-lines` and `string-quotes` rules. Stylelint
  deleted them in 16, which this package requires, so every consumer saw three
  "Unknown rule" errors on every file. Formatting is Prettier's job.
- Corrected the OpenSSF Best Practices badge, which pointed at another project.

## [0.0.4] - 2026-09-07

### Added
- Repository Gold Standard compliance files (`AGENTS.md`, `DEVELOPMENT.md`, `GOVERNANCE.md`, `SUPPORT.md`, `CITATION.cff`, `KEYS.asc`, `Makefile`).
- Architecture documentation in `docs/ARCHITECTURE.md`.
- Dual licensing under Apache-2.0 OR MIT terms.
