# Agent Instructions

- This project is a Pi package with a TypeScript extension entrypoint.
- Pi extensions run with full system permissions; keep side effects explicit and documented.
- Support only the Pi version the package is developed and validated against. When adopting a new
  Pi release, raise the Pi peer minimum to it and remove fallbacks, feature detection, and tests
  that exist only for older Pi runtimes.
- Run `mise run check` before committing meaningful code changes. It runs `hk check --all --check`, `npm test`, `npm audit`, and `npm run pack:dry`.
- Run `npm run pack:dry` to inspect the npm package contents before release.
- Keep `.github/npm-package-files` synchronized with every intentional package-content change; local release validation and both CI jobs enforce it exactly.
- Use Conventional Commits and maintain `CHANGELOG.md` in Keep a Changelog style; add entries for `feat:` and `fix:` changes under `Unreleased`.
- Keep changelog entries under `Unreleased` for prereleases and move them into a release section only for stable releases.
- Use `npm run release -- <version>` to build the release package locally, create an SSH-signed `release: v<version>` commit containing its `Npm-Artifact-SHA256` trailer, verify a clean rebuild, and create the matching lightweight tag.
- Push the release commit and tag atomically; do not use `git tag -a`, `git tag -s`, `git tag -m`, or `cog bump --annotated`.
- Push stable or prerelease `v<version>` tags and let CI build and stage the package with trusted publishing and provenance, then create the immutable GitHub release from the verified archive and the version's changelog section. Never create GitHub releases by hand. Stable versions use `latest`; prereleases derive a non-`latest` dist-tag from their first prerelease identifier.
- Live tests report every error they meet as a test diagnostic, even when they pass: extension error and warning notices, extension errors, and failed responses. Use `test/support/error-log.ts`. Summarize failed responses by stop reason, HTTP status, and error category; never print provider error text or credentials.
- Live tests report the measured usage and cost of every test and of the whole run through `test/support/usage-log.ts`. Read it from each test's Pi session before the session goes away, also when the test fails, and add every billed request made outside a session.
- Keep tests in `test/*.test.ts`, code that tests import or load into Pi in `test/support/`, and test data in `test/fixtures/`.
