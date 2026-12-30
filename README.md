<h1 align="center">Autobump Automation</h1>
<p align="center">
    <a href="https://github.com/rios0rios0/autobump-automation/releases/latest">
        <img src="https://img.shields.io/github/release/rios0rios0/autobump-automation.svg?style=for-the-badge&logo=github" alt="Latest Release"/></a>
    <a href="https://github.com/rios0rios0/autobump-automation/blob/main/LICENSE">
        <img src="https://img.shields.io/github/license/rios0rios0/autobump-automation.svg?style=for-the-badge&logo=github" alt="License"/></a>
</p>

GitHub Actions automation workflow that runs [AutoBump](https://github.com/rios0rios0/autobump) on a schedule to automatically version-bump repositories.

Take a look at the [Autobump repository](https://github.com/rios0rios0/autobump) for more information about how the tool works.

## Configuration

The weekly workflow (Wednesday, 9am EST) runs one job per owner, acting as the `rios0rios0-bot`
machine user, and each owner reads its own token from its own secret:

| Owner         | Secret                  | Token                                                        |
|---------------|-------------------------|--------------------------------------------------------------|
| `rios0rios0`  | `PERSONAL_ACCESS_TOKEN` | `rios0rios0-bot`'s classic PAT, scopes `repo` and `workflow` |
| `medhub-life` | `MEDHUB_ACCESS_TOKEN`   | `rios0rios0-bot`'s fine-grained PAT for `medhub-life`        |
| `municip`     | `MUNICIP_ACCESS_TOKEN`  | `rios0rios0-bot`'s fine-grained PAT for `municip`            |

The organization `municip` was called `prefy`. Until `MUNICIP_ACCESS_TOKEN` exists, the workflow reads
`PREFY_ACCESS_TOKEN` in its place. Set the new one, delete the old one, and then take the old name out
of the workflow and this paragraph out of here.

The `rios0rios0` leg needs a classic PAT because a fine-grained PAT cannot reach a personal-account
repository where its user is only a collaborator. Each organization's fine-grained PAT is bound to
that single resource owner and grants `Contents`, `Pull requests` and `Workflows` read and write,
plus `Metadata` read. Its lifetime must be **366 days or less**: the organizations reject
longer-lived fine-grained tokens with a `403`.

Commits are signed with SSH as the bot:

| Kind     | Name              | Value                                                                           |
|----------|-------------------|---------------------------------------------------------------------------------|
| Secret   | `SSH_SIGNING_KEY` | the bot's OpenSSH private key, without a passphrase                             |
| Variable | `GIT_USER_NAME`   | `autobump[bot]`                                                                 |
| Variable | `GIT_USER_EMAIL`  | `368061565+rios0rios0-bot@users.noreply.github.com`, the bot's no-reply address |

GitHub marks a commit as verified only when the key's public half is registered on `rios0rios0-bot`
as a signing key and the commit's email belongs to that account, so `GIT_USER_EMAIL` must stay the
bot's no-reply address. The key is Ed25519 until GitHub can verify post-quantum
`ssh-mldsa44-ed25519` signatures; moving to one then also needs a runner whose `ssh-keygen` can
make them.

To cover another owner, add an entry to `strategy.matrix.owner` in
[`.github/workflows/autobump.yaml`](.github/workflows/autobump.yaml), create its secret, and name
that secret in `OWNER_ACCESS_TOKEN` of the `Prepare Secrets` step.

## Contributing

Contributions are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## License

See [LICENSE](LICENSE) for details.
