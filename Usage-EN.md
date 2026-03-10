# Usage

> 🇬🇧 English · 🇩🇪 [Deutsch](Bedienung) (primary)

## The 4 panels

<!--
  Screenshot placeholder:
  ![4-Panel layout](https://raw.githubusercontent.com/XED-dev/TUI/main/docs/images/panels-4.png)
-->

<table>
<tr>
<th width="18%">Projects</th>
<th width="28%">Sessions</th>
<th width="36%">Reader</th>
<th width="18%">Notes</th>
</tr>
<tr>
<td>fb-data 3<br>github 1</td>
<td>#1 Mon My&nbsp;...<br>#2 Fri Bug&nbsp;...</td>
<td>▶ YOU<br>question here</td>
<td><em>Your notes</em></td>
</tr>
</table>

| Panel | Content |
|-------|---------|
| **Projects** | All Claude Code projects from `~/.claude/projects/` |
| **Sessions** | Sessions of the active project (newest first) |
| **Reader** | Full text of the active session rendered as Markdown |
| **Notes** | Your own notes for the active session |

## Navigation

| Key | Action |
|-----|--------|
| `Tab` | Next panel |
| `←` `→` | Previous / next panel |
| `↑` `↓` / `j` `k` | One line up / down |
| `J` `K` | 5 lines up / down |
| `Home` / `g` | First line |
| `End` / `G` | Last line |
| `PgUp` `PgDn` | Page scroll |

## Session actions

| Key | Action |
|-----|--------|
| `Enter` | Open session in reader |
| `a` | Resume session in Claude Code (`--resume`) |
| `r` | Copy `/resume <uuid>` to clipboard |
| `e` | Edit notes in `$EDITOR` |
| `o` | Open session file with default app |
| `t` / `T` | Rename session |
| `d` / `D` | Delete session (with confirmation) |
| `#` | Edit tags |

## Search

| Key | Action |
|-----|--------|
| `/` | Start search (live filter across all sessions) |
| `/#tag` | Filter by tag |
| `Esc` | Exit search |

## System

| Key | Action |
|-----|--------|
| `?` / `H` | Help overlay (DE / EN / FR / JA / ES) |
| `Ctrl+E` | [[Settings-EN]] (editor, default app) |
| `Ctrl+R` | Hot-reload (state preserved) |
| `q` / `Q` | Quit |

---

← [[Installation-EN]] · → [[Keybindings-EN]]
