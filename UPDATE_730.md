# OST 1020 – Update 7.3

Basis: Repository 7.2. Nur Frontend geändert; keine Daten oder Worker-Konfiguration im Update-Paket.

- Startseite ohne Lernimpuls-Banner; aktuelle Beiträge und neue Veröffentlichungen bleiben.
- Lernbibliothek: sechs Kacheln, keine weiteren Lernkapitel oder doppelten Neuigkeiten im öffentlichen Überblick. Alte Kategorien bleiben per Suche, Direktlink und im Redaktionsmodus zugänglich.
- Wiederholungsfunktion und Wiederholt-Markierungen entfernt; bestehender lokaler Speicher wird nicht verändert.
- Literatur und Guidelines in einer gemeinsamen Liste mit kombinierten Kachelfiltern (Publikationstyp, Thema, optional Lernkapitel), Suche, Sortierung und Zurücksetzen. Alte Detail-Links funktionieren weiter. Typzuordnung anhand bestehender Publikationstypen, Themen anhand vorhandener Tags und Kapitelzuordnung.
- Keine Änderung am Word-ähnlichen Editor, den API-Endpunkten oder den medizinischen Inhalten. Bestehende Statuslogik unverändert.

## Installation
Repository sichern. Frontend-ZIP entpacken und alle enthaltenen Dateien im Hauptverzeichnis des bestehenden GitHub-Repositories ersetzen. Daten und Worker nicht überschreiben. Cache-Version 730. Kein Worker-Neudeployment für diese Änderungen vorgesehen.

## Prüfung
10 isolierte Chromium-Prüfungen erfolgreich (Start, Wissensübersicht, gemeinsamer Guideline-Filter, Themen/Suche, Altlinks, Wiederholungsbutton, Mobilbreite, PIN, Speichern und Anzeige neuer Literatur). Simulierte API mit Originaldaten; produktive Anmeldung und Speicherung bitte nach Deployment prüfen. Keine Live-Änderung vorgenommen.
