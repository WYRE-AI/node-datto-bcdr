## [2.0.3](https://github.com/WYRE-AI/node-datto-bcdr/compare/v2.0.2...v2.0.3) (2026-08-25)


### Bug Fixes

* migrate to WYRE-AI org (npm scope, ghcr namespace, registry) ([#52](https://github.com/WYRE-AI/node-datto-bcdr/issues/52)) ([8476d8e](https://github.com/WYRE-AI/node-datto-bcdr/commit/8476d8e0ffd0488dc0a2f4790a39e085c3296e69))

## [2.0.2](https://github.com/WYRE-AI/node-datto-bcdr/compare/v2.0.1...v2.0.2) (2026-07-15)


### Bug Fixes

* use live activity-log and per-device alert endpoints ([#43](https://github.com/WYRE-AI/node-datto-bcdr/issues/43)) ([1d4c25a](https://github.com/WYRE-AI/node-datto-bcdr/commit/1d4c25a146dae625e0d1dfe242bf5372e8f57a2b)), closes [WYRE-AI/datto-bcdr-mcp#54](https://github.com/WYRE-AI/datto-bcdr-mcp/issues/54) [WYRE-AI/datto-bcdr-mcp#55](https://github.com/WYRE-AI/datto-bcdr-mcp/issues/55)

## [2.0.1](https://github.com/WYRE-AI/node-datto-bcdr/compare/v2.0.0...v2.0.1) (2026-06-22)


### Bug Fixes

* **tsconfig:** restore include/exclude globs ([#35](https://github.com/WYRE-AI/node-datto-bcdr/issues/35)) ([c1f449e](https://github.com/WYRE-AI/node-datto-bcdr/commit/c1f449e873bab4ff9182afbfc78016c953de4158))

# [2.0.0](https://github.com/WYRE-AI/node-datto-bcdr/compare/v1.0.1...v2.0.0) (2026-06-11)


### Bug Fixes

* **auth:** use HTTP Basic auth instead of custom HMAC signing ([#25](https://github.com/WYRE-AI/node-datto-bcdr/issues/25)) ([c679450](https://github.com/WYRE-AI/node-datto-bcdr/commit/c679450ccc5dbdb6e4a4841ee5c630b3eadc9ffb))


### BREAKING CHANGES

* **auth:** Removed computeSignature from public exports and changed buildSignedHeaders to take only (publicKey, privateKey).

## [1.0.1](https://github.com/WYRE-AI/node-datto-bcdr/compare/v1.0.0...v1.0.1) (2026-05-20)


### Bug Fixes

* address medium/low review findings ([#2](https://github.com/WYRE-AI/node-datto-bcdr/issues/2)) ([0b939e9](https://github.com/WYRE-AI/node-datto-bcdr/commit/0b939e98f17e9227764b65cfc8d66ba22b0f3b1c))

# 1.0.0 (2026-04-30)


### Features

* initial SDK scaffold for Datto BCDR API ([e44b8ce](https://github.com/WYRE-AI/node-datto-bcdr/commit/e44b8ce8c1e6b30d324d2469f5b5a0248830fa36))

# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Security

- Bump vite to 8.4.3 (via lockfile refresh) to fix CVE-2026-140097 / GHSA-p4f5-76q4-ffq7 in the dev server (WYREAI-2194).

### Changed

- **Release workflow no longer persists a write-scoped git credential across `npm ci`.** The release job declares `contents: write`, which overrides this repo's read-only default workflow permission, so `actions/checkout`'s default persisted credential was write-scoped and lived in `.git/config` through dependency install, build and test — readable by any compromised dependency lifecycle script. `persist-credentials: false` is semantic-release's own documented GitHub Actions recipe; it authenticates its pushes from `GITHUB_TOKEN` directly and never needed the persisted credential. (CWE-250)

### Fixed

- Fixed authentication failure by switching from custom HMAC-SHA256 signing to HTTP Basic auth. The Datto BCDR API expects Basic authentication (public key = username, secret key = password), not custom HMAC headers. This resolves universal HTTP 401 authentication failures.

## [0.1.0]

### Added

- Initial release of the Datto BCDR SDK with HMAC-SHA256 request signing, sliding-window rate limiting, pagination, and typed resource clients.
