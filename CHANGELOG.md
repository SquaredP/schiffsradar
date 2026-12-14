# Changelog

Technische Änderungen am Schiffsradar, nach [Keep a Changelog](https://keepachangelog.com/de/1.1.0/) und [Semantic Versioning](https://semver.org/lang/de/).
Für Nutzer formulierte Neuerungen stehen in [RELEASE_NOTES.md](RELEASE_NOTES.md); die App zeigt sie unter „Was ist neu“. Ältere Änderungen vor 1.0.0 stehen nur dort.

## [Unreleased]

## [1.0.0] - 2026-12-14

### Geändert
- Workflows getrennt: `data.yml` sammelt AIS-Daten in den Branch `data`, `app.yml` baut und veröffentlicht nur die Seite, `release.yml` legt bei Tags `v*` einen GitHub-Release an (vorher ein gemeinsamer Workflow `ais.yml`)
- Seite liest `ships.json` von `raw.githubusercontent.com/SquaredP/schiffsradar/data/` statt aus `data/ships.json` der Pages-Seite. Das [Ruderradar](https://github.com/SquaredP/ruderradar) nutzt dieselbe Datei
- Sammler liest den letzten Stand aus dem Branch `data` (`PREVIOUS_FILE`) statt von der Pages-Adresse
- „Was ist neu“ liest `RELEASE_NOTES.md` (vorher `CHANGELOG.md`)

### Hinzugefügt
- Versionskennung `<meta name="app-version">` in `index.html`
