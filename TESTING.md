# Testing

## Automated

```sh
tests/run.sh               # private tmux server, temp state
tests/sandbox-install.sh   # install.sh against a throwaway HOME + tmux server
shellcheck bin/* install.sh tests/*.sh surikat.tmux
```

Run them on Linux and on macOS (with `/bin/bash` 3.2) when you can. Neither
touches your real tmux server, `~/.tmux.conf`, `~/.claude/settings.json` or
state directory.

## Manual end-to-end checklist

Run this after a real install. `prefix` is your tmux prefix.

1. `./install.sh --dry-run && ./install.sh`. The backups exist, the status bar
   looks unchanged, and `prefix N` says "no Claude session is waiting".
2. Start a scratch session in a split (`cd "$(mktemp -d)" && claude`). It is
   ○ in `surikat --list`.
3. Ask for `ls`, then switch away: ◌, then ✓.
4. Ask it to `touch x.txt`: ●. `prefix N` jumps there and `prefix P` jumps
   back. Approve: ◌ → ✓. Deny: ● clears.
5. Interrupt with Esc and wait about 60s: ◐.
6. Two Claude panes in one window show both icons.
7. Have Claude ask a question: ◆; answering → ◌. With several sessions
   waiting, `prefix N` cycles and wraps, and `prefix P` retraces.
8. `prefix C`: sorted rows, preview, Enter, `ctrl-x`, Esc. `ctrl-f` puts a ★
   row first within its state, `ctrl-l` dims it and moves it last, `ctrl-o`
   flips the order shown in the header (fzf ≥ 0.40), and Down on the last
   row wraps to the top. `prefix T` shows icons and ★/↓; `prefix w` is
   unchanged. A sidelined session is skipped by `prefix N` and missing from
   `status-right`.
9. Glyphs are colored and line up in the status bar, `status-right`, the
   dashboard and `prefix T`. `set -g @surikat_style emoji` (and `nerd`, with a
   Nerd Font), then reload the config: all of them switch. A color override
   such as `set -g @surikat_color_perm 'fg=red,bold'` shows everywhere.
10. Cache warmth: let a session finish a turn (✓). Its `prefix C` row shows
    a dim `❄59m` (1 h TTL) or `❄4m` (5 m TTL). After
    `set -g @surikat_cache_warn 60` and a status refresh, the row is yellow
    and the status bar shows a yellow ❄ after the ✓. Once the TTL has
    passed: a blue `❄cold` and a blue ❄. A new prompt clears the ❄.
    `set -gu @surikat_cache_warn` afterwards. No ❄ at all: see the debug log
    in the README.
11. `/exit` removes the entry. After `kill-pane`, the entry is gone within
   about 5s.
12. Re-source the tmux config twice: no errors, no duplicates.
13. `./install.sh --uninstall`: icons, summary and bindings are gone, and
    `~/.tmux.conf` matches its backup.
14. TPM and plugin path, on a machine without the install.sh setup: add
    `set -g @plugin 'kaiaberg/tmux-surikat'`, `prefix I`, then
    `/plugin install surikat --marketplace kaiaberg/tmux-surikat` and a new
    Claude session. Steps 2–4 work, and `/hooks` lists surikat's hooks once.
    With `set -g @surikat_key_dashboard D` and a config reload, `prefix D`
    opens the dashboard and `prefix C` is customize-mode again.
