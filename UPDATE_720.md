# OST 1020 – Update 7.2

## Installation

1. Repository sichern.
2. Frontend-Update entpacken und die Dateien in das Hauptverzeichnis des bestehenden Repositorys hochladen; gleichnamige Dateien ersetzen.
3. GitHub Pages nach dem Deployment neu laden (gegebenenfalls Browser-Cache aktualisieren).
4. Bearbeitung freigeben und mit einem unkritischen Entwurf die produktive Speicherung prüfen.

Keine Datendateien oder Worker-Konfiguration durch das Frontend-Paket ersetzen. Es enthält auch die kumulativen Frontend-Dateien der Version 7.1. Die vollständige Repository-Version beruht dagegen auf den ursprünglich bereitgestellten Daten; sie ist nicht für das Überschreiben inzwischen aktualisierter Daten gedacht.

## Änderungen

- Eigenständige Wissensstartseite mit fünf ABCDE-Kacheln und Literatursammlung, responsive 3/2-Spalten.
- Zusätzliche Kategorien Reanimation, CRM und nicht zugeordnete Altinhalte.
- Eigene Kategorien im freigegebenen Bearbeitungsmodus über „Kategorie hinzufügen“ anlegen. Diese werden unter der reservierten ID `academy-category-settings` in der bestehenden Sammlung `knowledgeModules` abgelegt; keine neue Worker-Route erforderlich. Kategorien können Lernartikeln und Literatur zugeordnet werden. Bestehende explizite Zuordnungen bleiben erhalten; neue Kategorien können in dieser Version angelegt, aber nicht umbenannt oder gelöscht werden.
- Kapitelansicht mit einem Zurückpfeil, Inhaltsgruppen und Filtern. Artikel in voller Inhaltsbreite.
- Checklisten: ein Öffnen-/Download-Link pro Dokument (bei mehreren Dokumenten bleiben alle zugänglich).
- Reduzierte Übersichten ohne dekorative Über-/Untertitel. Fachliche Inhalte, Quellen und redaktionelle Statushinweise bleiben erhalten.
- Bestehender Editor, Literaturverknüpfungen, neue Veröffentlichungen und Worker-Konfiguration bleiben bestehen.

## Tests

12 Regressionstests aus Version 7.1 und 8 zusätzliche Browsertests für Version 7.2 erfolgreich (isolierte Chromium-Umgebung mit simuliertem Worker und Originaldaten). Produktive Worker-Anmeldung, Schreibzugriff und Medienupload nicht live geprüft; keine Änderung am Live-Repository.
