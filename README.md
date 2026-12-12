```
      _       _    __ _ _
   __| | ___ | |_ / _(_) | ___  ___
  / _` |/ _ \| __| |_| | |/ _ \/ __|
 | (_| | (_) | |_|  _| | |  __/\__ \
  \__,_|\___/ \__|_| |_|_|\___||___/
```

**A terminal that comes to you.**

Ghostty on top of two multiplexers you can swap with one hotkey, a Neovim you
can live in, and an agent layer that watches every coding agent running on the
machine: the moment one finishes its turn or stops to ask you something, you
are already in front of it.

Everything here is a symlink from this repo. No framework, no bootstrap magic,
one manifest that says what goes where. Every trap that cost an evening is
written down at the bottom.

![shell](https://img.shields.io/badge/shell-zsh-89b4fa)
![editor](https://img.shields.io/badge/editor-LazyVim-a6e3a1)
![theme](https://img.shields.io/badge/theme-Catppuccin%20Mocha-f5c2e7)

## What's in here

| | |
|---|---|
| **Ghostty** | launches straight into a multiplexer; every `Cmd` shortcut is forwarded as a tmux prefix sequence, so the same keys work over SSH |
| **tmux** | session persistence across reboots, sesh picker, extrakto, hand-written Catppuccin status bar |
| **mux** | Ghostty's launcher: attaches to the tmux session `main` |
| **Neovim** | LazyVim, 34 language servers, debugger, tests, harpoon, format on save |
| **Agent redirection** | live state of every coding agent, and automatic focus when one finishes or needs you |
| **pane-run** | agent commands run in a pane you can see, not in the agent's hidden shell |
| | plus yazi, lazygit + delta, gitmux, starship, zed |

## Install

```sh
git clone https://github.com/mirkobozzetto/dotfiles ~/dotfiles
~/dotfiles/install.sh
```

`install.sh` reads `links.conf` and symlinks each config into place. A target
that already exists without being a link is left alone and reported as
`skip`: your machine's own config may hold things this repo does not carry,
such as tmux plugins, yazi bookmarks or ghostty themes. Move it aside
yourself to adopt it.

Dependencies, shortcuts and troubleshooting: **[SETUP.md](SETUP.md)**.

## Launcher

Ghostty runs `~/.config/mux`, which attaches to (or starts) the tmux session
`main`.

## Agent redirection

tmux watches your coding agents and bring you to the one that is
blocked on you (permission prompt, question). A finished turn does not steal
focus: switch to it yourself (`Cmd+Shift+G` / prefix+g, or the picker).

On tmux, `tmux/agent-auto-jump.sh` reads pane options written by the agents'
hooks.

## Commands in a visible pane

Coding agents run their shell commands out of sight. `claude/bin/pane-run`
sends them to a real pane instead, waits for the exit code, and relays the
output back. It uses tmux, and says so when it falls back to
local execution.

It is wired from `claude/hooks/pane-route.cjs` for Claude Code and from
`omp/extensions/pane-run.ts` for OMP. Known limit, shared by both
multiplexers: a command that calls `exit` itself kills the piped subshell
before the return code is written, so the wait is capped and falls back.

## A few things that took a while to get right

**Ghostty must start a login shell.** Otherwise the tmux server inherits
macOS's minimal PATH, `/opt/homebrew/bin` is missing, and every plugin dies
with exit 127.

**`Cmd` keys are sent as text, not bound to actions:**

```
keybind = cmd+p=text:\x00o
```

`\x00` is what `Ctrl+Space` transmits, so `Cmd+P` reaches tmux as `prefix o`.
You never type the prefix, and nothing breaks over SSH.

**A background process owns no tmux client**, so `switch-client` silently
does nothing unless you name one with `-c`.

## Vibe Island

[Vibe Island](https://vibeisland.app) puts every AI coding session in the
macOS notch: live status, questions, and one-click jump to the session.
Optional here, but `tmux/vibe-island-jump-bridge.sh` exists for it.

Clicking a card is supposed to land you on the right tmux pane. In 1.0.42 it
brings the terminal forward and stops there - the binary contains `list-panes`
but no `switch-client`, `select-window` or `select-pane`, so it can find the
pane and not reach it. With every session inside one window, you land wherever
you already were.

It does log the pane it meant to reach on each click, so the bridge tails that
log and runs the three missing commands. Clicking works as advertised.

This reads another app's log format, so treat it as a splint, not a fix: if
they change the format, jumps quietly stop and you are back to today's
behaviour. `/tmp/vibe-island-jump-bridge.log` shows whether it still fires.
Delete the script and its two lines in `tmux.conf` to remove it.

## Layout

```
ghostty/  tmux/  mux/  nvim/  yazi/  lazygit/  bat/  starship/  gitmux/
zed/  warp/  claude/  omp/
links.conf     install.sh     SETUP.md
```

`links.conf` is the single source of truth for what gets symlinked where.
To add an app: move its config here, add a line, run `./install.sh`.

`claude/` and `omp/` carry only the pane-run wiring.

## License

MIT. Take what you like.
