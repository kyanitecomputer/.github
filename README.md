# .github

Organization-wide defaults for [Kyanite](https://github.com/kyanitecomputer).

GitHub applies the community-health files in this repository
(`CONTRIBUTING.md`, `SECURITY.md`, `CODE_OF_CONDUCT.md`, issue templates, and the
pull-request template) to **every** repository in the organization that does not
provide its own. Maintain them here once instead of per repo.

- `profile/README.md` — renders on the organization landing page.
- `CONTRIBUTING.md`, `SECURITY.md`, `CODE_OF_CONDUCT.md` — org-wide defaults.
  The rules for LLMs are in [Using LLMs](CONTRIBUTING.md#using-llms); what an
  agent has to know about one repository is in the `AGENTS.md` of that repository.
- `.github/ISSUE_TEMPLATE/`, `.github/PULL_REQUEST_TEMPLATE.md` — default templates.
- `.github/workflows/go.yml` — reusable Go CI; `golangci.yml` is its shared lint
  configuration and `tools/` (module `kyanite-tools`, stdlib only) holds the
  `gostmt` and `commentcheck` checkers it runs. Callers pin the workflow by SHA,
  which pins the tools and the configuration with it.

Per-repository concerns (CI workflows, `CODEOWNERS`, `dependabot.yml`) live in
each repository, not here.
