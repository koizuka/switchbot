# switchbot

Go CLI for the SwitchBot API.

## Build & Test

```sh
go build ./...
go test ./...
```

CI (`.github/workflows/go.yml`, job `build`) runs the same on every push / PR to `main`.

## Dependency Updates (Dependabot)

- Dependabot checks `gomod` daily and GitHub Actions weekly, both with a 7-day cooldown.
- `.github/workflows/dependabot-auto-merge.yml` enables auto-merge (squash) on every Dependabot PR **except semver-major updates**; the PR merges once the required `build` check passes (ruleset `main`). There is no automated deploy.
- semver-major updates are reviewed and merged manually.
- GitHub Actions are pinned to commit SHAs (`uses: owner/action@<sha> # vX.Y.Z`).
