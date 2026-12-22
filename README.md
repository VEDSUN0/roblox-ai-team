# Roblox AI Studio Template

A small "game studio" for [Claude Code](https://code.claude.com/docs): one project manager and five specialist agents that design, build, and check Roblox games with you. It is tuned to use few tokens, so it works on a Claude Pro plan.

## How the 6-agent team works

You are the **Owner**. You describe what you want. The main Claude session reads `CLAUDE.md` and acts as **Project Manager**: it splits your goal into small playable slices and hands each one to a specialist.

| Agent | Model | Does |
|---|---|---|
| Project Manager (main session) | sonnet | Plans, delegates, reports to you |
| `game-designer` | haiku | Design doc, core loop, progression, roadmap |
| `tech-developer` | sonnet | Luau scripts, RemoteEvents, Rojo config |
| `ui-ux-designer` | sonnet | Menus, HUDs, mobile layout |
| `3d-artist` | sonnet | Blender models, rigs, FBX exports (optional) |
| `qa-security-tester` | haiku | Read-only exploit checks and playtests |

The PM shows you a short plan before big work, and asks before publishing, deleting, changing architecture, or spending money.

## Prerequisites

1. **Claude Code**, signed in. See the [install guide](https://code.claude.com/docs/en/setup).
2. **Git**: <https://git-scm.com/downloads>
3. **Roblox Studio**: <https://create.roblox.com/>
4. **Rojo 7.8.0**, installed through Aftman (below).
5. **Roblox Studio MCP** (below).
6. **Blender MCP** (optional, only for 3D work).

## Setup

### 1. Get the template

```bash
git clone <this-repository-url> roblox-ai-studio
cd roblox-ai-studio
```

### 2. Install Rojo

Download [Aftman](https://github.com/LPGhatguy/aftman/releases), unzip it, and run `./aftman self-install`. Open a new terminal in this folder, then:

```bash
aftman install
rojo --version        # expect 7.8.0
rojo plugin install   # adds the Rojo plugin to Roblox Studio
```

> Aftman is archived and no longer maintained. If it gives you trouble, [Rokit](https://github.com/rojo-rbx/rokit) is its successor and can read the same `aftman.toml`.

### 3. Connect Roblox Studio MCP

In Studio, open **Assistant**, then **… > Manage MCP Servers**, turn on **Enable Studio as MCP server**, and use **Quick connect** for Claude Code.

To add it by hand instead, name the server exactly `Roblox_Studio` (the agents rely on that name):

```powershell
# Windows (PowerShell)
claude mcp add Roblox_Studio -- cmd.exe /c '%LOCALAPPDATA%\Roblox\mcp.bat'
```

```bash
# macOS
claude mcp add Roblox_Studio -- /Applications/RobloxStudio.app/Contents/MacOS/StudioMCP
```

See the [Studio MCP docs](https://create.roblox.com/docs/studio/mcp) if it does not connect.

### 4. Optional: Blender MCP

Needs Blender and [uv](https://docs.astral.sh/uv/). Name the server exactly `blender`:

```bash
claude mcp add blender -- uvx mcp-for-blender
uvx mcp-for-blender install-addon
```

Then enable the add-on in Blender (**Edit > Preferences > Add-ons**) and start the server from its tab in the 3D viewport sidebar (press `N`). Details: [mcp-for-blender](https://github.com/ahujasid/mcp-for-blender). Disconnect it with `/mcp` when you are not doing 3D work, to save tokens.

### 5. Set the default subagent model

```powershell
# Windows (PowerShell), then open a new terminal
setx CLAUDE_CODE_SUBAGENT_MODEL haiku
```

```bash
# macOS / Linux: add to your shell profile
export CLAUDE_CODE_SUBAGENT_MODEL=haiku
```

This is a fallback for subagents that do not name a model. The five studio agents keep the models in the table above.

## Start a new game

Run this from the template's root folder, replacing `my-game` with your game's name.

```powershell
# Windows (PowerShell)
New-Item -ItemType Directory -Force projects | Out-Null; Copy-Item -Recurse templates/new-game-template projects/my-game
```

```bash
# macOS / Linux / Git Bash
mkdir -p projects && cp -r templates/new-game-template projects/my-game
```

Then start syncing and open Claude Code:

```bash
rojo serve projects/my-game/default.project.json
# in a second terminal, from the root folder:
claude
```

In Studio, open a place, click **Rojo > Connect**, and tell Claude what to build, for example: *"Make a simple coin-collecting game in projects/my-game. Show me the plan first."*

## What is in here

```
CLAUDE.md                     Project Manager rules
.claude/agents/               The five specialists
.claude/settings.json         Default model and safety rules
templates/new-game-template/  Starting point for each game
aftman.toml                   Pins Rojo 7.8.0
```

## Safety rules

`.claude/settings.json` blocks reading `.env` files, `rm -rf`, force pushes, and requests for an Opus subagent, and asks before `git push` or deleting files.

These rules are guardrails, not a sandbox:

- The rules match command text, so a command written another way (such as `git -C . push`) is not caught. On Windows, the `PowerShell(...)` rules block a recursive forced `Remove-Item` and ask before `git push` or any other `Remove-Item`.
- `Agent(model:opus)` only stops a call that asks for Opus. It does not check the `model` line in an agent file.

## License

[MIT](LICENSE)
