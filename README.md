# cproj — `/project` for Claude Code and every other coding agent

**Jump into any of your projects from inside your coding agent.** Local folders, repos on an SSH server and GitHub all
show up in one searchable list. Pick one, and the agent gets a compact briefing, tells you in ten lines where things
stand, proposes the next step (or grills you until the goal is clear) and gets to work. In Claude Code a badge in the
status line shows which project the session belongs to.

Built for Claude Code, and a standard [Agent Skill](https://agentskills.io), so the same `/project` works in **Codex,
Hermes Agent, Cline, pi / oh-my-pi, OpenClaw, OpenCode and Gemini CLI** — see [Other agents](#other-agents).

<p align="center">
  <img src="docs/briefing.svg" alt="/project weather: Claude briefs the project, proposes the next step and shows a project badge in the status line" width="880">
</p>

<p align="center">
  <a href="LICENSE"><img alt="MIT license" src="https://img.shields.io/badge/license-MIT-blue"></a>
  <img alt="Python 3.8+ standard library only" src="https://img.shields.io/badge/python-3.8%2B%20·%20stdlib%20only-3776ab">
  <img alt="Claude Code skill" src="https://img.shields.io/badge/Claude%20Code-skill-d97757">
</p>

---

## Why

Every new Claude Code session starts cold: which folder, what was I doing, is there a PR waiting, did I push that? You
end up re-explaining the project or letting Claude grep around for a while. `cproj` does that homework **before** Claude
reads your first message — in one shell call, typically under a second — and keeps notes so the next session starts warm.

## What you get

| | |
|---|---|
| **One index, three places** | Folders under `~/Projects` (or wherever you keep them), project folders on an SSH server, and your GitHub repos — merged by remote URL and name, cached so the list appears instantly. |
| **A briefing, not a tour** | Git state and recent commits, `CLAUDE.md` (with `@imports` resolved), status docs such as `HANDOFF.md` / `PROGRESS.md`, open issues and PRs, what differs on the server. |
| **Pick in the session** | `/project` asks inside Claude Code; `/project weath` jumps straight in; ambiguous input gets a short multiple choice. |
| **Grill me** | When the next step is not obvious, Claude asks one pointed question per round until the task fits in one sentence plus a done criterion. |
| **Status line badge** | `◆ weather-station  local` while a project is active, in the project's own colour; `◆ shop › checkout` in a subproject; `◇ name` when you are merely inside a project folder. Without `/project`, the first project folder the session works in becomes its badge automatically: it stays when the session goes back to `~`, follows it into another project folder, and never replaces a project you picked. |
| **Subprojects** | Big projects split into strands of work: git worktrees of a project fold into it automatically, and agents name the session's topic with `cproj sub payments` (reusing an existing one if it fits). Handoffs and sessions stay per subproject; `/project new shop-payments` is caught as a part of `shop`. |
| **Handoffs** | Switching projects or leaving with `/project-off` writes a short handoff note; closing the terminal records a mechanical one (new commits, uncommitted files). The next briefing starts with it. |
| **Resume sessions** | The briefing lists the last Claude sessions that touched the project, with a ready `claude -r <id>`. |
| **`/project status`** | Every project with loose ends — uncommitted work, unpushed commits, branches that never reached main, PRs waiting for your review, server vs local drift. |
| **Create projects** | `/project new garden-bot` checks for similar names everywhere, then scaffolds the folder, git, `CLAUDE.md`, `docs/PROGRESS.md`, optionally a GitHub repo. |
| **Cold storage** | Projects untouched for 120 days drop out of lists and search; `/project cold` shows them and picking one wakes it up. |
| **Any agent** | One skill for all harnesses: Claude Code runs the index before the model even starts; other agents run it as their first shell call. The CLI ships inside the skill folder. |
| **Desktop launcher** | `cproj launch` (bind it to a key in your window manager): pick a project → new terminal with Claude in it, new session or resume. |

<p align="center">
  <img src="docs/status.svg" alt="/project status output with five projects and their loose ends" width="880">
</p>

## How it works

```mermaid
flowchart LR
    subgraph sources["Where your projects live"]
        L["📁 local folders<br/>~/Projects/*"]
        S["🖥️ SSH server<br/>roots you configure"]
        G["🐙 GitHub<br/>gh api user/repos"]
    end
    subgraph cproj["cproj (one Python file)"]
        I["merged index<br/>server + GitHub cached 30 min,<br/>refreshed in the background"]
        B["briefing<br/>git · docs · PRs · handoffs · sessions"]
        E[("events.jsonl<br/>picks · handoffs · session ends")]
    end
    subgraph cc["Claude Code"]
        K["/project skill"]
        C["Claude"]
        SL["status line ◆ badge"]
        H["SessionEnd hook"]
    end
    L --> I
    S -. ssh .-> I
    G -. gh .-> I
    K -- "!cproj pick …" --> I --> B --> C
    C -- "cproj handoff" --> E
    H -- "cproj session-end" --> E
    E --> B
    I --> SL
```

The `/project` skill uses Claude Code's `` !`command` `` injection: `cproj pick <your input>` runs **before** Claude
sees the prompt, so the briefing is already in context — no tool round-trips, no exploration. Its first line is a
marker (`CPROJ: PICKED …`, `CHOOSE`, `AMBIGUOUS`, `NO MATCH`, `STATUS`, `COLD`, …) and the skill tells Claude exactly
how to react to each one.

### A project's life

```mermaid
stateDiagram-v2
    direction LR
    [*] --> Active: /project new NAME
    Active --> Picked: /project NAME
    Picked --> Active: /project-off, switch or terminal closed (handoff noted)
    Active --> Cold: untouched for cold_days
    Cold --> Picked: /project cold NAME
    Active --> Hidden: cproj ignore NAME
```

## Install

Requirements: Python 3.8+, git, and Claude Code or any agent listed under [Other agents](#other-agents). Optional: [`gh`](https://cli.github.com) (logged in) for GitHub, an SSH
host alias for the server, a dmenu-style picker such as `fuzzel`, `wofi --dmenu` or `rofi -dmenu` for the launcher.

```bash
git clone https://github.com/legifx/cproj.git ~/Projects/cproj
cd ~/Projects/cproj && ./install.sh
```

The installer is idempotent and backs up every file it touches. It

- links `cproj` into `~/.local/bin` and the skills `project` + `project-off` into `~/.claude/skills`,
  `~/.agents/skills` (the shared skills folder most agents read) and, if present, `~/.hermes/skills/productivity`,
- adds the status line (only if you do not have one yet) and a `SessionEnd` hook to `~/.claude/settings.json`,
- binds `ctrl+x p` → `/project` and `ctrl+x o` → `/project-off` in `~/.claude/keybindings.json` (unless taken).

Restart your agent and type `/project`. Update with `git pull`; remove with `./install.sh --uninstall`.

## Other agents

`skills/project` is a plain [Agent Skill](https://agentskills.io) with the CLI bundled in `scripts/cproj.py`, so any
harness that loads skills can use it — with or without `install.sh`:

```bash
./install.sh                                        # links into ~/.claude, ~/.agents and ~/.hermes skill folders
npx skills add legifx/cproj -g                      # or: the skills CLI, for 70+ agents
hermes skills install legifx/cproj/skills/project   # or: Hermes' own installer (repeat for skills/project-off)
```

| Agent | Skill folder it reads | Call it with |
|---|---|---|
| Claude Code | `~/.claude/skills` | `/project …` · `ctrl+x p` |
| Codex CLI | `~/.agents/skills` | `$project …` |
| Hermes Agent | `~/.hermes/skills/<category>` · `skills.external_dirs` | `/project …` |
| Cline | `~/.agents/skills` · `~/.cline/skills` | `/project` |
| pi · oh-my-pi | `~/.agents/skills` · `~/.pi/agent/skills` · `~/.omp/agent/skills` | `/skill:project …` |
| OpenClaw | `~/.agents/skills` · `~/.openclaw/skills` | `/project …` |
| OpenCode | `~/.agents/skills` · `~/.config/opencode/skills` | `/project` or ask for it |
| Gemini CLI | `~/.agents/skills` · `~/.gemini/skills` | `/project …` |
| Antigravity CLI | `~/.gemini/config/skills` (copied by `install.sh`, plus its status line) | `/project …` |

Tested end to end with Claude Code and Hermes Agent, and installed with the `skills` CLI; the other rows follow each
agent's documentation — reports and fixes welcome.

What differs outside Claude Code:

- **The index runs as the first tool call.** Claude Code executes `` !`cproj pick …` `` before the model starts (so
  does Hermes with `skills.inline_shell: true`); elsewhere the skill tells the agent to run it itself — one extra round-trip.
- **Questions** use the harness's own question tool when it has one, otherwise a numbered list.
- **Badge slots**: Claude Code, Codex (`CODEX_THREAD_ID`), Antigravity (`ANTIGRAVITY_CONVERSATION_ID`) and Hermes (via `${HERMES_SESSION_ID}` in the skill) get one
  badge per session. Other agents share one slot unless you set `CPROJ_SESSION`. Show the active project in any prompt
  or status bar with `cproj current` (`--json`, `--tsv`).
- **Status line, SessionEnd hook, keybindings and the resume list** are Claude Code features; handoffs via
  `/project-off` and switching work everywhere.
- The bundled CLI works without `install.sh`; put it on your PATH once with
  `ln -s <skills folder>/project/scripts/cproj.py ~/.local/bin/cproj` to make every call shorter.

## Usage

| In Claude Code | What happens |
|---|---|
| `/project` or `ctrl+x p` | Choose from recently used and active projects, or type a search term |
| `/project weather` | Search and jump in (exact, prefix, substring, description, fuzzy) |
| `/project shop checkout` | Straight into a subproject of `shop` — an existing one, or a new topic if `shop` is named exactly |
| `/project new garden-bot` | Duplicate check everywhere → a few questions → project created and picked |
| `/project status` | Every loose end across all projects (`/project status fetch` fetches remotes first) |
| `/project cold` · `/project cold fossil` | Show cold storage · wake a project |
| `/project +` | GUI picker instead of the in-session question |
| `/project-off` or `ctrl+x o` | Handoff if something happened, badge off, back to project-free work |

| In a shell | |
|---|---|
| `cproj list [--cold\|--all\|--json]` | The index; `L S G` = local / server / GitHub |
| `cproj status [--fetch]` | Same overview as `/project status` |
| `cproj sessions NAME` | Claude sessions that worked on a project |
| `cproj ignore 'server:*backup*'` | Hide projects by name or path glob, optionally for one source |
| `cproj sub [TOPIC\|-] [--desc=TEXT]` | Subprojects of the active project: list, switch to (or create) one, `-` = back to the whole project |
| `cproj color NAME [COLOR\|-]` | Badge colour of a project: 256-colour number or `#rrggbb`, `-` = automatic (stable per project) |
| `cproj current [--json\|--tsv]` | The active project of this session — for prompts and status bars of any tool |
| `cproj launch` | Desktop launcher — bind it to a key, e.g. niri: `Mod+P { spawn "cproj" "launch"; }` |
| `cproj refresh` | Reload the server/GitHub cache now |
| `cproj temp NAME [--desc=TEXT]` | Create (or find) a temporary project in `temp_dir`; prints `{"key","path"}` — e.g. one per agent session to resume after a reboot |
| `cproj drop NAME` | Delete a temporary project (normal projects are never touched) |
| `cproj keep NAME` | Turn a temporary project into a normal one (moved to the first `projects_dirs` entry) |

## Configuration

Everything is optional. Without a config, `cproj` indexes `~/Projects` and your GitHub repos.
Copy [`config.example.json`](config.example.json) to `~/.config/cproj/config.json` and keep what you need:

| Key | Default | Meaning |
|---|---|---|
| `projects_dirs` | `["~/Projects"]` | Folders whose subfolders are projects; the first one receives new projects |
| `skip_dirs` | `[]` | Subfolder names to leave out |
| `group_dirs` | `{}` | Folders that hold one family of projects, with a name prefix: `{"~/Projects/acme": "acme-"}` makes `~/Projects/acme/shop` the project `acme-shop`. Worktrees in `<folder>/_worktrees/<project>/<topic>` become subprojects |
| `server` | off | `{"host": "<ssh alias>", "roots": ["~"], "new_root": "~", "exclude": [...]}` |
| `github` | `true` | Include your repos (owner, collaborator, organisation member) via `gh` |
| `cold_days` | `120` | After how many quiet days a project moves to cold storage |
| `git_identity` | git's own | `{"name", "email"}` for the first commit of new projects |
| `template_dir` | built-in | Your own skeleton for new projects; `{name}`, `{desc}`, `{date}` are filled in |
| `temp_dir` | `~/.local/share/cproj/temp` | Where `cproj temp` puts throwaway projects (marked by a `.cproj-temp` file, status `temp`) |
| `on_create` | none | Command run after creating, e.g. to register the project elsewhere (`{name}`, `{path}`, `{desc}`) |
| `index_md` | none | A markdown table `\| **name** \| description \| status \| … \| entry file \|` with extra metadata |
| `registry_json` | none | A JSON list of `{name, path, status, note, progress, open_items}` from another project tracker |
| `picker` | fuzzel | dmenu-style command that prints the chosen **index** |
| `colors` | automatic | `{"<project>": 214 or "#rrggbb"}` badge colours (`cproj color` writes this) |
| `big_after` | `8` | After how many picks a project counts as big and agents are asked to name a subproject |
| `terminal` | first found | Terminal command for the launcher; `{dir}` and `{title}` are filled in |

## Privacy

`cproj` runs locally and sends nothing anywhere. It reads your project folders, runs `git`, `ssh <your host>` and
`gh` with your own credentials, and reads Claude Code's local transcripts (`~/.claude/projects`) only to find titles and
working directories of past sessions. Its own data stays on your machine:

| Path | Content |
|---|---|
| `~/.config/cproj/` | `config.json`, `ignore` |
| `~/.cache/cproj/` | index caches, per-session badges, recent picks — safe to delete |
| `~/.local/state/cproj/events.jsonl` | picks, handoff notes, session ends |
| `~/.local/state/cproj/subs.json` | subprojects agents named, with description and last use |

What ends up in Claude's context is what you would otherwise paste yourself: git logs, project docs, PR titles.

## Development

```bash
python3 -m unittest discover -s tests -v   # end-to-end tests in a throwaway HOME, no network
```

The CLI is one standard-library file, `skills/project/scripts/cproj.py` (`cproj.py` at the root is a symlink to it);
the skills are plain Markdown in `skills/`. Issues and pull requests welcome.

## License

[MIT](LICENSE)
