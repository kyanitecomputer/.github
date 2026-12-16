# Contributing to Kyanite

Thanks for your interest in contributing. These guidelines apply to every
repository in the [Kyanite](https://github.com/kyanitecomputer) organization.

Everything here is **experimental** — interfaces move fast. If you plan a large
change, open an issue first so we can agree on direction before you invest time.

## Ground rules

- Be respectful. This project follows the [Code of Conduct](CODE_OF_CONDUCT.md).
- Keep changes focused. One logical change per pull request.
- Match the style and structure of the code around you.

## Building and testing

CI runs the **same [Dagger](https://dagger.io) pipeline you run locally**, so if
it passes on your machine it passes in CI. Install Dagger, then from a repo:

```sh
dagger call check      # lint + test + build (see the repo's dagger.json for functions)
```

Language-specific tooling (also invoked by the Dagger pipeline):

- **Go:** `gofmt`, `go vet`, `golangci-lint`, `go test ./...`. CI runs them
  from the reusable [Go workflow](.github/workflows/go.yml), which lints with
  the shared [golangci.yml](golangci.yml) unless the repository has its own
  `.golangci.yml`, and checks comments with `commentcheck` (see below).
- **Rust:** `cargo fmt --check`, `cargo clippy -- -D warnings`, `cargo test`
- **C:** `cppcheck` and the host unit tests (`make check`)
- **Web:** `biome check`, build, and Playwright end-to-end tests

How tests are written and run, and the helpers to use, is in the
[testing guide](TESTING.md).

## Comments

Code says what it does; a comment says what the code cannot. A comment that is
wrong is worse than none, so every comment is a liability to keep in step with
the code, and the fewer there are, the fewer go stale.

- **Say why, not what.** Explain a reason, an invariant, a hardware quirk or a
  trap that the next reader would not see. If a comment restates the next
  line, delete it, or rename things until the code says it.
- **Doc comments are godoc.** Every exported name has one, and its first
  sentence starts with that name and ends in a period (`// Server serves ...`).
  Describe the contract: what callers may rely on, what they must provide,
  what happens on error, and who owns what. Not how it is implemented.
- **Inline comments are short.** At most three lines inside a function body.
  If it takes more, the explanation belongs in the doc comment, in a named
  helper, or in a design document that the comment links to.
- **Cite hardware facts.** A register quirk, an ordering requirement or a timing
  rule names its source: the datasheet section, the erratum or the commit that
  found it. A table copied from a datasheet is the one case for a long inline
  comment; mark it `//commentcheck:ok <reason>`.
- **Change comments with the code.** A change that makes a nearby comment untrue
  fixes or deletes the comment in the same commit. Reviewers check this.
- **No commented-out code.** Git remembers it.
- **No narration.** No `// Step 1: ...`, no change history (`// now uses X`,
  `// added for Y`) and no plans. The commit message is where history goes.
- **TODOs name an issue.** `TODO(#123)`, `TODO(owner/repo#123)` or
  `TODO(https://...)`. Without an issue it is a wish, not a task; open the
  issue or drop the note.

In Go repositories CI enforces what a tool can: `golangci-lint` checks the
form of doc comments, the full stop, spelling, duplicated words, commented-out
code and `//nolint` directives (which must name the linter and say why), and
`commentcheck` the length limit and the issue on every TODO. Whether a comment
is still true, and whether it earns its place, is for the author and the
reviewer.

## Commits

- Use [Conventional Commits](https://www.conventionalcommits.org/):
  `type(scope): summary` — e.g. `feat(spi): add 4-byte FMC driver`.
  Common types: `feat`, `fix`, `docs`, `refactor`, `perf`, `test`, `build`,
  `ci`, `chore`.
- Keep each commit self-contained and building.

## Developer Certificate of Origin (DCO)

We use the [DCO](https://developercertificate.org/) instead of a CLA. Every
commit must be signed off, certifying you have the right to submit it under the
project license:

```sh
git commit -s -m "feat(scope): summary"
```

This appends a `Signed-off-by: Your Name <you@example.com>` trailer. Use a real
name and a reachable email.

## License and file headers

Contributions are dual-licensed under **Apache-2.0 OR MIT** — the same terms as
the project (inbound = outbound). By submitting a contribution you agree to
license it under both.

New source files should carry an SPDX header, for example:

```
// SPDX-License-Identifier: Apache-2.0 OR MIT
// Copyright (c) The Kyanite Authors
```

## Pull requests

1. Fork and branch from the default branch.
2. Make your change; add or update tests (see the [testing guide](TESTING.md)).
3. Ensure `dagger call check` passes locally.
4. Sign off your commits (DCO) and use Conventional Commit messages.
5. Open the PR, describe the change, and link any related issues.

A maintainer will review. Thanks for contributing!

`main` needs one approving review. While the project has a single maintainer,
the github-actions bot approves a maintainer's own PRs once every check on the
head commit passed and no reviewer asked for changes (`approve.yml`); a new
push dismisses that approval until CI passes again. PRs from anyone else need
a maintainer's review.
