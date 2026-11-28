# Install Trustabl plugins in Claude Code

Trustabl's Claude Code plugins are in review for the Claude Directory. Until they appear there, install them straight from GitHub. Each command below runs inside a Claude Code session.

| Plugin | What it does |
|---|---|
| **Trustabl** (Agent Reliability Analyzer) | Scans agent, tool and MCP-server code for reliability and safety weaknesses, and can apply the fixes. |
| **Probe** (agent-network-access-probe) | Drafts a network allow list for an agent tool and checks it for runtime problems. |
| **Forge** (agent-reliability-skills) | Generates a pre-coding reliability skill for your repo, so Claude follows the rules while it writes code. |

## Requirements

- [Claude Code](https://docs.claude.com/en/docs/claude-code) installed.
- Network access to github.com. Each plugin downloads a pinned Trustabl release and checks it against the release checksums before running it.
- Probe only: Docker running, if you want it to run the tool in a network-blocked sandbox. Without Docker, Probe still runs its static checks.

## Install

### Trustabl (Analyzer)

```
/plugin marketplace add trustabl/claude-plugin
/plugin install trustabl@trustabl
```

### Probe

```
/plugin marketplace add trustabl/agent-network-access-probe
/plugin install agent-network-access-probe@agent-network-access-probe
```

### Forge

```
/plugin marketplace add trustabl/agent-reliability-skills
/plugin install agent-reliability-skills@agent-reliability-skills
```

You can also type `/plugin` on its own and pick a plugin from the menu after adding its marketplace. Restart Claude Code if a new command doesn't show up right away.

## Use

| Command | What it does |
|---|---|
| `/trustabl:scan [path or GitHub URL]` | Scan a repo for agent reliability and safety weaknesses. Defaults to the current folder. |
| `/trustabl:fix [path, or a severity such as high]` | Scan, then apply the suggested fixes. |
| `/agent-network-access-probe:scan [tool directory]` | Check one agent tool: network allow list and runtime problems. |
| `/agent-reliability-skills:forge [repo path] [--policy sdk,...] [--lang python,...]` | Write a pre-coding reliability skill into the repo. |

You don't have to type the commands. Each plugin also ships a skill, so asking in plain words works too. For example, "scan this repo for agent reliability issues" or "draft a network allow list for this tool".

## Update or remove

```
/plugin marketplace update trustabl
/plugin uninstall trustabl@trustabl
```

Use the same pattern for Probe and Forge, with their marketplace and plugin names from the Install section.

## Links

- Analyzer: https://github.com/trustabl/agent-reliability-analyzer
- Probe: https://github.com/trustabl/agent-network-access-probe
- Forge: https://github.com/trustabl/agent-reliability-skills
- Website: https://trustabl.ai
