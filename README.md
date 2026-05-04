# homebrew-dot-swarm

Homebrew tap for [`dot_swarm`](https://github.com/oasis-main/dot_swarm) —
the markdown-native, environment-first coordination protocol for
multi-agent AI teams.

## Install

```bash
brew tap oasis-main/dot-swarm
brew install dot-swarm
```

That's it. Confirm:

```bash
swarm --version
# swarm, version 1.0.0
```

## Versioning

This tap tracks [`oasis-main/dot_swarm`](https://github.com/oasis-main/dot_swarm)
release-for-release. Every PyPI release of `dot-swarm` produces a
matching tag here within minutes — the formula's `url` and `sha256`
point at the same source tarball PyPI publishes.

If `brew install dot-swarm` lags behind `pip install dot-swarm`,
something has gone wrong on the tap side. Open an issue here, not on
the main project.

## Why a tap instead of homebrew-core

dot_swarm is still in active development — protocol shape is stable
on the v1.x line, but tooling, CLI surface, and optional integrations
are evolving. A project-owned tap lets us:

- Ship within minutes of a PyPI release rather than waiting on
  homebrew-core review (which is days-to-weeks for new formulae).
- Iterate on the formula itself (resource pinning, optional extras,
  test coverage) without going through external review for each
  change.
- Carry pre-release tags (`v1.1.0-rc.1` etc.) that homebrew-core
  intentionally does not accept.

Once the project's release cadence settles and the formula's resource
surface stops changing every release, a homebrew-core submission
becomes the natural next step.

## Reporting issues

- **Formula problems** (build fails, wrong sha, missing transitive
  resource) → file here:
  https://github.com/oasis-main/homebrew-dot-swarm/issues
- **`swarm` runtime problems** (CLI, MCP server, protocol bugs) → file
  on the main project:
  https://github.com/oasis-main/dot_swarm/issues

## License

The formula is MIT-licensed, same as the underlying project.
