# Linuxagent

One Android app that is a Linux computer for [OpenCode](https://github.com/anomalyco/opencode). You open it
and OpenCode starts.

- **Inside:** Termux, the Termux:API phone features, Debian 13 with Node 24, Python, a C compiler, git and
  OpenCode 2.7.0, using Gemini 4 Hydrogen.
- **Also:** home screen widget, shortcuts, run-at-boot scripts, floating window, voice tasks, colors and fonts.
- **Phone access:** one "Allow everything" button. OpenCode can read the screen, tap and type, open apps, use
  the camera, location, notifications and files, and send SMS or make calls.

## Build it on GitHub (works from the phone browser)

1. In your repository: **Add file > Upload files**, choose `linuxagent.zip`, **Commit changes**.
   This also starts the old workflow once. Ignore that run.
2. Open `.github/workflows/build.yml`, tap the pencil, replace everything with the new `build.yml`, commit.
3. Open **Actions** and wait for "Build Linuxagent APK" to turn green.
4. Open **Releases > linux-...** and download `linuxagent-arm64.apk`.

## Install

1. **Uninstall the old Dragon Agent app, Termux and Termux:API first.** This deletes their files, so copy out
   anything you need.
2. Install the APK. Keep about 3 GB free.
3. Open it. Debian unpacks on first start (keep the app open). The **Full phone access** screen appears:
   tap **Allow everything** and switch on each page Android opens.
4. Swipe from the left edge, tap **Gemini API key**, paste your key, then press Enter in the terminal.
5. On XOS also turn on **Auto-start** for Linuxagent (button at the bottom of Phone access).

## Use

The left drawer has OpenCode, Voice task, Linux shell, Termux shell, Shortcuts, Floating window, Colors and font,
Gemini API key and Phone access. In a terminal:

| Command | Does |
|---|---|
| `linux` | open OpenCode |
| `linux shell` | Debian shell |
| `linux run CMD` | run one command in Debian |
| `linux reset` | reinstall Debian (your `~/linux` folder is kept) |

`~/linux` is `/root` inside Debian. Files in `~/linux/shortcuts` show up under Shortcuts (`.txt` or `.md` is a
task for OpenCode, anything else a script). Scripts in `~/linux/boot` run after a restart.
Tasker can use Termux's own RUN_COMMAND intent.

## Read before you allow everything

- **What OpenCode reads goes to Google.** On the free Gemini tier, Google uses it to improve its products,
  human reviewers may read it, and its [terms](https://ai.google.dev/gemini-api/terms) say not to submit
  personal or sensitive information. Think about SMS, contacts, notifications and banking screens.
- **SMS and calls ask on screen first.** That stops accidents. It is not a security wall: everything runs as
  one app.
- **Everything else is not gated by the app.** For example, tapping "Send" in another app through screen
  control. OpenCode is told to ask you, but that is an instruction, not a lock. A message or web page could
  try to trick it.
- Deleting from `/sdcard` with `rm` asks first. That covers the usual forms, not every way to delete.
- This is not root. Android still blocks what no normal app can do.
- There is no graphical desktop (Termux:X11 is not included).
