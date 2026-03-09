# Bedienung

> 🇩🇪 Deutsch · 🇬🇧 [English](Usage-EN)

## Die 4 Panels

```
┌─ Projekte ──┬─ Sessions ───────┬─ Reader ─────────┬─ Notizen ──┐
│             │                  │                  │            │
│  [1]        │  [2]             │  [3]             │  [4]       │
│             │                  │                  │            │
└─────────────┴──────────────────┴──────────────────┴────────────┘
```

| Panel | Inhalt |
|-------|--------|
| **[1] Projekte** | Alle Claude Code Projekte aus `~/.claude/projects/` |
| **[2] Sessions** | Sessions des aktiven Projekts (neueste zuerst) |
| **[3] Reader** | Volltext der aktiven Session als Markdown |
| **[4] Notizen** | Eigene Notizen zur aktiven Session |

---

## Navigation

### Zwischen Panels wechseln
| Taste | Aktion |
|-------|--------|
| `Tab` | Nächstes Panel |
| `←` `→` | Vorheriges / Nächstes Panel |

### Innerhalb eines Panels
| Taste | Aktion |
|-------|--------|
| `↑` `↓` / `j` `k` | Eine Zeile hoch / runter |
| `J` `K` | 5 Zeilen hoch / runter |
| `Home` / `g` | Erste Zeile |
| `End` / `G` | Letzte Zeile |
| `PgUp` `PgDn` | Seitenweise scrollen |

---

## Session-Aktionen

| Taste | Aktion |
|-------|--------|
| `Enter` | Session im Reader öffnen |
| `a` | Session in Claude Code fortsetzen (`--resume`) |
| `r` | `/resume <uuid>` in Zwischenablage kopieren |
| `e` | Notiz im `$EDITOR` bearbeiten |
| `o` | Session-Datei mit Standard-App öffnen |
| `t` / `T` | Session umbenennen |
| `d` / `D` | Session löschen (mit Bestätigung) |
| `#` | Tags setzen / bearbeiten |

---

## Suche

| Taste | Aktion |
|-------|--------|
| `/` | Suche starten (Live-Filter über alle Sessions) |
| `/#tag` | Nach Tag filtern |
| `Esc` | Suche beenden |

---

## System

| Taste | Aktion |
|-------|--------|
| `?` oder `H` | Hilfe-Overlay (DE / EN / FR / JA / ES) |
| `Ctrl+E` | [[Einstellungen]]-Overlay (Editor, Standard-App) |
| `Ctrl+R` | Hot-Reload (Stand bleibt erhalten) |
| `q` oder `Q` | Beenden |

---

## Hilfe-Overlay

Das integrierte Hilfe-Overlay (`?`) ist in 5 Sprachen verfügbar:

- `←` `→` oder `1`–`5` — Sprache wechseln (DE / EN / FR / JA / ES)
- `q` oder `Esc` — schließen

Die gewählte Sprache wird in `continue.json` gespeichert.

---

## Tags

Sessions können mit beliebig vielen Tags versehen werden:

1. `#` drücken → Tag eingeben → `Enter`
2. Im Such-Modus: `/#bugfix` filtert alle Sessions mit Tag `bugfix`

Tags werden in `~/.local/share/xed-tui/memory/tags.json` gespeichert.

---

← [[Installation]] · → [[Tastenkürzel]]
