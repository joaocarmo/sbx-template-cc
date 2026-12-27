# AGENTS.md

Instructions for coding agents working on `sbx-template-cc`, a Docker Sandboxes kit for Claude Code. [README.md](README.md) describes the kit, how to run it from source and what CI needs.

## Before you finish

- After a change to `claude-extended/claude-extended.yaml`, run the kit from source as the README shows, if `sbx` is available. CI boots it on every PR and is the final check.
- After a change to `renovate.json`, run `pnpm dlx --package renovate renovate-config-validator --strict`.
- After a change to a `uses:` line, run `gh actions-lock` and commit `.github/workflows/actions.lock`.

Report what you ran and the result.

## Limits

- Never merge a PR. Each merge to `main` that touches the kit publishes the image.
- Never edit `.github/workflows/actions.lock` by hand, or weaken a check to make it pass.

## Rules

- Keep the kit small: add a tool only when most projects need it in the sandbox.
- A startup command runs at every session, so it must do nothing when its work is already done.
- Each workaround in `claude-extended.yaml` has a comment that says why it exists.
