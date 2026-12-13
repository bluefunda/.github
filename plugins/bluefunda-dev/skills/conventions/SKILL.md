---
name: conventions
description: BlueFunda org conventions for branches, commit messages, pull request titles and bodies, releases (release-please) and the main branch. Use before creating a branch, writing a commit message, opening or describing a pull request, or deciding how a change gets released in any bluefunda repository.
---

# BlueFunda conventions

These apply to every `bluefunda` repository. A repository's own `AGENTS.md` adds
repo-specific facts (build and test commands, secrets, layout); where the two
disagree, the repository's `AGENTS.md` wins for that repository.

## Branches

- `main` is protected: changes land only through a pull request with CI passing.
  Never push to `main`, never force-push it, and never merge a pull request
  yourself unless the user asks.
- Work on a branch named `feat/<short-description>` or `fix/<short-description>`
  (kebab-case). Use `fix/` for bug and security fixes, `feat/` for everything
  else, including docs, CI and chores.
- If you are on `main` when asked to commit, create a branch first.

## Commit messages and pull request titles

Use [Conventional Commits](https://www.conventionalcommits.org/):
`<type>[(scope)][!]: <description>`, imperative mood, lower-case description,
no trailing period. The PR title uses the same format: squash-merging uses it
as the commit on `main` that release-please reads, and `pr-title-check.yml`
rejects titles that do not match.

| Type | Use for | Releases? |
|---|---|---|
| `feat` | New user-facing capability | yes, minor bump |
| `fix` | Bug fix, including security fixes | yes, patch bump |
| `perf` | Performance improvement | yes, patch bump |
| `security` | Security hardening that does not need to ship on its own | no |
| `infra` | Infrastructure or tooling | no |
| `refactor` | Code change with no behavior change | no |
| `docs` | Documentation only | no |
| `test` | Tests only | no |
| `ci` | CI workflows | no |
| `chore` | Maintenance, dependency bumps | no |

`pr-title-check.yml` also accepts `build` and `style`.

- A security fix that must reach users is `fix:` or `fix(security):`, never
  `security:`: release-please does not cut a release for `security:` commits.
- A breaking change adds `!` after the type or scope (`feat!: ...`) and explains
  the break in a `BREAKING CHANGE:` footer.
- The scope is optional and names the area changed: `feat(auth): add SSO login`.

## Pull request body

Follow the org template (`.github/PULL_REQUEST_TEMPLATE.md`):

```markdown
## Summary
<1-3 sentences: what changed and why>

## Type
- [x] feature | fix | performance | security | infrastructure

## Customer Impact
<Who benefits? What problem does this solve? Plain English; leave blank for internal-only changes>

## Test Plan
- [x] <each check that was run, e.g. `make test` passes>
- [x] <specific verification for this change>
```

Tick only the one Type that applies. `Metrics` and `Marketing Notes` sections are
optional; delete them when they do not apply. If the work belongs to a
BlueRequests change request, reference it in the Summary (see the
`change-request` skill).

Label the PR to match its type (`feature`, `fix`, `performance`, `security`):
release-foundry uses the labels to structure release notes.

## Before you push

Run the repository's own checks (its `AGENTS.md` lists them, typically format,
vet/lint, test with the race detector, and build) and make sure they pass.
Do not commit secrets (`.env`, credentials, `.claude/settings.local.json`).

## Releases

Fully automated; never tag, create a GitHub release or edit `CHANGELOG.md` by hand.

1. Releasable commits (`feat`, `fix`, `perf`) merged to `main` make release-please
   open or update a release PR (`release-please--*`).
2. Merging that PR tags the release and runs the repository's release jobs
   (release notes, Docker image and gitops update, or GoReleaser and Homebrew).

## Shared CI

Repositories call the reusable workflows in `bluefunda/.github`
(`uses: bluefunda/.github/.github/workflows/<name>.yml@main`). Do not copy
workflow logic into a repository; change it in `bluefunda/.github` instead.
Go and base image versions are pinned there too, never in a repository.
