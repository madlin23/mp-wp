# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Projekt-Überblick

**mp-wp** ist ein WordPress-Projekt. Das Repository ist der Ausgangspunkt – der eigentliche WordPress-Code wird hier schrittweise eingepflegt.

## Entwicklungs-Branch

Neue Änderungen werden stets auf einem Feature-Branch entwickelt, nie direkt auf `main`.

## WordPress-Entwicklungskonventionen

### Dateistruktur (sobald WordPress eingecheckt ist)

WordPress-Projekte folgen typischerweise dieser Struktur:
- `wp-content/themes/` – Custom Themes
- `wp-content/plugins/` – Custom Plugins
- `wp-config.php` – Datenbank- und Umgebungskonfiguration (nicht ins Repository einchecken)

### Konfiguration

`wp-config.php` enthält Datenbankzugangsdaten und Umgebungsvariablen. Diese Datei sollte in `.gitignore` stehen. Stattdessen wird eine `wp-config-sample.php` oder `.env`-Datei im Repository gepflegt.

## Nächste Schritte

Da der WordPress-Code noch nicht im Repository vorhanden ist, sollte dieses CLAUDE.md nach dem Einchecken des Codes erweitert werden um:

- Lokale Entwicklungsumgebung (z. B. Lando, Local by Flywheel, Docker)
- Build-Befehle für Themes/Plugins (z. B. `npm run build`, `composer install`)
- Deployment-Prozess
- Verwendete Plugins und Themes mit ihrer Rolle im Projekt
