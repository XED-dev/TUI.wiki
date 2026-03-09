# Mitmachen

> 🇩🇪 Deutsch · 🇬🇧 [English](Contributing-EN)

Beiträge sind willkommen — auf Deutsch oder Englisch.

## Schnellstart

```bash
git clone https://github.com/XED-dev/TUI.git
cd TUI
pip install -e .
xed-tui
```

## Wo melde ich was?

| | Wo |
|---|---|
| Bug gefunden | [Issue öffnen](https://github.com/XED-dev/TUI/issues/new) |
| Idee / Feature-Wunsch | [Discussion: Ideen](https://github.com/XED-dev/TUI/discussions/categories/ideas) |
| Frage zur Bedienung | [Discussion: Fragen & Antworten](https://github.com/XED-dev/TUI/discussions/categories/q-a) |
| Code-Beitrag | Pull Request gegen `main` |

## Sprach-Strategie

- **Issues & Discussions:** Deutsch bevorzugt, Englisch willkommen
- **Code & Kommentare:** Englisch
- **Commit-Messages:** Englisch (Konvention: `feat:`, `fix:`, `docs:`, `chore:`)
- **Dokumentation:** Deutsch primär, englische Version in `docs/` (ohne `de/`-Präfix)

## Commit-Format

```
feat(scope): kurze Beschreibung
fix(scope): kurze Beschreibung
docs: kurze Beschreibung
chore: kurze Beschreibung
```

Beispiele:
```
feat(settings): add font-size preference
fix(reader): correct table column widths on resize
docs: update installation guide
```

## Pull Requests

1. Fork erstellen
2. Feature-Branch: `git checkout -b feat/mein-feature`
3. Änderungen committen
4. `ruff check src/` lokal ausführen (CI prüft das automatisch)
5. Pull Request öffnen — kurze Beschreibung auf DE oder EN

## Entwicklungshistorie

Die frühere Entwicklung (bis v1.018) ist im
[fb-data Repository](https://github.com/edikte/fb-data/commits/main/scripts/bin/XED-TUI/)
dokumentiert.

---

← [[Einstellungen]] · [[Home]]
