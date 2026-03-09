# XED /TUI

> 🇬🇧 English · 🇩🇪 [Deutsch](Home) (primary)

Terminal browser for Claude Code sessions — 4-panel curses TUI, pure Python stdlib, no dependencies.

```
┌─ Projects ──┬─ Sessions ───────┬─ Reader ─────────┬─ Notes ────┐
│ fb-data   3 │ #1  Mon  My ...   │ ▶ YOU             │ [notes]    │
│ github.io 1 │ #2  Fri  Bug ...  │ question here     │            │
└─────────────┴──────────────────┴──────────────────┴────────────┘
 [?]Help  [/]Find  [#]Tag  [T]Title  [A]Agent  [^E]Settings
```

---

## Pages

| Page | Content |
|------|---------|
| [[Installation-EN]] | Install Claude Code + XED /TUI in 3 steps |
| [[Usage-EN]] | Panels, navigation, all keybindings |
| [[Keybindings-EN]] | Quick reference table |
| [[Settings-EN]] | Configure editor and default app (`Ctrl+E`) |
| [[Contributing-EN]] | How to contribute |

---

## At a glance

- **Session browser** for `~/.claude/projects/` — reads Claude Code `.jsonl` files
- **Markdown rendering** — h1/h2/h3, bold, italic, code, tables, blockquotes
- **No network** — fully local, no API key required
- **Multi-language help** — DE / EN / FR / JA / ES (`?` → `←→`)
- **Persistent state** — `--continue` restores last position

## Quick install

```bash
curl -fsSL https://tui.xed.dev/install.sh | bash
xed-tui
```

→ Full guide: [[Installation-EN]]

---

*XED /TUI is part of [Collective Context](https://collective-context.org) · [PyPI](https://pypi.org/project/xed-tui/) · [GitHub](https://github.com/XED-dev/TUI)*
