# Installation

> 🇩🇪 Deutsch · 🇬🇧 [English](Installation-EN)

## Schritt 1 — Claude Code installieren

XED /TUI ist ein Session-Browser für Claude Code. Es liest die Session-Dateien,
die Claude Code in `~/.claude/projects/` ablegt. Claude Code muss installiert
und mindestens einmal gestartet worden sein.

**Linux / macOS:**
```bash
curl -fsSL https://claude.ai/install.sh | bash
```

**Windows — empfohlen: WSL:**
```powershell
wsl --install            # falls WSL noch nicht eingerichtet
# dann innerhalb WSL:
curl -fsSL https://claude.ai/install.sh | bash
```

**Windows — Alternative: nativ (winget):**
```powershell
winget install Anthropic.ClaudeCode
```

Dann Claude Code einmal starten, damit das Session-Verzeichnis angelegt wird:
```bash
claude
```

→ Claude Code Dokumentation: [code.claude.com](https://code.claude.com)

---

## Schritt 2 — XED /TUI installieren

**Empfohlen — Ein-Befehl-Installer:**
```bash
curl -fsSL https://tui.xed.dev/install.sh | bash
```

Installiert `xed-tui` nach `~/.local/bin/` — direkt neben `claude`.

**Alternative Methoden:**
```bash
pipx install xed-tui                    # wenn du pipx verwendest
uv tool install xed-tui                 # wenn du uv verwendest
brew install xed-dev/xed/xed-tui        # macOS / Linux (Homebrew)
pip install --user xed-tui             # einfaches pip
```

**Windows-User:** Den Install-Befehl innerhalb von WSL oder Git Bash ausführen —
demselben Terminal, in dem Claude Code läuft.

---

## Schritt 3 — Starten

```bash
xed-tui
```

Beim ersten Start ohne Claude Code Sessions zeigt XED /TUI leere Panels.
Starte Claude Code einmal (`claude`), dann ist die erste Session sichtbar.

---

## Letzten Stand wiederherstellen

```bash
xed-tui --continue
```

Der Stand (aktives Projekt, Session, Fokus) wird automatisch beim Beenden
und Hot-Reload (`Ctrl+R`) gespeichert.

---

## Voraussetzungen

| | Minimum |
|---|---|
| Python | 3.11+ |
| Betriebssystem | Linux, macOS, Windows (WSL) |
| Claude Code | beliebige Version |

---

## Troubleshooting

**`xed-tui: command not found` nach Installation**

`~/.local/bin/` ist nicht im PATH. Fix:
```bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```
Oder für zsh:
```bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

---

**Leere Panels beim Start**

Claude Code wurde noch nie gestartet. Lösung:
```bash
claude          # Claude Code einmal starten
# dann Ctrl+C beenden
xed-tui         # jetzt ist die erste Session sichtbar
```

---

**`ModuleNotFoundError: No module named '_curses'`**

Auf manchen minimalen Linux-Installationen (z.B. Docker) fehlt die curses-Bibliothek.
```bash
apt-get install libncurses5-dev    # Debian/Ubuntu
yum install ncurses-devel          # CentOS/RHEL
```

---

**Python-Version zu alt**

```bash
python3 --version    # muss 3.11+ sein
```

Auf Ubuntu 22.04 oder älter:
```bash
sudo add-apt-repository ppa:deadsnakes/ppa
sudo apt install python3.11
```

---

## Deinstallation

```bash
pipx uninstall xed-tui     # falls via pipx installiert
uv tool uninstall xed-tui  # falls via uv installiert
pip uninstall xed-tui      # falls via pip installiert
```

Konfiguration liegt in `~/.local/share/xed-tui/continue.json` — kann manuell gelöscht werden.

---

← [Home](Home) · → [Bedienung](Bedienung)
