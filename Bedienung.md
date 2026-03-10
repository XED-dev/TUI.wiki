# Bedienung

> 🇩🇪 Deutsch · 🇬🇧 [English](Usage-EN)

## Die 4 Panels

<!--
  Screenshot-Platzhalter:
  ![4-Panel-Layout](https://raw.githubusercontent.com/XED-dev/TUI/main/docs/images/panels-4.png)
-->

<table>
<tr>
<th width="18%">Projekte</th>
<th width="28%">Sessions</th>
<th width="36%">Reader</th>
<th width="18%">Notizen</th>
</tr>
<tr>
<td>fb-data 3<br>github 1</td>
<td>#1 Mo Mein&nbsp;...<br>#2 Fr Bug&nbsp;...</td>
<td>▶ YOU<br>Frage hier</td>
<td><em>Eigene Notizen</em></td>
</tr>
</table>

| Panel | Inhalt |
|-------|--------|
| **Projekte** | Alle Claude Code Projekte aus `~/.claude/projects/` |
| **Sessions** | Sessions des aktiven Projekts (neueste zuerst) |
| **Reader** | Volltext der aktiven Session als Markdown |
| **Notizen** | Eigene Notizen zur aktiven Session |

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

<!--
  Screenshot-Platzhalter:
  ![Resume-Funktion](https://raw.githubusercontent.com/XED-dev/TUI/main/docs/images/resume-agent.png)
-->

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

<!--
  Screenshot-Platzhalter:
  ![Such-Modus](https://raw.githubusercontent.com/XED-dev/TUI/main/docs/images/search-filter.png)
-->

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
| `Ctrl+E` | [Einstellungen](Einstellungen)-Overlay (Editor, Standard-App) |
| `Ctrl+R` | Hot-Reload (Stand bleibt erhalten) |
| `q` oder `Q` | Beenden |

---

## Hilfe-Overlay

<!--
  Screenshot-Platzhalter:
  ![Hilfe-Overlay](https://raw.githubusercontent.com/XED-dev/TUI/main/docs/images/help-overlay.png)
-->

Das integrierte Hilfe-Overlay (`?`) ist in 5 Sprachen verfügbar:

- `←` `→` oder `1`–`5` — Sprache wechseln (DE / EN / FR / JA / ES)
- `q` oder `Esc` — schließen

---

## Tags

Sessions können mit beliebig vielen Tags versehen werden:

1. `#` drücken → Tag eingeben → `Enter`
2. Im Such-Modus: `/#bugfix` filtert alle Sessions mit Tag `bugfix`

Tags werden in `~/.local/share/xed-tui/memory/tags.json` gespeichert.

---

← [Home](Home) · → [Tastenkürzel](Tastenkürzel)
