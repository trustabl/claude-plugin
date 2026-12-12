---
name: generate-reliability-skill
description: >-
  Use before writing or changing AI agent code in a repository (Claude Agent SDK,
  OpenAI Agents SDK, Google ADK, MCP, LangChain/LangGraph, CrewAI, Pydantic AI,
  Vercel AI SDK, AutoGen), or when the user asks for Trustabl Forge or a
  pre-coding reliability skill. Generates a SKILL.md from Trustabl's detection
  rules for the agent SDKs the repository uses, so you apply them while you code.
---

# Generate a pre-coding reliability skill with Trustabl Forge

Forge reads the repository's dependency manifests (`package.json`,
`pyproject.toml`, `requirements.txt`, `go.mod` and others), finds the agent SDKs
it uses, and prints a `SKILL.md` built from Trustabl's detection rules for exactly
those SDKs. It makes no model call and needs no API key.

## Run it

Forge is part of the open-source Trustabl analyzer (`trustabl forge`, 0.1.14 or later).

This plugin never downloads or installs anything. The Trustabl CLI is installed once by the user, with the
setup step in the plugin's README ([../../README.md](../../README.md), "One-time setup"), which pins version 0.1.19 and
its SHA-256. Run this block with the Bash tool to find it; it only looks on disk and makes no network call. A `trustabl` already on `PATH` (for example from Homebrew or Scoop) is used too.

```bash
TRUSTABL_BIN=""; for c in "$HOME/.trustabl/cli/v0.1.19/trustabl" "$HOME/.trustabl/cli/v0.1.19/trustabl.exe" "$(command -v trustabl 2>/dev/null)"; do if [ -n "$c" ] && "$c" version >/dev/null 2>&1; then TRUSTABL_BIN="$c"; break; fi; done
echo "TRUSTABL_BIN=${TRUSTABL_BIN:-not installed}"
```

Shell state does not carry between Bash calls: start each later command with `TRUSTABL_BIN="<the printed path>";`.
If it prints `not installed`, stop. Tell the user Trustabl is not set up yet and point them to "One-time setup" in
the README. Do not download, install or run any installer yourself, and do not run the setup step for them.

```bash
"$TRUSTABL_BIN" forge <repo>                               # detected SDKs only
"$TRUSTABL_BIN" forge <repo> --policy mcp,openai_sdk       # add SDK categories not yet in a manifest
"$TRUSTABL_BIN" forge <repo> --lang python,typescript      # add languages: python, typescript, go
```

`<repo>` is `.` unless the user named another directory. The SKILL.md goes to
stdout; any note or warning goes to stderr. The first run also fetches
Trustabl's rules; after that it works from cache.

**No SDK detected:** exit code 1 with `no SDKs detected` on stderr means no
supported SDK is declared in the manifests. If the repository does use one (for
example declared only in a subfolder's manifest), run again with `--policy`
naming it, and say so.

## Save it

Save the output to `.claude/skills/trustabl-pre-coding/SKILL.md`:

- If no file is there, write it.
- If one is there, replace it **only if it starts with a Forge stamp**
  (`<!-- generated: `); a file without the stamp is a hand-written skill: never
  overwrite it, tell the user instead and offer another path.

The stamp line reads `<!-- generated: <date> | rules: <version> | schema: <n> |
sdks: <list> | template: <n> -->`. Report the SDKs it covers and the rules
version, then follow the skill's rules while you write code.
