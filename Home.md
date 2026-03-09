# XED /TUI

> **Sprache:** 🇩🇪 Deutsch (primär) · 🇬🇧 [English](Home-EN)

Terminal-Browser für Claude Code Sessions — 4-Panel curses TUI, nur Python stdlib, keine Abhängigkeiten.

```
`┌─ Projekte ──┬─ Sessions ───────┬─ Reader ─────────┬─ Notizen ──┐`
`│ fb-data   3 │ #1  Mo  Mein ...  │ ▶ YOU            │ [Notizen]  │`
`│ github.io 1 │ #2  Fr  Bug  ...  │ Frage hier        │            │`
`└────────────┴─────────────────┴──────────────────┴───────────┘`
 [?]Hilfe  [/]Suche  [#]Tag  [T]Titel  [A]Agent  [^E]Einstellungen
```

---

## Schnellnavigation

| Seite | Inhalt |
|-------|--------|
| [[Installation]] | Claude Code + XED /TUI in 3 Schritten installieren |
| [[Bedienung]] | Panels, Navigation, alle Tastenkürzel |
| [[Tastenkürzel]] | Kompakte Referenztabelle |
| [[Einstellungen]] | Editor und Standard-App konfigurieren (`Ctrl+E`) |
| [[Mitmachen]] | Beitragen, Issues, Pull Requests |

---

## Auf einen Blick

- **Session-Browser** für `~/.claude/projects/` — liest Claude Code `.jsonl`-Dateien
- **Markdown-Rendering** — h1/h2/h3, bold, italic, code, Tabellen, Blockquotes
- **Kein Netzwerk** — läuft vollständig lokal, kein API-Key nötig
- **Mehrsprachige Hilfe** — DE / EN / FR / JA / ES (`?` → `←→`)
- **Persistenter Stand** — `--continue` stellt letzten Zustand wieder her

## Installation (Kurzfassung)

```bash
curl -fsSL https://tui.xed.dev/install.sh | bash
xed-tui
```

→ Details: [[Installation]]

---

*XED /TUI ist Teil von [Collective Context](https://collective-context.org) · [PyPI](https://pypi.org/project/xed-tui/) · [GitHub](https://github.com/XED-dev/TUI)*
