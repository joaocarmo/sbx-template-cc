# claude-extended

A [Docker Sandboxes](https://docs.docker.com/ai/sandboxes/) kit for Claude Code.
It extends Docker's
[`sbx/claude`](https://hub.docker.com/r/sbx/claude) workload with:

- [`git-ssh-sign`](https://hub.docker.com/r/sbx/git-ssh-sign): signs commits
  and tags with your host's SSH key (run `ssh-add` on the host first).
- [`claude-sbx-statusline`](https://github.com/docker/sbx-kits-contrib/tree/v3/claude-sbx-statusline):
  two-line terminal status line (replaces the workload's Docker Desktop status feed).
- Node.js 26, npm 12 and pnpm: plugin hooks call `node`, and pnpm switches to each project's
  `packageManager` version.

Built for Apple silicon (linux/arm64).

## Usage

```console
sbx run docker.io/joaopestana/claude-extended:latest --name my-project
```

Tags: `latest` and `<claude version>` move; `sha-<commit>` doesn't.

Dependencies built on macOS (e.g. `node_modules`) don't run in the Linux sandbox. Use `--clone`
to work on a private clone instead of the host checkout, then fetch from the host while it runs:

```console
sbx run docker.io/joaopestana/claude-extended:latest --name my-project --clone
git fetch sandbox-my-project
```

Make sbx refuse the kit unless CI signed it (keeps Docker's default signer):

```console
sbx settings set kit.trustedSigners '[{"identityRegexp":"^.*@docker\\.com$","issuer":"https://accounts.google.com"},{"identity":"https://github.com/joaocarmo/sbx-template-cc/.github/workflows/publish.yml@refs/heads/main","issuer":"https://token.actions.githubusercontent.com"}]'
sbx settings set kit.requireSignature true
```

This refuses every unsigned kit: built-in agents such as `sbx run claude` (unsigned kits since sbx
v0.51), Docker's kits by OCI reference and local builds.

## Personal configuration

Sandboxes don't read your host's `~/.claude`. Skills and MCP servers are added from the host instead
(see `sbx skills --help` and the [MCP gateway docs](https://docs.docker.com/ai/sandboxes/mcp-gateway/)):

```console
sbx skills import   # copies from ~/.claude/skills, ~/.agents/skills, …
sbx skills add owner/repo
sbx mcp add linear --url https://mcp.linear.app/mcp   # OAuth tokens stay on the host
sbx run docker.io/joaopestana/claude-extended:latest --name my-project --static-mcp linear
```

For a global `CLAUDE.md`, put it in `~/.config/claude-sbx/` and mount that folder read-only (not
`~/.claude`, which holds transcripts and settings). The kit links it into `~/.claude/rules/`; host
edits apply from the next session. Local sandboxes only:

```console
sbx run docker.io/joaopestana/claude-extended:latest --name my-project . ~/.config/claude-sbx:ro
```

The sandbox network policy blocks port 22, so the kit rewrites GitHub SSH remotes to HTTPS. Commit
signing still uses your SSH agent.

The base image ships `gh`. To authenticate it, store a GitHub token on the host with
`sbx secret set github`. The sandbox proxy injects it as `GH_TOKEN`, so the real token never enters
the sandbox.

## Development

Run from source (needs a `docker-container` buildx builder):

```console
docker buildx create --name kit --driver docker-container
BUILDX_BUILDER=kit sbx run ./claude-extended --name dev
```

With signatures required, run `sbx settings set kit.requireSignature false` first (the env var doesn't
reach the daemon), and set it back to `true` afterwards.

Every push to `main` smoke-tests, builds, pushes and signs the image. Pull requests smoke-test and build.

[Renovate](https://github.com/apps/renovate) keeps dependencies up to date and automerges
non-major updates. Docker digests merge at once. pnpm and the sbx installer wait 7 days first. GitHub
Actions wait 7 days, then for a review.

After you change a `uses:` line, run [`gh actions-lock`](https://github.com/github/gh-actions-lock) and
commit `.github/workflows/actions.lock`.

CI needs:

- the repo variable `DOCKERHUB_NAMESPACE`;
- the secret `DOCKERHUB_TOKEN` (Docker Hub access token, Read & Write) in the environment `dockerhub`,
  which only `main` can use;
- the repo secret `DOCKERHUB_READ_TOKEN` (Read-only) for the smoke test.

[joaocarmo/.github](https://github.com/joaocarmo/.github) holds the repository settings and the ruleset.

## License

[MIT](LICENSE)
