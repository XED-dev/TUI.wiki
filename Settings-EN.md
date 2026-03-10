# Settings

> 🇬🇧 English · 🇩🇪 [Deutsch](Einstellungen) (primary)

`Ctrl+E` opens the settings overlay inside the TUI.

```
┌─ Einstellungen ────────────────────────────────────┐
│
│  [E] Editor   ←  auto               →
│
│  [O] App      ←  auto               →
│
│  ↑↓ wechseln · ←→ Preset · Enter=Pfad · q Ok
└───────────────────────────────────────────────────┘
```

`┌─ Settings ─────────────────────────────────────────┐`
`│`
`│  [E] Editor   ←  auto               →`
`│`
`│  [O] App      ←  auto               →`
`│`
`│  ↑↓ change · ←→ Preset · Enter=Pfad · q Ok`
`└───────────────────────────────────────────────────┘`
┌─ Einstellungen ────────────────────────────────────┐
│
│  [E] Editor   ←  auto               →
│
│  [O] App      ←  auto               →
│
│  ↑↓ wechseln · ←→ Preset · Enter=Pfad · q Ok
└───────────────────────────────────────────────────┘

## Editor (`e` key)

Which editor opens when you press `e` (edit notes).

| Value | Behavior |
|-------|----------|
| `auto` | `$EDITOR` → `msedit` → `nano` (auto-detect) |
| `msedit` | Microsoft Edit (Windows / WSL) |
| `nano` | GNU nano |
| *custom path* | e.g. `/usr/bin/vim` or `code` |

In the overlay: `←` `→` to cycle presets, `Enter` to type a custom command.

## Default app (`o` key)

Which app opens when you press `o` (open file).

| Value | Behavior |
|-------|----------|
| `auto` | `xdg-open` (Linux) / `open` (macOS) |
| `typora` | Typora Markdown editor |
| *custom command* | e.g. `zed`, `obsidian`, `code` |

## Persistence

Settings are saved to `~/.local/share/xed-tui/continue.json` and persist across sessions and hot-reloads (`Ctrl+R`).

---

← [[Keybindings-EN]] · → [[Contributing-EN]]
