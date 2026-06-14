# apphaven CLI

The `apphaven` command line tool: a read-only window onto your [AppHaven](https://www.apphaven.eu)
projects for you and your coding agents. Check deployment status, read build and container logs,
inspect configuration (secrets stay masked), and validate `apphaven.yaml` before you push.

It cannot deploy, restart, or change anything. Deploys happen through `git push`.

## Install

**Linux, macOS, WSL:**

```bash
curl -fsSL https://raw.githubusercontent.com/apphaven-eu/cli/main/install.sh | sh
```

**Windows (PowerShell):**

```powershell
irm https://raw.githubusercontent.com/apphaven-eu/cli/main/install.ps1 | iex
```

Then verify and sign in:

```bash
apphaven version
apphaven login
```

Prebuilt binaries for linux/macOS/windows (amd64 + arm64) and their `checksums.txt` are attached to
each [release](https://github.com/apphaven-eu/cli/releases/latest). The install scripts verify the
checksum before installing.

## Documentation

- Agent integration guide: <https://docs.apphaven.eu/agent-integration>
- Manifest reference: <https://docs.apphaven.eu/reference/manifest>
- All docs: <https://docs.apphaven.eu>

## Using it with a coding agent

Install the AppHaven skill so your agent knows how to drive the CLI:

```text
/plugin marketplace add apphaven-eu/claude-plugins
/plugin install apphaven
```

For other agents, paste the `AGENTS.md` block from
[apphaven/claude-plugins](https://github.com/apphaven-eu/claude-plugins) into your agent's instructions.
