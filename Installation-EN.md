# Installation

> 🇬🇧 English · 🇩🇪 [Deutsch](Installation) (primary)

## Step 1 — Install Claude Code

XED /TUI is a session browser for Claude Code. It reads the session files
that Claude Code creates in `~/.claude/projects/`. Claude Code must be
installed and started at least once.

**Linux / macOS:**
```bash
curl -fsSL https://claude.ai/install.sh | bash
```

**Windows — recommended: WSL:**
```powershell
wsl --install            # if WSL not yet set up
# then inside WSL:
curl -fsSL https://claude.ai/install.sh | bash
```

**Windows — alternative: native (winget):**
```powershell
winget install Anthropic.ClaudeCode
```

Start Claude Code once to create the session directory:
```bash
claude
```

→ Full Claude Code docs: [code.claude.com](https://code.claude.com)

---

## Step 2 — Install XED /TUI

**Recommended — one-command installer:**
```bash
curl -fsSL https://tui.xed.dev/install.sh | bash
```

Installs `xed-tui` into `~/.local/bin/` — right next to `claude`.

**Alternative methods:**
```bash
pipx install xed-tui                      # if you use pipx
uv tool install xed-tui                   # if you use uv
brew install xed-dev/xed/xed-tui          # macOS / Linux (Homebrew)
pip install --user xed-tui                # plain pip
```

**Windows users:** Run the install command inside WSL or Git Bash.

---

## Step 3 — Start

```bash
xed-tui
```

---

## Restore last state

```bash
xed-tui --continue
```

State (active project, session, focus) is saved automatically on quit and hot-reload (`Ctrl+R`).

---

## Requirements

| | Minimum |
|---|---|
| Python | 3.11+ |
| OS | Linux, macOS, Windows (WSL) |
| Claude Code | any version |

---

← [[Home-EN]] · → [[Usage-EN]]
