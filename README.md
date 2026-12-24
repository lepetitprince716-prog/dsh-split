# dsh-split

Show up to 8 conversations side by side in
[DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness). Drag a session from the sidebar
onto a pane edge to open it there, and drag a divider to resize.

Checked on the web client 0.2.1-rc.1 and the desktop app 0.2.1-rc.2.

[dshrefine](https://github.com/lepetitprince716-prog/dshrefine) has split view plus rewind, which
continues a conversation from an earlier message. Install one of the two split views, not both: they
save their layout under the same key.

## Install

Requires Bun 1.4. Build first: the plugin is loaded from `dist/`.

```sh
bun install
bun run build
```

Web client: link this directory into a profile, then restart `dsh web`. A linked profile picks up
later rebuilds after a page reload.

```sh
dsh plugin --profile web add link:/path/to/dsh-split
```

Desktop app: open the plugin manager, choose "Add plugin", then "Install a third-party plugin", and
enter `link:/path/to/dsh-split`; restart the app when it reports the install.

## Dragging

| Drag | Drop on a pane edge | Drop on a pane centre | Drop on the conversation (no split) |
| --- | --- | --- | --- |
| Session row in the left sidebar | open it in a new pane on that side | open it in that pane | edge: split with it on that side; centre: open it |
| "New session" button in the left sidebar | new conversation on that side | new conversation in that pane | edge: split with a new conversation; centre: open one |
| A pane's `+` button | new conversation on that side | new conversation in that pane | - |
| A pane header (grip) | move the pane to that side | swap the two panes | - |
| "Split view" button in the conversation header | empty pane on that side (any point picks the nearest edge) | - | split with an empty pane |

A session already shown in a pane moves or swaps that pane instead of opening twice. New
conversations start in the workspace of the pane they are placed beside. A preview shows the
target area and what the drop will do before release. At 8 panes, edge drops fall back to the
centre and `+` is disabled. You can still drop text and files into a composer.

## Other entry points

- Session row menu in the left sidebar: "Open in split view".
- Conversation header: "Split view" opens a picker pane on the right.
- Pane header: `+` new conversation beside (right while the panes fit, else below), split right,
  split down, maximize / restore, toggle right sidebar (active pane), close. Double-click the
  grip to maximize.
- Shortcuts (web, registered only when the binding is free): `Mod+Alt+\` split right,
  `Mod+Alt+-` split down, `Mod+Alt+N` new conversation beside, `Mod+Alt+Enter` maximize /
  restore, `Mod+Alt+W` close pane, `Mod+Alt+]` / `Mod+Alt+[` next / previous pane.
- Dividers: drag, or focus and use the arrow keys along the split axis, `Home` and `End`;
  `Enter` or a double-click evens out the run.

## Panes

- The left and right sidebars follow the active pane. Opening a session from the left sidebar
  focuses the pane that already shows it, or replaces the active pane.
- The active pane keeps the keyboard. Tab into a pane activates it.
- Closing the focused pane returns focus to the previously focused one. Closing the second-to-last
  pane leaves split mode.
- Panes keep at least 280 x 200 px. When a new or moved pane would leave one smaller, the dividers
  move just far enough to make room. When the window is too small for all of them, one pane is shown
  at a time behind a strip of pills; the strip offers "Even out to show all" whenever that would fit
  again.
- The layout is saved in the browser (`localStorage` key `dsh-split.layout`). Panes whose session is
  gone are dropped.

## Development

```sh
bun run typecheck
bun run test
bun run lint
python3 tools/privacy_scan.py --tracked   # secrets and personal data; CI runs it too
```

## Credits

Parts of the layout code and of the UI kit in `packages/rail-ui` are adapted from other projects.
See [`NOTICE`](NOTICE) and [`PROVENANCE.md`](PROVENANCE.md).

## License

MIT, see [`LICENSE`](LICENSE). Third-party notices are in [`NOTICE`](NOTICE).
