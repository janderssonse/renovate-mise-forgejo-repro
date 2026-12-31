# Renovate and the mise Forgejo backend

Run `LOG_LEVEL=debug renovate --platform=local --dry-run=lookup` in this repository.

## Current behavior

Renovate finds both tools in `mise.toml` but skips them with `unsupported-datasource`.

## Expected behavior

Renovate should look up `forgejo/runner` on code.forgejo.org and `forgejo/forgejo` on Codeberg, mise's default. Both have newer releases.

[Renovate discussion #49235](https://github.com/renovatebot/renovate/discussions/49235)
