# bluefunda/.github

Org-wide GitHub configuration: reusable workflows, PR templates, the `bluefunda` Claude Code plugin marketplace, and branch protection defaults.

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
| `ts-ci.yml` | PR + push to main | Typecheck, test, build, lint (empty `*-command` skips a job) |
| `release-please.yml` | Push to main | Version bump + CHANGELOG + release PR |
| `docker-deploy.yml` | After release (or PR + push to main with `push: false`) | Check Dockerfile standard, build image, push GHCR, update gitops; `test-target` builds a test stage first |
| `github-release-notes.yml` | After release | Generate release notes via release-foundry |
| `go-binary-release.yml` | After release | GoReleaser binary + Homebrew tap |
| `vscode-extension-publish.yml` | After release | Publish a VS Code extension to the Marketplace (`VSCE_PAT`), and to Open VSX when `OVSX_PAT` is passed |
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

For repos whose tests run in a Dockerfile stage (e.g. Python services with a `test` stage), CI can call `docker-deploy.yml` with `push: false` and `test-target: test`: the test stage is built first and fails the job if it fails, then the image is built and checked; nothing is pushed:

```yaml
jobs:
  ci:
    uses: bluefunda/.github/.github/workflows/docker-deploy.yml@main
    permissions:
      contents: read
      packages: write
    with:
      tag: ci
      push: false
      test-target: test
```

Images must follow the [Dockerfile standard](docs/dockerfile.md) — `docker-deploy.yml` checks it on every release.

Go and base image versions come from the [org version pins](docs/versions.md) — bump them in one file here and the next build of every repo using these workflows picks them up.

Required org secrets (already configured for private repos):

| Secret | Used by |
|---|---|
| `GH_PAT` | All workflows that push commits or access private modules |
| `VSCE_PAT` (+ optional `OVSX_PAT`) | `vscode-extension-publish.yml`: per-repo secrets of VS Code extension repos |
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

## Claude Code Plugin

This repo is a Claude Code plugin marketplace, `bluefunda` ([`.claude-plugin/marketplace.json`](.claude-plugin/marketplace.json)), with one plugin, `bluefunda-dev` ([`plugins/bluefunda-dev/`](plugins/bluefunda-dev/)). Its skills replace the copies of `.claude/commands/*.md` and of the "Git and Branch Conventions" text that used to live in every repo:

| Skill | What it does |
|---|---|
| [`conventions`](plugins/bluefunda-dev/skills/conventions/SKILL.md) | Branches, Conventional Commits, PR title and body, releases, shared CI: the org rules, written once |
| [`go-review`](plugins/bluefunda-dev/skills/go-review/SKILL.md) | Idiomatic Go review; scope: none (whole repo), `diff`, a PR number, or paths |
| [`ts-review`](plugins/bluefunda-dev/skills/ts-review/SKILL.md) | Idiomatic TypeScript review; same scopes |
| [`change-request`](plugins/bluefunda-dev/skills/change-request/SKILL.md) | Create, find, stage and link BlueRequests change requests through `bai requests mcp` |

Claude uses a skill when the task matches its description, or you call it by name: `/bluefunda-dev:go-review diff`.

The review skills are the single source of truth for the CI reviews too: `go-review.yml` / `ts-review.yml` fetch `plugins/bluefunda-dev/skills/<go|ts>-review/SKILL.md` at runtime, keep its checklist sections (`# 1.` up to `# 8. Deliverables`) and wrap them in [`review/pr-review.md`](review/pr-review.md), a prompt for reviewing one PR's diff. Keep those headings when editing the skills.

### Rolling it out (org Owner, once)

An Owner adds this to the organization's managed settings for Claude Code in the claude.ai admin console. Every member then gets the plugin installed and enabled, and updated when this repo's `main` changes:

```json
{
  "extraKnownMarketplaces": {
    "bluefunda": {
      "source": {
        "source": "github",
        "repo": "bluefunda/.github"
      },
      "autoUpdate": true
    }
  },
  "enabledPlugins": {
    "bluefunda-dev@bluefunda": true
  }
}
```

`plugin.json` deliberately has no `version`: Claude Code then uses the commit SHA of the plugin directory as its version, so every change merged to `main` is picked up by `autoUpdate` (at the next launch or `/reload-plugins`) without a version bump.

### Per repo and per person

- Each repo commits a `.claude/settings.json` with the same `extraKnownMarketplaces` and `enabledPlugins` entries (without `autoUpdate`), as [`template-go`](https://github.com/bluefunda/template-go) and [`template-ts`](https://github.com/bluefunda/template-ts) do. Once someone trusts the repo, that registers the marketplace and turns the plugin on, but does not download it: without the managed settings above, each person installs it once (below).
- Without managed settings, install it yourself:

  ```
  /plugin marketplace add bluefunda/.github
  /plugin install bluefunda-dev@bluefunda
  ```

  or, from a shell: `claude plugin marketplace add bluefunda/.github && claude plugin install bluefunda-dev@bluefunda`. Updates then need `autoUpdate` (managed settings) or `claude plugin update bluefunda-dev@bluefunda`.

- Repos keep their own `AGENTS.md` for repo-specific facts (build, test, layout, secrets) and point to the `conventions` skill for the org rules. Claude Code reads `AGENTS.md` natively from v2.1.277; a `CLAUDE.md` containing `@AGENTS.md` covers older versions.
- BlueFunda AI (`bai`) reads the same `SKILL.md` format from `~/.bai/skills/<name>/` and `<repo>/.bai/skills/<name>/`; copy or link a skill directory there to use it in `bai`.

---

## Other Files

| File | Purpose |
|---|---|
| `CODEOWNERS` | `* @bluefunda/maintainers` — applies to all repos |
| `.github/PULL_REQUEST_TEMPLATE.md` | Org-wide PR template |
| `.github/ISSUE_TEMPLATE/` | Issue templates |
| `profile/README.md` | Public org profile shown on github.com/bluefunda |
