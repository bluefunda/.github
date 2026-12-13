# bluefunda/.github

Org-wide GitHub configuration: reusable workflows, PR templates, Claude Code commands, and branch protection defaults.

---

## Pipeline Overview

Every bluefunda Go repo should follow this end-to-end flow:

> **Note:** most repos still call the duplicate copies of these workflows in `bluefunda/release-foundry`, which don't apply the version pins or the Dockerfile check. Consolidation is tracked in [#32](https://github.com/bluefunda/.github/issues/32).

```
PR opened
  └─ go-review.yml          advisory BlueFunda AI (bai) review posted as PR comment (non-blocking)
  └─ pr-title-check.yml     conventional commit format enforced

PR merged to main
  └─ go-ci.yml              build, test (race detector), lint

Push to main
  └─ release-please.yml     bumps version, updates CHANGELOG, opens release PR

Release PR merged
  └─ docker-deploy.yml      builds image → pushes to GHCR → updates gitops repo
  └─ github-release-notes.yml   generates structured release notes → populates GitHub release body
```

The gitops repo is watched by [Komodo](https://komo.do) — it deploys automatically when the compose file is updated.

---

## Reusable Workflows

All workflows are in [`.github/workflows/`](.github/workflows/) and consumed via:

```
uses: bluefunda/.github/.github/workflows/<name>.yml@main
```

| Workflow | Trigger point | Purpose |
|---|---|---|
| `go-review.yml` | PR opened / updated | Advisory review comment by BlueFunda AI (`bai`) |
| `go-ci.yml` | PR + push to main | Build, test, lint |
| `release-please.yml` | Push to main | Version bump + CHANGELOG + release PR |
| `docker-deploy.yml` | After release | Check Dockerfile standard, build image, push GHCR, update gitops |
| `github-release-notes.yml` | After release | Generate release notes via release-foundry |
| `go-binary-release.yml` | After release | GoReleaser binary + Homebrew tap |
| `pr-title-check.yml` | PR opened / updated | Enforce conventional commit titles |
| `cloudflare-pages.yml` | PR + push to main (+ schedule) | Build a static site (Hugo/Node) and deploy it to Cloudflare Pages; PRs get preview deployments |
| `notify-kb.yml` | Push to main touching docs | Ask `bluefunda/kb` to resync repo docs (repository dispatch) |

---

## Setting Up a New Repo

Copy the workflow stubs from [`template-go`](https://github.com/bluefunda/template-go) — they are pre-wired to call the workflows above.

```
.github/workflows/
  ci.yml              → go-ci.yml
  go-review.yml       → go-review.yml
  pr-title-check.yml  → pr-title-check.yml
  release-please.yml  → release-please.yml + github-release-notes.yml chain
                        (docker-deploy job commented out — uncomment if deploying via Komodo)
```

Images must follow the [Dockerfile standard](docs/dockerfile.md) — `docker-deploy.yml` checks it on every release.

Go and base image versions come from the [org version pins](docs/versions.md) — bump them in one file here and the next build of every repo using these workflows picks them up.

Required org secrets (already configured for private repos):

| Secret | Used by |
|---|---|
| `GH_PAT` | All workflows that push commits or access private modules |
| `BAI_CLIENT_SECRET` (+ `BAI_CLIENT_ID` if not `bai-review`) | `go-review.yml`, `ts-review.yml`: the reviewing service user's confidential Keycloak client (client-credentials grant) |

---

## Static Sites (Cloudflare Pages)

`cloudflare-pages.yml` builds a static site and deploys it with `wrangler pages deploy` (direct upload). Pushes to the project's production branch deploy production; PRs and other branches get a preview deployment named after their branch, so each PR gets a preview URL. The deployment URL is a workflow output and is written to the job summary.

```yaml
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  deploy:
    uses: bluefunda/.github/.github/workflows/cloudflare-pages.yml@main
    permissions:
      contents: read
      deployments: write
    with:
      project-name: docs        # Cloudflare Pages project
      runner: self-hosted       # private repos; see below
      # hugo-version: 0.161.1   # default: org pin
      # build-command: hugo --minify
      # output-dir: public
    secrets:
      CLOUDFLARE_API_TOKEN: ${{ secrets.CLOUDFLARE_API_TOKEN }}
      CLOUDFLARE_ACCOUNT_ID: ${{ secrets.CLOUDFLARE_ACCOUNT_ID }}
```

- **Build steps** run in this order: Node, Hugo (`hugo: false` skips it), Dart Sass (`dart-sass-version` + `dart-sass-sha256`), cosign (`cosign-version`), `npm ci` (`npm-ci: true`), `pre-build-command`, `build-command`, `post-build-command`. The commands get `PAGES_BRANCH` (and `CF_PAGES_BRANCH`, as Cloudflare's builder sets it) and, if the caller passes `GH_PAT`, `GH_TOKEN`/`GITHUB_TOKEN`. Use `[ "$GITHUB_EVENT_NAME" = pull_request ]` in a command for PR-only or production-only work.
- **Versions:** Hugo and Node default to the [org pins](docs/versions.md); `hugo-version` / `node-version` override them.
- **Runner:** private repos run on `self-hosted`. Pass `runner: self-hosted` explicitly if the caller has a `schedule` trigger: scheduled events carry no repository, so visibility can't be read.
- **Dependabot** runs get no Cloudflare secrets: the site is built but not deployed. Any other run without the secrets fails with a clear error.
- **One deployer per project.** If the Cloudflare Pages project is connected to the repo with Git, turn off its automatic deployments before switching (Workers & Pages → project → Settings → Builds → Branch control: untick *Enable automatic production branch deployments*, set *Preview branch* to *None*), or every push deploys twice.
- Add `concurrency` in the caller if runs on one ref must not overlap.

`notify-kb.yml` lets a repo trigger a kb docs sync on merge instead of waiting for kb's daily sync:

```yaml
on:
  push:
    branches: [main]
    paths: ["docs/**", "README.md"]

jobs:
  notify-kb:
    uses: bluefunda/.github/.github/workflows/notify-kb.yml@main
    secrets:
      token: ${{ secrets.KB_DISPATCH_TOKEN }}
```

---

## Claude Code Commands

[`.claude/commands/go-review.md`](.claude/commands/go-review.md) — the `/go-review` slash command prompt. Available in any Claude Code session opened in a bluefunda repo. The CI review (`go-review.yml`) fetches its checklist sections (1–7) at runtime and wraps them in [`review/pr-review.md`](review/pr-review.md), a prompt for reviewing one PR's diff: findings on changed lines only, no repository-wide summary or score.

---

## Other Files

| File | Purpose |
|---|---|
| `CODEOWNERS` | `* @bluefunda/maintainers` — applies to all repos |
| `.github/PULL_REQUEST_TEMPLATE.md` | Org-wide PR template |
| `.github/ISSUE_TEMPLATE/` | Issue templates |
| `profile/README.md` | Public org profile shown on github.com/bluefunda |
