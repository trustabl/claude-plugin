# agent-network-access-probe for Claude Code

A Claude Code plugin that gives your coding agent Trustabl Probe: see what an agent
tool can reach on the network, and catch runtime problems before you ship it.

## What it does

- Drafts a least-privilege network allow list (an OpenShell `network_policies`
  draft) from the tool's code.
- When Docker is running, runs the tool locally with its network blocked and
  reports crashes, missing dependencies and blocked connection attempts.
- Returns findings with fix hints for your agent to apply. It makes no model call
  and needs no API key.

Use it with `/agent-network-access-probe:scan [dir]`, or just ask Claude to check
an agent tool; the `probe-scan` skill takes it from there.

## How it runs

The plugin has no MCP server, hooks or scripts, and it downloads nothing by itself. You install the Probe
binary once with "One-time setup" below, which pins the version and its SHA-256; the skill then finds it in
`~/.trustabl-probe/` and runs it with the Bash tool. It works on macOS, Linux and Windows (Git Bash). For Cursor and other MCP
clients, use the MCP server instead: [mcp/README.md](https://github.com/trustabl/agent-network-access-probe/blob/main/mcp/README.md).

## One-time setup

The plugin itself never downloads or runs anything it did not ship with. Before the first use, run this once in a
terminal (Git Bash on Windows). It downloads Probe 0.5.1 from
[github.com/trustabl/agent-network-access-probe](https://github.com/trustabl/agent-network-access-probe/releases/tag/v0.5.1), checks it against the SHA-256 pinned
below (a mismatch installs nothing) and puts it in `~/.trustabl-probe/v0.5.1/`. It needs `curl`, `tar` or `unzip`, and
`sha256sum` or `shasum`.

```bash
V=0.5.1; D="$HOME/.trustabl-probe/v$V"
case "$(uname -s)" in MINGW*|MSYS*|CYGWIN*) OS=windows; EXT=zip ;; Darwin) OS=darwin; EXT=tar.gz ;; *) OS=linux; EXT=tar.gz ;; esac
case "$(uname -m)" in arm64|aarch64) ARCH=arm64 ;; *) ARCH=amd64 ;; esac; [ "$OS" = windows ] && ARCH=amd64
case "${OS}_${ARCH}" in
  linux_amd64) SHA=219c4186e4461e90ceebce024bc118af121747bdbf5616c431622b20102de9bd ;;
  linux_arm64) SHA=d1550b73246c46545ba6fdc9a89e3d858db345dfb33bfaa8dcae437c0edf0734 ;;
  darwin_amd64) SHA=2e889f171f89923d4791e138fa2682917c8b9bfa4072e55bb3fdab6d69e7c1cc ;;
  darwin_arm64) SHA=da23aba184c28efeeddb0ccfa6cbec77e31590604dec781c5e430cfe8ea81005 ;;
  windows_amd64) SHA=87ebb49e43b07a56200bcae54febab8a3eb30c95230a697a35f69db3089a5841 ;;
  *) SHA= ;;
esac
A="autofix_${V}_${OS}_${ARCH}.$EXT"; T="$(mktemp -d)"
SUM=sha256sum; command -v sha256sum >/dev/null || SUM="shasum -a 256"
if [ -n "$SHA" ] && curl -fsSL "https://github.com/trustabl/agent-network-access-probe/releases/download/v$V/$A" -o "$T/$A" &&
   (cd "$T" && echo "$SHA  $A" | $SUM -c -) && mkdir -p "$D" &&
   if [ "$EXT" = zip ]; then unzip -oq "$T/$A" -d "$D"; else tar -xzf "$T/$A" -C "$D"; fi; then
  echo "Installed autofix $V in $D"
else
  echo "Setup failed: nothing was installed"
fi
rm -rf "$T"
```

To update later, run the setup block from a newer version of this README.

## Requirements

Nothing beyond Claude Code. Docker is optional and enables the sandbox; without
it, scans run static analysis only. The plugin never installs or starts Docker.

## What it changes on your machine

- Installs the Probe binary into `~/.trustabl-probe/` (shared with the Probe MCP server).
- Pulls the sandbox images (`python:3-slim`, `node:20-slim`, `golang:1.25-alpine`,
  `ruby:3-slim`) on the first sandbox run.
- Writes `network_policies.draft.yaml`, `probe.findings.json`, `probe.profile.json`
  and `autofix-attestation.json` into the scanned folder.
- Caches sandbox results in your user cache folder under `trustabl-probe/results`.

## Privacy

- **Collection:** none. No telemetry, no model calls, nothing is sent to Trustabl.
- **Your code:** read and analyzed on your machine and never uploaded. Signing is
  turned off, so nothing goes to a transparency log.
- **Network access:** only GitHub (to download the Probe release), Docker Hub (for
  the sandbox images) and, when a Python tool declares dependencies, PyPI to
  install them before the sandbox run. The tool under test runs with its network
  blocked.
- **Storage:** the Probe binary in `~/.trustabl-probe/`, sandbox results in
  your user cache folder under `trustabl-probe/results`, and the four report files
  in the scanned folder. Delete any of them at any time.
- **Third parties:** nothing is shared with Trustabl or anyone else.
- **Trustabl's privacy policy** (for its hosted services): https://trustabl.ai/privacy/
- **Contact:** https://github.com/trustabl/agent-network-access-probe/issues

License: Apache-2.0.
