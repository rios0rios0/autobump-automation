# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

This file is not edited by hand. Every change writes its own fragment under
`.changes/unreleased/` with [chlog](https://github.com/luizjhonata/chlog), and a release compiles
the pending fragments into a version section here — so two branches each adding an entry no
longer touch the same lines, and a rebase that used to conflict on this file now conflicts on
nothing.

When a new release is proposed:

1. Create a new branch `bump/x.x.x` (this isn't a long-lived branch!!!);
2. The fragments pending under `.changes/unreleased/` are compiled into a version section by `chlog batch auto && chlog merge` (AutoBump does this for you — it reads the fragments directly);
3. Open a Pull Request with the bump version changes targeting the `main` branch;
4. When the Pull Request is merged, a new Git tag must be created using <LINK TO THE PLATFORM TO OPEN THE PULL REQUEST>.

Releases to productive environments should run from a tagged version.
Exceptions are acceptable depending on the circumstances (critical bug fixes that can be cherry-picked, etc.).

## [Unreleased]

## [0.7.1] - 2026-12-30

### Changed

- changed the owner `prefy` to `municip`, the new name of the organization; the workflow still accepts the secret with the old name until the new one is set

### Fixed

- fixed AutoBump failing on a repository that pins Yarn 4: the workflow now enables Corepack, so the lockfile refresh runs the Yarn each repository names in `packageManager` instead of the runner's 1.22, which refused `backstage-plugin-code-health` and left it without a version bump

### Security

- restricted the secrets that reach the workflow's runner to the ones it uses: the `Prepare Secrets` step names each owner's token instead of computing the name from the matrix, which made GitHub send every secret of the repository

## [0.7.0] - 2026-12-23

### Added

- added `.github/CODEOWNERS` naming `@rios0rios0` the code owner of every path, so the code-owner review the default branch requires needs the owner's approval

### Changed

- changed the download of `autobump` to verify its build provenance with the `attestation.jsonl` its release publishes, which needs no request to the GitHub API; a release published before the shared pipeline attached that file is still verified through the API with the job's token
- changed the GitHub Action `actions/checkout` from `v6` to `v7`

### Fixed

- fixed the install step failing with HTTP 403 whenever the GitHub API's anonymous limit of 60 requests an hour per runner address ran out: the workflow now resolves and downloads the latest autobump release with the job's own token through `gh`

### Security

- added a build provenance check to the download of `autobump`: before it runs with the bot's tokens, its archive has to pass `gh attestation verify` against an attestation signed by the shared Go binary pipeline (`rios0rios0/pipelines/.github/workflows/go-binary.yaml`) in `rios0rios0/autobump` on a GitHub-hosted runner, so an archive built anywhere else stops the job
- changed the install step to check the downloaded archive against the release's `checksums.txt` before running it, instead of piping `install.sh` from autobump's `main` branch into `sh`, and limited the job's own token to reading contents

## [0.6.1] - 2026-12-16

### Changed

- changed commit signing from GPG to SSH: the workflow reads the bot's OpenSSH private key from the new `SSH_SIGNING_KEY` secret, checks it with `ssh-keygen -y` and signs with `gpg.format = ssh`, replacing the `GPG_PRIVATE_KEY` secret, the `GIT_USER_SIGNINGKEY` variable and the `gpg_key_path` setting
- changed the workflow to act as the `rios0rios0-bot` machine user: the `rios0rios0` leg now takes the bot's classic PAT (`repo`, `workflow`), because a fine-grained PAT cannot reach a personal-account repository where its user is only a collaborator, and `GIT_USER_EMAIL` must be the bot's no-reply address for GitHub to verify the signature

## [0.6.0] - 2026-12-09

### Added

- added `.gitignore` with the shared ignore rules of `rios0rios0/pipelines`

### Changed

- refreshed `AGENTS.md`, `.github/copilot-instructions.md` and `.github/skills/code-review/SKILL.md`: aligned the branch-naming rule with the `chore/bump-x.x.x` release branches this repository actually uses, dropped the unused `jq` install step and leftover timings, warned that the test git config overwrites `~/.gitconfig`, removed generic debugging advice, and replaced the review skill's code-repository checks (layering, tests, mocks) with workflow-specific ones

## [0.5.3] - 2026-11-04

### Changed

- moved the agent instructions from `CLAUDE.md` to `AGENTS.md`, keeping a `CLAUDE.md` that imports it
- refreshed `.github/skills/code-review/SKILL.md`, `.github/copilot-instructions.md`, `AGENTS.md` and `CONTRIBUTING.md`: pointed the review skill at the owner matrix in `.github/workflows/autobump.yaml` instead of a project list `.autobump.yaml` no longer has, replaced stale `CLAUDE.md` references with `AGENTS.md`, stated that YAML is indented with spaces, dropped the shouted Copilot-template rules and timing table, and fixed the Git Flow wiki link

## [0.5.2] - 2026-09-30

### Changed

- changed the AutoBump schedule from daily at 18:00 UTC (`0 18 * * *`) to weekly on Wednesday at 14:00 UTC / 9am EST (`0 14 * * 3`)
- documented the `checks.yaml` pull-request gate in `CLAUDE.md` and `.github/copilot-instructions.md`, and added the missing `.changes/unreleased/` and `.github/skills/` entries to the copilot structure tree

## [0.5.1] - 2026-09-08

### Changed

- changed both `chlog new` examples in the AI-assistant instruction block of `CLAUDE.md` and `.github/copilot-instructions.md` to `--body '<past-tense description>'`: changelog bodies here are written in simple past tense, and the body is single-quoted because it carries backticks that a double-quoted shell argument would command-substitute, and added the line telling the reader to write an apostrophe inside the single-quoted body as `'\''`, since bodies here carry possessives, and switched the one other hand-written `chlog new` example in `.github/skills/code-review/SKILL.md` to the same single-quoted body argument
- re-wrapped the secret-hygiene bullet of the `code-review` skill to the fleet-standard five-line form the weekly refresh prescribes, without changing a word of it
- refreshed `.github/skills/code-review/SKILL.md` to replace the matchable Slack token prefix in the secret-hygiene bullet with inert wording

### Fixed

- regenerated 1 hand-written changelog fragment with `chlog new`, keeping its kind and body, so the filename prefix and the `time` field come from chlog's own clock like every other fragment's

## [0.5.0] - 2026-09-02

### Added

- added the `checks` workflow, so pull requests here run the shared `code-check > quality:basic-checks` gate (rebase status and the changelog rule) that every repository with a language pipeline already gets as that pipeline's first job. This repository has no build to attach it to, so it had no changelog enforcement at all — which is how the weekly configuration and documentation refresh hand-edited a generated `CHANGELOG.md` across the fleet before anything objected

## [0.4.2] - 2026-09-01

### Changed

- refreshed `CLAUDE.md` and `.github/copilot-instructions.md` to reference the renamed `claude-mention.yaml` and `claude-review.yaml` workflows and the broadened `Assert Owner Was Reached` grep pattern

## [0.4.1] - 2026-08-28

### Changed

- changed the Claude workflows to call the reusable workflows in `rios0rios0/pipelines` instead of `rios0rios0/.github`, renamed them to `claude-review.yaml` and `claude-mention.yaml`, matching the `reusable-claude-review.yaml` / `reusable-claude-mention.yaml` definitions they call, and changed them to pass `CLAUDE_CODE_OAUTH_TOKEN` explicitly rather than with `secrets: inherit`, which fails Semgrep's `yaml.github-actions.security.secrets-inherit` rule

### Fixed

- restored the `.changes/unreleased/` directory with a `.gitkeep`, so the release tooling keeps recognising this project as [chlog](https://github.com/luizjhonata/chlog)-based after a release consumes the last fragment. Git tracks files rather than directories, so the bump commit that removed the final fragment removed the directory too, and the next run read the empty `[Unreleased]` section as "nothing to release"
- restored the `id-token: write` permission on both Claude workflow callers. Without it the caller grants less than the reusable workflow declares, which GitHub rejects before the job starts -- runs ended in `startup_failure`. The action needs the scope because `setupGitHubToken()` exchanges a GitHub OIDC token for the GitHub App token it posts with, unless a `github_token` is passed explicitly.

### Removed

- removed the unused `id-token: write` permission from the Claude workflow callers, and changed `claude-review.yaml`'s display name to `Claude Review` so it matches its file name and its `Claude Mention` sibling. `anthropics/claude-code-action` needs `id-token: write` only for workload identity federation or the Bedrock / Vertex / Foundry OIDC paths; these authenticate with `claude_code_oauth_token`, so the scope allowed minting OIDC tokens for any audience without ever being used.

## [0.4.0] - 2026-08-26

### Added

- added a tailored `code-review` skill under `.github/skills/` so GitHub Copilot reviews changes against the [rios0rios0/guide](https://github.com/rios0rios0/guide/wiki) standards and this repository's own load-bearing invariants

### Changed

- changed the changelog to [chlog](https://github.com/luizjhonata/chlog) fragments: a change now writes its own YAML file under `.changes/unreleased/` through `chlog new --kind <Kind> --body "..."`, and `CHANGELOG.md` is GENERATED from them at release time by `chlog batch auto && chlog merge`. That is the one thing a single shared file cannot do — two branches each adding an entry no longer touch the same lines, so a rebase that used to conflict on `CHANGELOG.md` now conflicts on nothing. The `[Unreleased]` section was empty, so nothing had to be carried across. AutoBump already reads the fragments directly, so the release flow is unchanged.

## [0.3.2] - 2026-08-25

### Fixed

- fixed the `medhub-tech` matrix leg in `.github/workflows/autobump.yaml` targeting an organization that no longer exists: it was renamed to `medhub-life`, so every API call against the old name returned `404` and that owner's repositories were never version-bumped — `fail-fast: false` kept the other owners green, so the run reported success while one third of the fleet was skipped; the `MEDHUB_ACCESS_TOKEN` secret name is unchanged, only the owner it addresses

## [0.3.1] - 2026-08-24

### Changed

- changed `.autobump.yaml` to hold only the settings shared by every owner; the `providers` block is now rendered per job from the matrix entry, keeping the owner list and its secret declared in exactly one place
- changed the daily workflow to fan out into one job per owner via `strategy.matrix.owner`, each job authenticating with that owner's own fine-grained PAT (`PERSONAL_ACCESS_TOKEN`, `MEDHUB_ACCESS_TOKEN`, `PREFY_ACCESS_TOKEN`) and running with `fail-fast: false` so one broken token no longer cancels the other owners

### Fixed

- fixed `medhub-tech` and `prefy` never being version-bumped: a single fine-grained PAT is bound to one resource owner, so the shared `PERSONAL_ACCESS_TOKEN` was rejected by both organizations with `403 ... forbids access via a fine-grained personal access tokens if the token's lifetime is greater than 366 days`, and AutoBump logged the discovery failure but still exited `0` — every run since the two owners were added reported success while silently processing only `rios0rios0`
- fixed the workflow reporting success when an owner could not be reached, by adding an `Assert Owner Was Reached` step that fails the job when the run log contains a discovery failure or no `Discovery complete:` summary

## [0.3.0] - 2026-08-13

### Added

- added the `medhub-tech` and `prefy` organizations to the GitHub provider in `.autobump.yaml`, so repositories in both are discovered and version-bumped alongside `rios0rios0`

## [0.2.1] - 2026-05-19

### Changed

- refreshed `CLAUDE.md` and `.github/copilot-instructions.md` to document the new `release.yaml` workflow

## [0.2.0] - 2026-04-28

### Added

- created `CLAUDE.md` with project guidance for Claude Code sessions

### Changed

- refreshed `.github/copilot-instructions.md` to fix cron schedule (13:00 → 18:00 UTC), correct `GIT_USER` variable name to `GIT_USER_NAME`, update workflow command from `discover` to `run`, add `exclude_forks` to config example, and update repository structure tree

## [0.1.1] - 2026-03-30

### Changed

- changed configuration to exclude forked repositories from version bumping

## [0.1.0] - 2026-03-24

The changes weren't tracked until this version.
