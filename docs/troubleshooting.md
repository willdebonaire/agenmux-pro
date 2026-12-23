# Troubleshooting

The sidebar daemon keeps its diagnostics in `$XDG_STATE_HOME/agenmux/daemon.log`
(`~/.local/state/agenmux/daemon.log` when the variable is unset). The file is
owner-only and starts over on every sidebar launch and past 256 KiB. The
generation before it is kept as `daemon.log.1`; anything older is removed, and
a daemon that wrote nothing removes the `.1` as well. Look there first when the sidebar
disappears or a configuration reload does nothing: every `agenmux: ...`
message the daemon would have printed is in it.

A daemon that exits without cleaning up leaves its sidebars frozen. In tmux,
the next status-line refresh or window switch notices the missing daemon and
removes them; toggle the sidebar to start a new one.

For detection bugs and timing questions, enable the trace. It is off by default
and only costs anything when enabled:

```tmux
set -g @agenmux-debug /tmp/agenmux-trace.log   # then reopen the sidebar
```

`AGENMUX_DEBUG=<file>` does the same for direct commands (`agenmux scan`) and
wins over the option when both are set. Rex has no `@agenmux-debug`; see
[Rex › Troubleshooting](rex.md#troubleshooting). Each line carries the writing
process, a UTC clock, and the number of the scan it belongs to:

```text
[4242] 12:34:56.789 s17 # scan 23ms reason=output captured=1 reused=3
[4242] 12:34:56.790 s17 # state %5 claude working->idle shown=working ticks=1
[4242] 12:34:56.802 s17 3ms capture-pane -b 'agenmux-4242' -t '%5' -> ok 0B ""
```

Per-scan lines record the trigger, duration, and how many screens were
captured versus reused; per-command lines record every tmux round trip (Rex
calls are not traced); `state` lines record each pane's detected state, what
the sidebar shows, and the
debounce tick that held a transition back. Release builds never write captured
screen text to the trace. Debug builds (`make dev-use`) add `detect` lines with the
pane title and the last two screen lines, which is what tuning an
`agents/*.conf` rule needs. Review and sanitize either file before attaching it
to an issue: paths, session names, and titles come from your own panes.

## Auto-update

The version picker (`U`) shows whether auto-update is on (its first row toggles
it) and what it is doing: a prepared release (`v0.7.1 ready · next start`), why
it skips this install, or the last failure.

- **Ready but never applied:** a release switches only when no agenmux view
  from this install is running in any tmux server or Rex. An open tmux
  sidebar view restarts itself for it, but an open popup, a view on another
  tmux server, or a view in Rex keeps the old release running. Close every
  sidebar and popup (including on other tmux servers and in Rex), then open
  one.
- **Run a check now:** `target/release/agenmux internal auto-update` from the
  install directory (the daily throttle still applies; it prints the outcome).
- **A release failed to start:** the previous release was restored and kept.
  That release is not retried until a newer one appears; turning auto-update
  off and on (in the picker or settings) retries it.
- **Start over:** with agenmux closed, delete
  `<install parent>/.agenmux-state/<install dir name>/` (by default
  `~/.local/share/.agenmux-state/agenmux/`). An interrupted switch is
  recovered from that directory on the next start, so delete it only after a
  start has opened normally.

## Known limits

- **`setup failed: tmux: invalid option: window-resized[42]`:** the tmux server
  is older than 3.7. Setup installs hook slots by array index, which tmux 3.2a
  and below reject. Upgrade tmux to 3.7 or newer (build from source with
  `libevent-dev`, `libncurses-dev`, and `bison`), then reload the config. Note
  the *running server* must be restarted on the new binary for its hooks to
  work, not just the client.
- **No engine on a fork/untagged checkout:** `install-bin.sh` downloads a
  verified release only when the checkout is exactly at its `Cargo.toml` tag
  (`source_is_release=1`). A fork branch that is behind/ahead of the tag (or has
  no tags) instead requires `cargo build --release`. To use the released engine
  without a Rust toolchain, fetch it with
  `bash scripts/install-bin.sh fetch v0.9.3 /tmp/pkg` (using the version from
  `scripts/version.sh tag`), copy `target/release/agenmux` over the checkout's
  `target/release/agenmux`, and write the tag plus current `git rev-parse HEAD`
  into `target/release/.agenmux-version` so `engine_current` accepts it.
- After a tmux server restart through a session-restore tool, restored sidebar
  panes may return as idle shells. Press `prefix+|` to remove them and reopen
  the sidebar. The original per-window layout cannot be recovered.
- State is inferred from what's on screen; transient redraws can flicker
  (the sidebar debounces transitions to idle by one tick).
- Pane titles are only used when the agent's OSC title escapes reach the
  multiplexer.
- Desktop notifications are local to the multiplexer host; headless and remote
  hosts without a desktop notification service silently skip delivery.
- Rex support is in beta and macOS only. Rex reports no terminal output, so a
  screen that changes without its title waits for the periodic scan; see
  [Rex](rex.md) for the other differences.
- No Windows support.
