# agent-reliability-skills for Claude Code

A Claude Code plugin for Trustabl Forge: Claude generates a pre-coding reliability skill for your repository, so it
applies Trustabl's rules while it writes code instead of meeting them later as scan findings.

Install in Claude Code:

```
/plugin install agent-reliability-skills --marketplace trustabl/agent-reliability-skills
```

Use it with `/agent-reliability-skills:forge [repo]`, or ask Claude for a reliability skill before agent work; the
`generate-reliability-skill` skill takes it from there.

## What it does

- Reads your repository's dependency manifests (`package.json`, `pyproject.toml`, `requirements.txt`, `go.mod` and
  others) and finds the agent SDKs it uses: the Claude Agent SDK, OpenAI Agents SDK, Google ADK, MCP, LangChain and
  LangGraph, CrewAI, Pydantic AI, the Vercel AI SDK, AutoGen and more.
- Builds a `SKILL.md` from Trustabl's detection rules for exactly those SDKs and saves it to
  `.claude/skills/trustabl-pre-coding/SKILL.md`, replacing an existing file there only if Forge generated it.
- Makes no model call and needs no API key.

## How it runs

The plugin has no MCP server, hooks or scripts, and it downloads nothing by itself. You install the open-source
[Trustabl analyzer](https://github.com/trustabl/agent-reliability-analyzer), which runs `trustabl forge`, once with
"One-time setup" below, which pins the version and its SHA-256; the skill then finds it and runs it with the Bash
tool. It works on macOS, Linux and Windows (Git Bash). For Cursor and other MCP clients,
use the MCP server instead: [plugin/README.md](https://github.com/trustabl/agent-reliability-skills/blob/main/plugin/README.md).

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

## Requirements

Nothing beyond Claude Code.

## Privacy

- **Collection:** none by default. The plugin sends nothing to Trustabl. The analyzer's own `TRUSTABL_TELEMETRY`
  setting applies to the binary it runs, and it is off until you configure it.
- **Your code:** read on your machine (only the dependency manifests are needed) and never uploaded.
- **Network access:** only GitHub, to download the analyzer release and Trustabl's rules repository. After that it
  works offline from cache.
- **Storage:** the analyzer binary in `~/.trustabl/cli/`, the analyzer's rules cache, and the `SKILL.md` it
  writes into your repository. Delete any of them at any time.
- **Third parties:** nothing is shared with Trustabl or anyone else.
- **Trustabl's privacy policy** (for its hosted services): https://trustabl.ai/privacy/
- **Contact:** https://github.com/trustabl/agent-reliability-skills/issues

License: Apache-2.0.
