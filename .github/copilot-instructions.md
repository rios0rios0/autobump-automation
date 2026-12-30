# Autobump Automation Repository

This repository provides automated dependency and version management across multiple projects using the [Autobump tool](https://github.com/rios0rios0/autobump). It is a configuration and automation repository containing GitHub Actions workflows that run the Autobump tool weekly to manage version bumps and changelog updates across specified projects.

These instructions summarize the repository; where they disagree with the files themselves, the files are current.

## Working Effectively

### Bootstrap and Test the Repository
- Download and test autobump binary:
  - `curl -fsSL https://raw.githubusercontent.com/rios0rios0/autobump/main/install.sh | sh -s -- --install-dir . --force`
  - `./autobump --help` -- verify binary works

### Configuration Management
- The main configuration file is `.autobump.yaml` containing:
  - `exclude_forks`
  - **No** signing settings: the workflow writes `~/.gitconfig` so every commit is signed with
    the bot's SSH key (`gpg.format = ssh`)
  - **No** `providers` list. Every owner authenticates with its own token, so the workflow runs
    one matrix job per owner and appends a single-owner `providers` block to a copy of this file
    at runtime
- Validate configuration syntax: `yamllint .autobump.yaml`
  - WARNING: yamllint will report missing document start "---" which is acceptable

### Testing Workflow Components
- Setup minimal git configuration for testing. This overwrites `~/.gitconfig`, so run it only in a disposable environment (a container or codespace), never on a machine whose git identity or signing setup matters:
  ```bash
  cat <<-EOF >~/.gitconfig
  [user]
      name = Test User
      email = test@example.com
  [push]
      autoSetupRemote = true
  EOF
  ```
- Test autobump discover processing:
  - `./autobump discover` -- fails with authentication errors, which is expected without real credentials

## Validation

### Manual Workflow Testing
- Run the complete workflow simulation: download the Autobump binary, run `./autobump --help`, then validate the configuration with `yamllint .autobump.yaml`
- The actual GitHub Actions workflow runs weekly on Wednesday at 14:00 UTC (9am EST) and can be manually triggered

### Configuration Validation Steps
- Validate YAML syntax: `yamllint .autobump.yaml`
- Test autobump config parsing: `./autobump discover` (expect authentication errors)

## Common Tasks

### Repository Structure
```
.
├── .autobump.yaml           # Main autobump configuration
├── .changes/unreleased/     # chlog fragments (CHANGELOG.md is generated from these)
├── .editorconfig            # Editor configuration
├── .github/
│   ├── copilot-instructions.md  # This file
│   ├── skills/
│   │   └── code-review/SKILL.md  # Copilot code-review skill for this repo
│   ├── workflows/
│   │   ├── autobump.yaml        # Weekly automation workflow
│   │   ├── checks.yaml           # PR gate: shared quality:basic-checks (rebase + changelog)
│   │   ├── claude-mention.yaml   # Claude Code assistant workflow (@claude mentions)
│   │   ├── claude-review.yaml     # Claude Code PR review workflow
│   │   └── release.yaml            # Creates Git tag on merge to main
│   ├── pull_request_template/
│   │   ├── bump.md
│   │   └── default.md
│   └── pull_request_template.md
├── AGENTS.md                # Shared AI-agent instructions
├── CHANGELOG.md             # Release history
├── CLAUDE.md                # Imports AGENTS.md for Claude Code
├── CONTRIBUTING.md          # Contribution guidelines
├── LICENSE                  # MIT License
└── README.md                # Basic project description
```

### Key Configuration Files

#### .autobump.yaml
Holds only the settings shared by every owner:
```yaml
exclude_forks: true
```

The `Render Owner Configuration` step copies it to `${RUNNER_TEMP}/autobump.yaml` and appends
the owner currently being processed, producing the file that `./autobump run --config` reads:
```yaml
providers:
  - type: 'github'
    token: '.secure_files/github_access_token.key'
    organizations:
      - 'medhub-life'
```

#### .github/workflows/autobump.yaml
GitHub Actions workflow that:
- Runs weekly on Wednesday at 14:00 UTC / 9am EST (`cron: '0 14 * * 3'`)
- Can be manually triggered via workflow_dispatch
- Fans out into one job per owner via `strategy.matrix.owner`, each entry pairing an owner
  name with the secret holding that owner's token. `fail-fast: false` keeps one owner's broken
  token from cancelling the others
- Downloads the latest Autobump release with `gh release download` (not `install.sh`) and checks
  the archive against the release's `checksums.txt` and its build provenance attestation
  (`gh attestation verify`) before it runs
- Enables Corepack so the lockfile refresh runs the Yarn each repository's `packageManager` pins
- Configures git to sign every commit with SSH as the bot (`gpg.format = ssh`, `user.signingkey`
  naming `.secure_files/signing_key`), with `GIT_USER_NAME` and `GIT_USER_EMAIL` as the identity
- Writes `SSH_SIGNING_KEY` and the owner's token to `.secure_files/` as owner-only files, then
  validates both: the key must load with `ssh-keygen -y` and no passphrase, and the token file
  must not be empty
- Renders a single-owner config, then runs `./autobump run --config`
- Asserts the owner was actually reached: AutoBump logs discovery failures and still exits 0,
  so the `Assert Owner Was Reached` step fails the job when the log matches
  `Failed to (discover repos in|initialize provider)` or carries no `Discovery complete:`
  summary; a `Discovery complete:` line reporting a non-zero error count is surfaced as a warning
- Cleans up secrets after completion

### Workflow Variables and Secrets Required
The workflow acts as the `rios0rios0-bot` machine user. It expects these repository
**variables** (`vars.*`):
- `GIT_USER_NAME` - Git commit author name, `autobump[bot]`
- `GIT_USER_EMAIL` - Git commit author email, the bot's no-reply address
  `368061565+rios0rios0-bot@users.noreply.github.com`; GitHub verifies a signature only when the
  commit's email belongs to the account holding the key

The GitHub Actions workflow expects these repository **secrets** (`secrets.*`):
- `SSH_SIGNING_KEY` - the bot's passphrase-free OpenSSH private key for commit signing; its
  public half is registered on `rios0rios0-bot` as a signing key
- `PERSONAL_ACCESS_TOKEN` - the bot's classic PAT (`repo`, `workflow`) for the `rios0rios0` account
- `MEDHUB_ACCESS_TOKEN` - the bot's fine-grained PAT for the `medhub-life` organization
- `MUNICIP_ACCESS_TOKEN` - the bot's fine-grained PAT for the `municip` organization

The `rios0rios0` leg needs a classic PAT because a fine-grained PAT cannot reach a
personal-account repository where its user is only a collaborator. A fine-grained PAT is bound to
a single resource owner, so each organization has its own, with `Contents`, `Pull requests` and
`Workflows` read and write and `Metadata` read. Every fine-grained token's lifetime must be
**366 days or less**: both organizations reject longer-lived fine-grained tokens with `403 ...
forbids access via a fine-grained personal access tokens if the token's lifetime is greater than
366 days`. To add an owner, add a matrix entry, its secret, and a line for that secret in
`OWNER_ACCESS_TOKEN` of the `Prepare Secrets` step. `.autobump.yaml` does not change, but the
owner lists in this file, `AGENTS.md` and `README.md` do.

### Common Failure Scenarios
- **"open /home/runner/.gitconfig: no such file or directory"**: Setup git config first
- **"No authentication mechanism implemented"**: Expected when testing without real credentials
- **"ERROR: the 'SSH_SIGNING_KEY' secret is empty or not set"**: create the secret from the bot's private key file
- **"ERROR: the 'SSH_SIGNING_KEY' secret is not a passphrase-free OpenSSH private key"**: the secret holds a public key, a truncated key or a key protected by a passphrase; store the whole private key file
- **Commits show as "Unverified"**: the key's public half is not registered on `rios0rios0-bot` as a *signing* key, or `GIT_USER_EMAIL` is not the bot's no-reply address
- **Missing variables/secrets**: Workflow will fail if repository variables or secrets are not configured

### Making Changes
- After a configuration change, validate it with `yamllint .autobump.yaml`
- Check that autobump can parse the config with `./autobump discover` (expect auth errors)
- No build process required - this is a pure configuration repository

### Integration Points
- Main Autobump tool repository: https://github.com/rios0rios0/autobump
- Owners managed by the workflow matrix: `rios0rios0`, `medhub-life`, `municip`
- GitHub Actions for automation
- SSH commit signing as `rios0rios0-bot` for commit verification

### Debugging
- Test configuration changes in a fork before applying to main repository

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
