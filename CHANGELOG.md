# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Added

- Generated Pi extension projects include `test/support/usage-log.ts` and its tests. Live tests
  use it to report the measured tokens and cost of every test and of the whole run, read from
  each test's Pi session before the session goes away.

### Security

- TypeScript, TypeScript CLI, and Pi extension projects pin Node.js 22.24.0, and their publish
  workflows stage packages with Node.js 26.15.0, which bundles npm 11.21.3. Both are the
  2026-12-09 Node.js security releases (for example CVE-2026-143941 and CVE-2026-143948).
- Go CLI projects pin Go 1.27.5, which fixes CVE-2026-97044, CVE-2026-97047, CVE-2026-97048,
  CVE-2026-97049, CVE-2026-97050, and CVE-2026-97053 in net/http, net/http/httputil,
  mime/multipart, and encoding/json.
- TypeScript, TypeScript CLI, and Pi extension projects pin npm 11.21.3. npm 11.21.0 bundles
  undici 6.29.0, which has the 2026-10-15 advisories, including GHSA-2m5v-pch6-74hx; npm 11.21.2
  and 11.21.3 bundle undici 6.29.1.
- Go CLI projects pin GoReleaser 2.20.6, which fixes the log redaction advisories
  GHSA-9r5f-rcwj-xjr9, GHSA-79fr-fm79-p6hc, and GHSA-5gw7-cgm7-rvfg.
- Generated projects pin jactionlint 2.7.2, which is built with Go 1.27.5. jactionlint 2.7.1 was
  built with Go 1.27.4 and carries GO-2026-7037, GO-2026-7038, GO-2026-7039, GO-2026-7049,
  GO-2026-7051, and GO-2026-7052.

### Changed

- Generate Pi extension projects for Pi `>=1.11.0 <1.12.0` with the Pi 1.11.0 development
  dependency. Generated `.npmrc` files exempt `@earendil-works/pi-schema`, a new Pi package, and
  `openai`, which Pi AI pins exactly, from the release-age gate. Generated `package.json` files no
  longer override undici, because Pi 1.6.0 and later depend on undici 8.12.4.
- Generated Pi extension projects run `npm audit --omit=dev` in their check task and CI until a
  Pi release ships a patched `semver`. Pi 1.11.0 updated `minimatch` to 11.0.13, but still pins
  `semver` 7.8.5 (GHSA-rfgr-cjwv-66j6) in the Pi development dependency, which fails the full
  audit. Their `.oxfmtrc.json` leaves `mise.toml` to `mise fmt`, so `npm run fmt` keeps the
  check task's multi-line array.
- Generated projects pin hk 2.16.0 with hk-config 0.23.0, Betterleaks 1.10.1, jactionlint 2.7.2,
  and zizmor 1.33.1. Their `pre-commit` hook keeps hk's recommended `fix = true` and
  `stash = "git"`. Hook steps now skip a nested repository that has no hk config of its own.
- Go CLI projects pin golangci-lint 2.16.0 and GoReleaser 2.20.6, and require
  golang.org/x/tools 0.54.0 and golang.org/x/vuln 1.11.0 for goimports and govulncheck.
- TypeScript, TypeScript CLI, and Pi extension projects generate @2h2d/oxlint-config 0.1.10 with
  Oxlint 1.98.0 and oxlint-tsgolint 7.0.2009, oxfmt 0.83.0, and @types/node 22.20.8.
- The generated Pi extension entry point names its unused parameter `_pi` instead of discarding
  it with `void pi;`, which oxlint-tsgolint 7.0.2009 reports under `no-meaningless-void-operator`.
- Generated CI, workflow audit, release, and publish workflows install mise 2026.12.6 with
  mise-action 5.6.1, and publish workflows set up Node.js with setup-node 7.2.0.

## [0.4.0] - 2026-10-27

### Added

- Generated projects include a `Workflow audit` workflow. Its `Online workflow audit` job runs
  Zizmor's online audits on pull requests, pushes to `main`, a daily schedule and manual dispatch.

### Changed

- Generate Pi extension projects for Pi `>=1.4.0 <1.5.0` with the Pi 1.4.0 development
  dependency.
- Generated projects lint GitHub Actions workflows with jactionlint 2.3.0 through hk-config
  0.16.0, in place of actionlint. Generated CI jobs set `timeout-minutes: 10`, which jactionlint's
  default profile requires.
- Generated Go CLI projects run CI as separate `Test` and `Lint` jobs. Every generated README
  names the CI checks to require on `main`, because `new` doesn't add required status checks.
- Generated CI, release and publish workflows install mise 2026.10.18 with mise-action 5.2.1.

### Fixed

- Generated projects no longer trust the eMudhra intermediate CAs whose private keys were
  compromised. Every template pins hk 2.8.0 with hk-config 0.15.0 and installs mise 2026.10.17 in
  CI. TypeScript, TypeScript CLI, and Pi extension projects pin Node.js 22.23.4 and npm 11.21.0, and
  their publish workflows stage packages with Node.js 26.12.1 and its bundled npm 11.20.0. Go CLI
  projects use Go 1.27.3 and GoReleaser 2.19.0, the first GoReleaser release built with it. Every
  generated Ubuntu workflow job first disables the emSign ECC Root CA - G3 and AAA Certificate
  Services roots, because GitHub-hosted runner images still trust them.
- Generated Pi extension projects override undici to 8.12.2. Pi 1.4.0 depends on undici 8.10.2,
  which has advisories GHSA-4qv8-2p9j-2685, GHSA-f72v-6w45-q472 and GHSA-xjj6-f33q-929c, so
  `npm audit` failed in new projects.

## [0.3.3] - 2026-10-17

### Added

- Generated Pi extension projects include `test/support/error-log.ts`. Live tests use it to report
  every extension error or warning notice, extension error, and failed response as a test
  diagnostic, without provider error text or credentials. Their `AGENTS.md` requires it and keeps
  tests in `test/*.test.ts`, test helpers in `test/support/`, and test data in `test/fixtures/`.

### Changed

- Generate Pi extension projects for Pi `>=1.3.0 <1.4.0` with the Pi 1.3.0 development
  dependency.

## [0.3.2] - 2026-10-15

### Changed

- Generate Go projects with Go 1.27.2 and hk-config 0.11.1. Go 1.27 binaries require macOS 13
  Ventura or later.
- Generate Pi extension projects for Pi `>=1.2.0 <1.3.0` with the Pi 1.2.0 development
  dependency. Their CI runs the full `npm audit` again, and their npm policy exempts
  `@anthropic-ai/sdk`, which Pi AI pins exactly, from the minimum release age.
- Generated Pi extension projects provide `mise run init`, which installs the locked npm
  dependencies and the hk Git hooks. Their README and CI use it instead of `npm install` and
  `npm ci`.
- Generate projects with hk-config 0.12.1, which fails a check when a required tool is missing
  instead of skipping it. TypeScript projects no longer add `node_modules/.bin` to `PATH` or define a
  `check` npm script; `mise run check` runs hk, the tests, `npm audit`, and the package dry run, and
  `ts` and `ts-cli` projects get `mise run init`. Go projects declare `goimports` as a Go tool.

### Fixed

- Generate projects with hk 2.5.0 and hk-config 0.14.0. In TypeScript, TypeScript CLI, and Pi
  extension projects, the Oxlint hook step no longer fails when Oxlint ignore patterns exclude every
  selected file. In every project, the large-file and case-conflict checks also cover binary files.

## [0.3.1] - 2026-10-03

### Changed

- Generate projects with hk 2.2.0 and zizmor 1.30.1. Generated workflows pin `jdx/mise-action`
  4.3.0 and mise 2026.9.14.
- Generate TypeScript, TypeScript CLI, and Pi extension projects with Node.js 22.23.3, npm 11.20.0,
  `@2h2d/oxlint-config` 0.1.2, Oxlint 1.85.0, `oxlint-tsgolint` 7.0.2003, oxfmt 0.70.0, and
  `@types/node` 22.20.4. Their npm publishing jobs use Node.js 26.10.0 with npm 11.19.1.
- Generate Go projects with Go 1.26.8, golangci-lint 2.14.0, GoReleaser 2.18.2, and
  `golang.org/x/vuln` 1.8.0.

## [0.3.0] - 2026-09-30

### Added

- The Pi extension release workflow creates the immutable GitHub release for each tag from the verified archive, its checksum, and the version's changelog section.
- Generate projects with default-branch CI for audits, checks, tests, and build or package
  validation.
- Generate projects with a `mise run check` task that runs the complete non-writing validation.

### Changed

- Generate projects with hk-config 0.11.0 and hk 2.0.1. Generated workflows pin mise 2026.9.11,
  which installs hk 2 through the locked packslip backend.
- Generate Go projects with Go 1.26.7 and golangci-lint 2.13.1.
- Generate Pi packages against `@earendil-works/pi-coding-agent` 0.99.1 with the peer range
  `>=0.99.1 <0.100.0`. The minimum-release-age policy allows its telemetry, MCP, codemode, and
  chord packages. Generated agent instructions support only the Pi version the package develops against.
  Generated CI audits production dependencies only until a Pi release ships brace-expansion
  5.0.12 or later, because Pi 0.99.1 pins a vulnerable development-only copy.

### Fixed

- Format generated TypeScript and Pi extension projects with oxfmt during setup, so project names
  that lengthen interpolated lines no longer fail the first formatting check.
- Format the generated Pi extension `scripts/release-notes.ts` with oxfmt so project generation
  passes its initial `npm run check`.

### Security

- Generate Go projects with gosec enabled through golangci-lint and a module-pinned govulncheck
  tool enforced by shared hk checks.
- Generate Go projects with Go 1.26.7 to include the latest standard-library security fixes in the
  1.26 release line.

## [0.2.0] - 2026-08-27

### Added

- Generate Go CLI projects with a local SSH-signed release command and reproducible darwin/linux
  archives for amd64 and arm64.
- Configure generated GitHub repositories with shared branch, release-tag, and tag-only release
  environment controls.
- Generate npm projects with the shared `@2h2d/oxlint-config` strict policy.

### Changed

- Generate projects with hk-config 0.8.0, hk 1.56.0, and Betterleaks 1.8.1.
- Generate TypeScript projects with `@2h2d/oxlint-config` 0.1.1, Oxlint 1.79, and Oxfmt 0.64.
- Generate Pi packages against `@earendil-works/pi-coding-agent` 0.84.2.
- Generate TypeScript projects with the shared `@2h2d/ts-config` compiler policy.
- Generate TypeScript projects with the stable `@2h2d/oxlint-config` 0.1.0 ruleset.
- Generate TypeScript projects with `@2h2d/oxlint-config` 0.1.0-alpha.12, inherit its complete
  strict configuration, and attach named rejection-handler diagnostics to Promise call sites.
- Generate TypeScript projects with `@2h2d/oxlint-config` 0.1.0-alpha.6 so heuristic
  silent-error findings remain advisory.
- Generate projects with `@2h2d/oxlint-config` 0.1.0-alpha.2 and unused suppression
  reporting.
- Generate npm projects with Oxlint 1.78, Oxfmt 0.63, and `@2h2d/oxlint-config` 0.1.0-alpha.1.

### Fixed

- Reject primitive JSON values where generated release scripts require package metadata objects.

### Security

- Restrict GitHub release creation to protected tag-push events while retaining signed release
  commit and `main` ancestry validation.
- Give generated Go projects exact archive-content manifests, normalized metadata, checksums,
  immutable artifact-ID transfer, separate read-only and credentialed jobs, conditional public
  attestations, and repository-wide code ownership.

## [0.1.0] - 2026-08-10

### Added

- Provide production-ready `ts`, `ts-cli`, `go-cli`, and `pi-extension` project templates with
  pinned toolchains, tests, quality gates, release workflows, and project documentation.
- Let npm templates reserve package names and publish an initial prerelease after successful project
  and repository creation.
- Generate Pi packages against `@earendil-works/pi-coding-agent` 0.84.1 and Go CLIs with Cobra and
  GoReleaser.

### Security

- Give generated npm packages reproducible SSH-signed release digests, exact package-content
  allowlists, separate read-only build and credentialed staging jobs, artifact attestations, and npm
  provenance.
- Suppress npm lifecycle scripts during release packaging, enforce minimum dependency release ages,
  and include Betterleaks, actionlint, and zizmor in generated quality gates.
- Protect template release policy with repository-wide code ownership, signed release commits,
  read-only third-party validation, and environment-gated GitHub release creation.
