# Einstellungen

> 🇩🇪 Deutsch · 🇬🇧 [English](Settings-EN)

`Ctrl+E` öffnet das Einstellungen-Overlay direkt in der TUI.

```
┌─ Einstellungen ────────────────────────────────────┐
│                                                    │
│  [E] Editor   ←  auto               →             │
│                                                    │
│  [O] App      ←  auto               →             │
│                                                    │
│  ↑↓ wechseln · ←→ Preset · Enter=Pfad · q Ok     │
└────────────────────────────────────────────────────┘
```

## Editor (`[E]`-Taste)

Welcher Editor beim Drücken von `e` (Notiz bearbeiten) geöffnet wird.

| Wert | Verhalten |
|------|-----------|
| `auto` | `$EDITOR` → `msedit` → `nano` (automatische Erkennung) |
| `msedit` | Microsoft Edit (Windows / WSL) |
| `nano` | GNU nano |
| *eigener Pfad* | z. B. `/usr/bin/vim` oder `code` |

**Bedienung im Overlay:**
- `←` `→` — zwischen Presets blättern (`auto` → `msedit` → `nano` → `auto`)
- `Enter` — eigenen Befehl/Pfad eingeben

## Standard-App (`[O]`-Taste)

Welche App beim Drücken von `o` (Datei öffnen) verwendet wird.

| Wert | Verhalten |
|------|-----------|
| `auto` | `xdg-open` (Linux) / `open` (macOS) |
| `typora` | Typora Markdown-Editor |
| *eigener Befehl* | z. B. `zed`, `obsidian`, `code` |

## Persistenz

Einstellungen werden automatisch in `~/.local/share/xed-tui/continue.json` gespeichert
und bleiben über Sessions und Hot-Reloads (`Ctrl+R`) erhalten.

---

← [[Tastenkürzel]] · → [[Mitmachen]]
