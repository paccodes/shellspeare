# Installing Shellspeare

Shellspeare ships as a single skill (`skills/shellspeare/`) with thin adapter files at the repo root for agents that look elsewhere for their persona instructions. Pick the section that matches your agent.

## Claude Code

### As a plugin marketplace (recommended)

```
/plugin marketplace add paccodes/shellspeare
/plugin install shellspeare@shellspeare
```

This installs both the skill and the `/shellspeare` slash command (defined in [`commands/shellspeare.md`](commands/shellspeare.md)) for summoning the Bard mid-session if the voice goes quiet.

### As a personal skill (no plugin)

```bash
git clone https://github.com/paccodes/shellspeare.git
mkdir -p ~/.claude/skills
ln -s "$(pwd)/shellspeare/skills/shellspeare" ~/.claude/skills/shellspeare
```

Restart Claude Code (or wait — skill directories are live-watched once present). The `/shellspeare` slash command is not registered in this mode; ask Claude for "shellspeare" by name instead, or use the plugin install above.

### As a project skill

Copy `skills/shellspeare/` into your project's `.claude/skills/` directory. (Same caveat as the personal-skill mode: no `/shellspeare` slash command — use the plugin install for that.)

## Codex CLI (and any agent that reads `AGENTS.md`)

Drop the `AGENTS.md` from this repo into the root of your project. Codex CLI auto-loads it on every session.

```bash
curl -fsSL https://raw.githubusercontent.com/paccodes/shellspeare/main/AGENTS.md -o AGENTS.md
```

If you already maintain an `AGENTS.md`, append Shellspeare's content to it under a `## Shellspeare` heading.

## Gemini CLI

This repo is a valid Gemini CLI extension — `gemini-extension.json` points at `GEMINI.md`. Install it as an extension:

```bash
gemini extensions install https://github.com/paccodes/shellspeare
```

Or, for a one-off project, drop `GEMINI.md` into the project root and Gemini CLI will pick it up.

## Cursor, Windsurf, Cline, Copilot, and 40+ other agents

The cleanest cross-agent distribution path is the upstream [`skills`](https://github.com/vercel-labs/skills) CLI, which knows how to write the right rule file into the right location for each agent:

```bash
# Cursor
npx skills add paccodes/shellspeare -a cursor

# Windsurf
npx skills add paccodes/shellspeare -a windsurf

# Cline
npx skills add paccodes/shellspeare -a cline

# GitHub Copilot
npx skills add paccodes/shellspeare -a github-copilot
```

See [`skills` agent profiles](https://github.com/vercel-labs/skills#supported-agents) for the full list (Junie, Trae, Warp, Tabnine, Replit, opencode, OpenHands, and more).

## Anywhere else

Any agent that reads a single Markdown context file from the project root will work — point it at `skills/shellspeare/SKILL.md`, or copy the contents of `AGENTS.md` into whatever filename your agent expects.

## Uninstalling

- **Plugin marketplace**: `/plugin uninstall shellspeare`
- **Personal skill**: `rm ~/.claude/skills/shellspeare`
- **`npx skills`**: `npx skills remove paccodes/shellspeare -a <agent>`
- **Adapter files**: delete the `AGENTS.md` / `GEMINI.md` / `gemini-extension.json` you copied in.
