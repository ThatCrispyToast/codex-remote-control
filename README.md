# codex-remote-control

Control a local Codex session from the official Claude apps or [claude.ai/code](https://claude.ai/code).

![Codex in a terminal beside the same session in Claude Desktop](docs/demo.gif)

## Quickstart

Needs [Codex CLI](https://github.com/openai/codex) 0.170+ and Claude Code on the
same machine, signed in (`claude`, then `/login`).

```sh
# Install
uv tool install git+https://github.com/ThatCrispyToast/codex-remote-control
codex mcp add codex-rc -- codex-rc --mcp   # enables file sending
```
```sh
# In Codex
!codex-rc "optional-session-name"
```

Open the link it prints, or pick the session under **Remote Control** in Claude.

## Features

- Prompts from your phone, desktop or browser; steer or stop a running turn
- Commands, edits and approval requests in the chat, and Codex's questions to
  answer there
- Changes and Files panels, `@` file mentions, attachments, `/btw` side questions
- Files from Codex in the chat, to open or download, and the pictures it looks
  at
- Slash commands: a fresh thread, ending the session, model, reasoning effort,
  Fast mode, compaction, review, background terminals
- Terminal and Claude on the same thread at once

## Installation

**uv:** `uv tool install git+https://github.com/ThatCrispyToast/codex-remote-control`

**pipx:** `pipx install git+https://github.com/ThatCrispyToast/codex-remote-control`

**Codex can't find `codex-rc`:** `uv tool update-shell`. A `!` command gets your
login shell's PATH.

## Usage

```sh
# In Codex
!codex-rc                              # put this session on Remote Control
!codex-rc My Project                   # same, under a name that survives reconnects
!codex-rc --stop                       # take it off, ending its session; !codex-rc reopens it

# From a shell: prints the session link, runs until Ctrl-C
codex-rc                               # new thread in this directory
codex-rc --last                        # this directory's most recent thread
codex-rc --thread <thread-id>          # a specific thread
codex-rc -C ~/project My Project       # new thread in another directory, named
codex-rc -m <model>                    # new thread on that model
codex-rc --remote unix:///tmp/app.sock # a thread of the app-server listening there
codex-rc -v                            # log what crosses the bridge

# Either
codex-rc --list                        # threads on Remote Control from this machine, idle or running
codex-rc --stop                        # stop the only one
codex-rc --stop --thread <thread-id>   # stop that one
```

- A new session starts with the thread's latest turns: up to 30, fewer when they
  are long.
- Closing the terminal leaves the session up. `codex resume` rejoins it, even
  a new thread before its first turn. A new thread given a name takes it in
  Codex too.
- Codex is told when its thread goes on Remote Control and when it comes off,
  in a note only its model sees, so it knows you may be reading on another
  device.
- `--remote` serves from an app-server of your own
  (`codex app-server --listen unix://PATH`) instead of Codex's shared one; a TUI
  joins it with `codex --remote unix://PATH`. `$CODEX_RC_REMOTE` sets the
  default. Put it in that app-server's environment and every command it runs
  has it, `!codex-rc` included.
- A session lasts as long as its bridge. However the bridge stops (`--stop`,
  Ctrl-C, a signal, `/exit`), the session is archived in Claude, not left
  listed as disconnected. Serving the thread again reopens that session, with
  its transcript and its name.
- Archiving the session in Claude stops the bridge.
- From a shell its first line is `thread <thread-id>  (<directory>)`, printed
  before claude.ai is asked, for a script that wraps it. The line comes again
  when `/clear` moves the session to a new thread. When `/exit` is typed in
  Claude the last line is `exit     typed in the app`, so a script that runs
  Codex beside the bridge can end that too. The exit status is 0 either way,
  as for any stop that was asked for, and 1 after a failure.
- In a side conversation, `!codex-rc` serves the thread it came from. A temporary
  one can't tell which that is, and says to type it in the main thread.

### Files from Codex

```sh
codex mcp add codex-rc -- codex-rc --mcp   # once
```

That gives Codex a `send_file` tool, in the sessions started from then on. Ask
to see a file ("show me the plot") and it arrives in the chat as a card to
open or download. Claude Code's own sessions send files the same way.

- The server's name has to be `codex-rc`: the bridge knows the tool by it.
- Codex runs the tool without asking, in every mode, as it reads a file
  without asking.
- A file is uploaded to your Claude account's file store, up to 30 MiB. PNG,
  JPEG, GIF and WebP show as pictures, anything else (an SVG too) as a file.
- In Claude on the web a picture opens from that upload. Any other file opens
  from this machine, so one outside the thread's directory can be downloaded
  but not opened there.
- In a session that is not on Remote Control the tool sends nothing and says so.

### In Claude

Typed in the chat box:

| Command | Action |
| --- | --- |
| `/clear` | Start a new thread in the same session, with the same directory, model, speed and mode. The old thread is kept. Also `/new` |
| `/exit` | Stop the running turn, take the thread off Remote Control and end the session. Also `/quit` |
| `/model <id>` | Change the Codex model |
| `/effort [level]` | Show or change reasoning effort |
| `/fast [on\|off]` | Turn Codex's Fast mode on or off: faster answers that use more of the plan |
| `/compact` | Compact the thread's context |
| `/review [instructions]` | Review the uncommitted changes, or what you describe |
| `/btw <question>` | Ask a side question without adding to the thread |
| `/ps` | List the commands Codex left running in background terminals |
| `/stop` | Stop those background terminals |
| `/codex` | Show model, sandbox, context, Codex usage limits and thread id |
| `/sandbox` | Show the sandbox and approval settings |

`/plan`, `/permissions` and `/rename` are Claude's own and work as they do on a
Claude session. A terminal open on the thread stays where it is: after `/clear`
it is still on the old thread, and after `/exit` it is still running.

The mode menu:

| Claude mode | Codex behavior |
| --- | --- |
| Manual | Read-only. Asks before writing. |
| Accept edits | Can edit the workspace. Asks before working outside it. |
| Auto | Same workspace access. The Codex reviewer answers approval requests. |
| Plan | Plans changes without editing files. |

Approval cards offer **Deny** and **Allow once**. A command's card adds
**Always allow**, for that exact command while the thread is on Remote Control.

## Limitations

- Unofficial. Uses Anthropic's private Remote Control protocol and the
  experimental Codex app-server API. Tested with Codex 0.172.0 and
  claude.ai/code on 2026-11-25.
- A Codex started with `-c`, `--enable`, `--disable` or `--search` can't be
  joined ("already has an active writer").
- The model picker lists Claude models only and reads "Unsupported model".
  Use `/model`.
- **Stop** ends the turn, but a shell command already running can carry on.
  `/stop` ends the ones Codex put in background terminals.
- Claude's `/skills` and `/mcp` open Claude's own settings, not Codex's.
- A picture Codex looks at shows in the chat if it is a PNG, JPEG, GIF or WebP
  of up to 5 MiB. Codex reports only where it is, so a turn from before the
  session shows the file as it is now.
- **Changes** needs a checkout of a GitHub repository.
- MCP forms with text fields have to be answered in the Codex terminal.
- No rewind, file undo, forks, or adding MCP servers from Claude.

## Development

```sh
git clone https://github.com/ThatCrispyToast/codex-remote-control && cd codex-remote-control
uv run --extra test pytest -q   # offline, a couple of seconds
uv run codex-rc --help          # the working tree's command
```

### Layout

| Path | Contents |
| --- | --- |
| `codex_remote_control/cli.py` | Command line; finds or creates a thread's session |
| `codex_remote_control/appserver.py` | Client for Codex's shared app-server daemon |
| `codex_remote_control/bridge.py` | Event loop between the thread and the session |
| `codex_remote_control/translate.py` | Codex items, approvals and settings in Claude Code's terms |
| `codex_remote_control/workspace.py` | Changes and Files panels, from the thread's directory |
| `codex_remote_control/mcp.py` | The `send_file` tool, as the MCP server Codex runs |
| `codex_remote_control/background.py` | Background bridges: lock records, logs, attached files |
| `tests/` | Offline suite |

The Claude side is a Remote Control worker from
[claude-rc-api](https://github.com/ThatCrispyToast/claude-rc-api), pinned by
commit. Bridge state lives in `$XDG_STATE_HOME/codex-remote-control/`
(default `~/.local/state/codex-remote-control/`).

Protocol notes and testing against the real services @ [AGENTS.md](AGENTS.md)

## License

[MITNC-1.0](LICENSE) (MIT + NO CLAUDE). Not affiliated with OpenAI or Anthropic.
