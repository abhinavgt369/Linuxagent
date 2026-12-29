# Dragon Agent

One Android app: Termux + Termux:API + GooseX (your own CLI) + Goose + OpenCode, with a button
that installs Antigravity CLI and Hermes Agent. Made for the Infinix Note 7 (Android 10, 64-bit).

**Status:** the Python CLI is tested on a computer and the Android patch compiles in part, but the
full APK has never been built or run on a phone. Expect the first GitHub build to need a fix.
If it fails, open the red step, copy the last 30-40 lines and send them to me.

## 1. Build it on GitHub (works from the phone browser)

1. Make a new repository. A public one has free unlimited build time; a private one has a monthly limit.
2. **Add file -> Upload files**: upload `dragon-agent.zip` (do not unzip it) and commit.
3. **Add file -> Create new file**, name it exactly `.github/workflows/build.yml`, paste the whole
   `build.yml` I sent, and commit. This starts the build.
4. Watch it under **Actions**. When it is green, get `dragon-agent-arm64.apk` from **Releases**.

If a button is missing on the phone, turn on "Desktop site" in the browser.

## 2. Install

1. **Back up anything you need from Termux, then uninstall Termux and Termux:API.** This app uses
   the same package name (`com.termux`), because Termux's programs only run from that path.
2. Install the APK and allow "install unknown apps". Open it once and wait for the first-time unpack.
3. Swipe from the left edge. Tap **Gemini API key**, paste your key and save.
4. Tap **Set up agents** on Wi-Fi. Goose and OpenCode come from inside the APK. Antigravity and
   Hermes are downloaded from their makers (Hermes compiles on the phone and is slow).
   Keep a few GB of storage free.
5. Tap **GooseX (my CLI)** and ask for something.

### Phone settings

- Battery: allow Dragon Agent to run in the background and lock it in Recent apps. Without this,
  XOS may kill long jobs, schedules and the Telegram bot.
- Permissions (Settings -> Apps -> Dragon Agent): grant only what you want the agent to use
  (SMS, phone, camera, microphone, location, contacts, notifications).
- "Display over other apps": needed so the app can open screens from the background.
- **Screen control** button: enables the accessibility service so the agent can read the screen,
  tap and type. Leave it off unless you need it.

## Python and Node

Both are built in: Python with `pip`, and Node.js (LTS) with `npm`, for GooseX, Goose,
Antigravity and Hermes. OpenCode runs in its own Debian system, which has its own Python 3 and an
older Node (18); packages you install on one side are not visible as installed on the other.
Some `pip` or `npm` packages also need a compiler: `pkg install clang make`.

You can switch agents at any time from the sidebar. Each button opens a new terminal session and
they all use the one Gemini key.

## 3. GooseX

| Want | Do |
|---|---|
| Code, run, fix, save | just ask |
| Plan first, change nothing | `/plan`, then `/build` |
| See or revert changes | `/diff`, `/undo` |
| Make it prove the code works | `/verify python -m unittest` |
| Parallel subagents | "review this with two subagents"; in a git repo ask for separate worktrees |
| Run something later | `/schedule every day at 08:00 summarise my notifications` |
| Scheduled jobs | `/schedules`, `/unschedule 1` |
| Review | `/review` |
| Memory and skills | automatic; `/memory`, `/skills`, `/learn off` |
| Your own slash command | `~/.dragon/commands/name.md` (`$ARGS` is replaced) |
| Activity and tokens | `/log`, `/stats` |
| Another model provider | `/provider openai URL MODEL`, key: `goosex secret OPENAI_API_KEY` |
| Telegram | sidebar -> **Telegram bot** (only your chat id is obeyed) |
| Voice | sidebar or widget -> **Voice** |
| MCP tools | `mcpServers` in `~/.dragon/config.json` |

MCP example:

```json
{"mcpServers": {"demo": {"command": "python", "args": ["/path/to/server.py"]}}}
```

The home screen widget has Ask, Voice and Automate buttons. Automations are recipes in
`~/.dragon/recipes/`.

## 4. Safety

- GooseX asks before changing files, running commands or controlling the phone. `--yolo` or
  `/yolo` skips most questions. SMS, calls and some dangerous commands are asked every time, and
  refused in scheduled jobs.
- That check is a safety net, **not a sandbox**. A clever command can get around it, and anything
  running in the app can read your API key file. proot (used for OpenCode) is not a security boundary.
- Goose, OpenCode, Antigravity and Hermes have their own permission rules. The GooseX checks do
  not apply to them.
- Web pages and messages can contain instructions aimed at the AI. Read what you approve.
- The APK is a debug build signed with Termux's public test key, so only install APKs from your
  own repository.
- Parallel subagents and long tasks use your Gemini quota quickly.

## 5. Your GooseX plan: what is not in this version

Your plan describes 10-12 months of work for a small team. Built here: coding loop with diffs and
verification, searchable memory (SQLite), skill saving, scheduler with retries, parallel subagents
with git worktrees, recipes, custom commands, MCP, Telegram, permissions, logs, token counts and
OpenAI-compatible models.

Not built:

- Desktop, web or IDE interfaces, and a graphical swarm dashboard
- Vector-embedding memory (word search is used instead)
- Windows/macOS automation and a browser-automation engine (screen control and MCP only)
- Docker sandbox
- Slack and Discord
- Models running on the phone (use a server with an OpenAI-compatible address)
- Team features and benchmarks

GooseX is its own Python program, not a fork of Goose's Rust code. Goose itself is included next
to it. One correction to the plan: Goose already has a scheduler (`goose schedule`).

## Updating

Upload a new `dragon-agent.zip`, wait for the build and install the new APK over the old one.
GooseX scripts refresh when the app opens. Changes to the bundled Linux packages only apply on a
fresh install (clearing app data deletes your files).

## Layout

`cli/` GooseX, `overlay/` Android sidebar, widget and screen control, `rootfs/` launcher scripts,
`scripts/` build-time patching, `tests/` run with `python3 -m unittest discover -s tests`.
