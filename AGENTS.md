# AGENTS.md

This file provides guidance to AI coding agents (Claude Code, Codex, Cursor, GitHub Copilot) when working with code in this repository.

## Overview

Configuration-only repository that runs [Autobump](https://github.com/rios0rios0/autobump) via GitHub Actions to version-bump repositories owned by `rios0rios0`, `medhub-life` and `municip`. No build process or source code.

## Key Files

- `.autobump.yaml` — global autobump configuration (`exclude_forks`). It carries **no** `providers` block: the workflow appends a single-owner one per matrix job. It carries no signing settings either: the workflow writes `~/.gitconfig` so every commit is signed with the bot's SSH key
- `.github/workflows/autobump.yaml` — weekly workflow (cron `0 14 * * 1`, Monday 9am EST), one matrix job per owner, runs `./autobump run --config` against the rendered single-owner config. Monday is its own day: the documentation refresh of `config-automation` runs on Wednesday and `autoupdate-automation` on the other five days, so the three never open conflicting pull requests in one repository on the same day; check both before moving the cron. Its `Enable Corepack` step puts Corepack's `yarn` first on `PATH`, so the lockfile refresh runs the Yarn each repository's `packageManager` pins rather than the runner's 1.22
- `.github/workflows/claude-mention.yaml` — Claude Code assistant workflow (responds to `@claude` mentions), delegates to `rios0rios0/pipelines`
- `.github/workflows/claude-review.yaml` — Claude Code PR review workflow, delegates to `rios0rios0/pipelines`
- `.github/workflows/release.yaml` — creates a Git tag on merge to `main` (delegates to `rios0rios0/pipelines`)
- `.github/workflows/checks.yaml` — PR gate on `main` running the shared `code-check > quality:basic-checks` job (rebase status and the changelog-fragment rule); delegates to `rios0rios0/pipelines`

## Validation

Validate YAML syntax: `yamllint .autobump.yaml`

Test autobump locally:
```bash
curl -fsSL https://raw.githubusercontent.com/rios0rios0/autobump/main/install.sh | sh -s -- --install-dir . --force
./autobump discover  # expects auth errors without real credentials
```

## Workflow Secrets and Variables

The workflow acts as the `rios0rios0-bot` machine user.

Variables (`vars.*`): `GIT_USER_NAME` (`autobump[bot]`) and `GIT_USER_EMAIL`
(`368061565+rios0rios0-bot@users.noreply.github.com`, the bot's no-reply address: GitHub verifies a
signature only when the commit's email belongs to the account holding the key).

Secrets (`secrets.*`): `SSH_SIGNING_KEY`, the bot's passphrase-free OpenSSH private key, plus one
token per owner — `PERSONAL_ACCESS_TOKEN` (`rios0rios0`), `MEDHUB_ACCESS_TOKEN` (`medhub-life`),
`MUNICIP_ACCESS_TOKEN` (`municip`). The `Prepare Secrets` step writes the key to
`.secure_files/signing_key` as an owner-only file, and `~/.gitconfig` names it in `user.signingkey`
with `gpg.format = ssh`.

The `rios0rios0` token is the bot's classic PAT (`repo`, `workflow`), because a fine-grained PAT
cannot reach a personal-account repository where its user is only a collaborator. Each
organization's token is the bot's fine-grained PAT, bound to that single resource owner, with
`Contents`, `Pull requests` and `Workflows` read and write and `Metadata` read. A fine-grained
token's lifetime must be **366 days or less** — both organizations reject longer-lived
fine-grained tokens with a 403. Adding an owner means adding a matrix entry in the workflow, its
matching secret, and a line for that secret in `OWNER_ACCESS_TOKEN` of the `Prepare Secrets` step.
`.autobump.yaml` does not change, but the owner lists in this file, `README.md` and
`.github/copilot-instructions.md` do. That step names every token on purpose: GitHub cannot tell
which secret a name computed from the matrix needs, and would hand the runner every secret of the
repository.

## Conventions

- Follow [Development Guide](https://github.com/rios0rios0/guide/wiki) for coding standards and commit conventions.
- Branch naming: `feat/`, `fix/`, `refactor/`, `chore/`, `test/` or `docs/` plus a short slug; release bumps use `chore/bump-x.x.x`.
- Always validate YAML after config changes.
- UTF-8, LF line endings, final newline (see `.editorconfig`). Indent YAML with two spaces: YAML forbids tab indentation, so `.editorconfig`'s `indent_style = tab` does not apply to it.

<!-- chlog:start -->
## Changelog (chlog) — MANDATORY

If the repository you are working in uses chlog (a `.chlog.yaml` or `.chlog.yml`
config file, or a `.changes/` directory, exists at the project root), the
following is binding and ALWAYS applies: whenever you make ANY change, you MUST
create a changelog fragment as part of the same change — automatically, without
being asked, before committing.

- Do NOT edit CHANGELOG.md directly; it is generated from fragments.
- Create the fragment with:
  `chlog new --kind <Kind> --body '<past-tense description>'`
- Write an apostrophe inside the single-quoted body as `'\''`.
- Valid kinds: Added, Changed, Deprecated, Removed, Fixed, Security
- Choose the kind that best matches the change (e.g., new feature → Added,
  bug fix → Fixed, behavior change → Changed, removal → Removed, security fix → Security).
- If the change is backward-INCOMPATIBLE with the public API (a breaking
  change), you MUST add the `--breaking` flag:
  `chlog new --kind <Kind> --breaking --body '<past-tense description>'`.
  This is the ONLY thing that triggers a major version bump — the kind alone
  never does (per SemVer, major = incompatible change). When unsure whether a
  change breaks compatibility, ask the user instead of guessing.
- Fragments are YAML files in `.changes/unreleased/`; stage them with your commit.
- `chlog check` fails the build when a fragment is missing — never skip it.
<!-- chlog:end -->
