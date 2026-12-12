# Trustabl for Claude

Find and fix reliability and safety gaps in AI-agent code, without leaving Claude.

Trustabl is a static analyzer for agent codebases. It inventories the agents, tools, subagents, skills and MCP servers in a repository, then evaluates each one against a versioned rule pack covering nine agent SDKs: Claude Agent SDK, OpenAI Agents SDK, Google ADK, MCP, LangChain, LangGraph, CrewAI, AutoGen AG2, Pydantic AI and Vercel AI.

It looks for the failure modes ordinary code review misses. A tool that shells out and can be prompt-injected. An agent session with no turn limit. A tool that fetches a caller-controlled URL. A network call with no timeout.

## What this plugin gives you

- **`trustabl-scan` skill** — scans a repository and reports findings with severity, exact file and line, and a suggested fix
- **`trustabl-enrich` skill** — takes findings further, proposing concrete replacements for the code it flags
- **`trustabl` agent** — a subagent that runs the scan, review and apply loop end to end
- **A pinned, checksum-verified CLI** — installed by the plugin itself, so Claude can scan on request

## One-time setup

The plugin itself never downloads or runs anything it did not ship with. Before the first use, run this once in a
terminal (Git Bash on Windows). It downloads Trustabl 0.1.19 from
[github.com/trustabl/agent-reliability-analyzer](https://github.com/trustabl/agent-reliability-analyzer/releases/tag/v0.1.19), checks it against the SHA-256 pinned
below (a mismatch installs nothing) and puts it in `~/.trustabl/cli/v0.1.19/`. It needs `curl`, `tar` or `unzip`, and
`sha256sum` or `shasum`.

```bash
V=0.1.19; D="$HOME/.trustabl/cli/v$V"
case "$(uname -s)" in MINGW*|MSYS*|CYGWIN*) OS=windows; EXT=zip ;; Darwin) OS=darwin; EXT=tar.gz ;; *) OS=linux; EXT=tar.gz ;; esac
case "$(uname -m)" in arm64|aarch64) ARCH=arm64 ;; *) ARCH=amd64 ;; esac; [ "$OS" = windows ] && ARCH=amd64
case "${OS}_${ARCH}" in
  linux_amd64) SHA=88b7b6bf877e898dc3fd7ef9acb46a7706035c7ad16a83b251fff067b47240e5 ;;
  linux_arm64) SHA=cba151bf708f9a2f7b1cdd91a4690010cf8bef586befd0b4ad31d303c3f69ac6 ;;
  darwin_amd64) SHA=5e6ce5900bdcb899081a52a189448c11c9dcb02be8c1b0becad268acd2c7f59a ;;
  darwin_arm64) SHA=bb911edb9a26462fb8fb08d7f2fe6e285abeae8809c70d9b252bd1406e6dd03d ;;
  windows_amd64) SHA=9456dc62fbd20de1e749c2d17707daaa5fb33e329f37b3442e7f837e22b64b37 ;;
  *) SHA= ;;
esac
A="trustabl_${V}_${OS}_${ARCH}.$EXT"; T="$(mktemp -d)"
SUM=sha256sum; command -v sha256sum >/dev/null || SUM="shasum -a 256"
if [ -n "$SHA" ] && curl -fsSL "https://github.com/trustabl/agent-reliability-analyzer/releases/download/v$V/$A" -o "$T/$A" &&
   (cd "$T" && echo "$SHA  $A" | $SUM -c -) && mkdir -p "$D" &&
   if [ "$EXT" = zip ]; then unzip -oq "$T/$A" -d "$D"; else tar -xzf "$T/$A" -C "$D"; fi; then
  echo "Installed trustabl $V in $D"
else
  echo "Setup failed: nothing was installed"
fi
rm -rf "$T"
```

To update later, run the setup block from a newer version of this README.

If you prefer a package manager, these install the same CLI from Trustabl's own sources: `brew install trustabl/tap/trustabl` (Homebrew tap `github.com/trustabl/homebrew-tap`) or `scoop bucket add trustabl https://github.com/trustabl/scoop-bucket` then `scoop install trustabl`. The plugin uses a `trustabl` it finds on `PATH`.

## What it does on your machine

This plugin is honest about what it runs, because you should not have to read the source to find out.

- **It downloads nothing by itself.** You install the Trustabl CLI once with the
  "One-time setup" step above, which pins the version and its SHA-256. The plugin
  only looks for that CLI on disk and runs it.
- **Scanning runs entirely on your machine.** There is no hosted scanner, no account, no source code upload, and no LLM in the analysis path.
- **Rules are fetched at scan time** from a signed channel served from
  `github.com/trustabl/agent-reliability-rules`, so new detections arrive
  without upgrading the binary.
- **Telemetry is opt-in and defaults to disabled.** When enabled, it sends the
  command name, operating system, architecture and flags used to
  `us.i.posthog.com`. It never sends source code, file paths, repository names,
  or finding details. Retention is covered by the
  [privacy policy](https://trustabl.ai/privacy).

Those three are every destination the plugin contacts. Nothing else leaves your
machine.

The pinned CLI version and its SHA-256 are in "One-time setup" above. Trustabl is Apache-2.0 licensed and its source is at
[trustabl/agent-reliability-analyzer](https://github.com/trustabl/agent-reliability-analyzer).

## Requirements

The Trustabl CLI, installed once with "One-time setup" above (macOS, Linux, or
Windows with Git Bash). The plugin ships no scripts, hooks or MCP server.

## Reading the results

Findings carry a severity from `critical` down to `info`, a confidence score, the exact file and line, and a written fix. A readiness score is computed across the surfaces found, so a repository with one bad tool out of fifty scores differently from one with one bad tool out of two.

A finding is a weakness, not a proven exploit, and severity reflects the shape of the risk rather than a demonstrated attack. An empty result is not a pass: check the inventory counts first, because a high score over an empty inventory means nothing was analysed.

## Privacy

[Privacy policy](https://trustabl.ai/privacy) · privacy@trustabl.ai

## License

Apache-2.0. See [LICENSE](../LICENSE).
