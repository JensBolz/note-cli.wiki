# Projektaufbau – note-cli

## Übersicht

`note-cli` ist ein kleines Kommandozeilenprogramm zur Verwaltung von persönlichen Notizen.

Das Programm ermöglicht das Hinzufügen, Auflisten und Löschen von Notizen.

## Speicherstruktur

Jede Notiz wird als einfache Textdatei im Verzeichnis `.notes/db/` gespeichert.

Der Dateiname entspricht dem SHA-Hash des Inhalts. Es werden weder Titel noch Dateiendungen verwendet.

Beispiel:

```text
.notes/
└── db/
    ├── a1b2c3...
    ├── d4e5f6...
    └── 123abc...
```

## Verfügbare Commands

### note add <text>

Speichert eine neue Notiz. Der Hash des Inhalts wird als Dateiname verwendet.

### note list

Zeigt alle gespeicherten Notizen mit ihrem jeweiligen Hash an.

### note delete <hash>

Löscht die Notiz mit dem angegebenen Hash.

## Projektstruktur

- `src/` – Programmcode
- `.notes/db/` – gespeicherte Notizen
- `README.md` – Projektbeschreibung
- `LICENSE` – Lizenzinformationen
- `.gitignore` – Git-Ausschlüsse

## Git-Branches

- `main` – Hauptentwicklung des Projekts
- `feature/delete` – Implementierung der Löschfunktion
- `gh-pages` – Statische Projekt-Landingpage

## Ziel

Das Projekt demonstriert die Verwaltung eines Softwareprojekts mit Git und GitHub. Dazu gehören Branches, Issues, Pull Requests, Projektplanung, Dokumentation und Automatisierung.