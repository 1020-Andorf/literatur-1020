# OST 1020 – Update 7.1.0

Frontend-Update auf Basis der überarbeiteten Version 7.0.0. Die Dateien in der ZIP ins Hauptverzeichnis des bestehenden Repositorys hochladen und gleichnamige Dateien ersetzen. Daten, Medien, config.js und worker/worker.js werden im Frontend-Update nicht ersetzt. Vorher sichern. Kein Worker-Neudeployment für diese Änderungen erforderlich, sofern die bestehende API wie im gelieferten Worker implementiert ist.

## Oberfläche
- Startseite ohne Einleitung „Wissen. Lernen. Anwenden.“; Suche, drei Hauptkacheln und Lernimpuls bleiben.
- Wissen & Lernen: zentrale ABCDE-Übersicht, Fokusbeitrag, automatisch letzte fünf datierte Veröffentlichungen, untergeordnetes Literaturarchiv.
- Kapitel: Grundlagen, Praxis, Geräte, Notfälle, Literatur (Filter und gemeinsame Listen). Übergreifende Themen bleiben erreichbar. Die automatische Startzuordnung vorhandener Einträge ist redaktionell überprüfbar.
- Literatur und Guidelines können mehreren ABCDE-Kapiteln zugeordnet werden. Die Redaktion kann Beiträge mit Lernartikeln verbinden; die Verknüpfungen erscheinen in beiden Richtungen. Alte Verknüpfungen bleiben bestehen. Ohne explizite Zuordnung wird aus vorhandenen Verknüpfungen oder Titel/Kategorie eine Kapitelzuordnung abgeleitet.
- Bestehende Beiträge ohne Portal-Veröffentlichungsdatum erhalten kein erfundenes Datum. Neu veröffentlichte Beiträge erscheinen automatisch unter „Neu in der Bibliothek“.

## Bearbeitung
- Größeres Schreibfenster, Formatierungsleiste, dauerhaft erreichbare Speicherleiste; optionale Angaben, Verknüpfungen und Dokumente in aufklappbaren Bereichen.
- Absatzformate, Schriftart und Größe, Fett, Kursiv, Unterstreichen, Durchstreichen, Hoch-/Tiefstellung, Text-/Markerfarbe, Listen, Ausrichtung, Einzug, Rückgängig/Wiederholen, Tabellen, Trennlinien, Links, Bilder und Upload. HTML-Einfügen wird bereinigt; Word-Layout wird nicht vollständig reproduziert. Kein DOCX-Editor.
- Status und Freigabe bleiben erhalten; neue Inhalte beginnen als Entwurf. Neue medizinische Entwürfe müssen fachlich geprüft werden.
- Bestehende PIN, Worker-URL, GET/PUT und Medienupload bleiben unverändert. Neue Metadaten werden in den bereits vorhandenen JSON-Datensätzen gespeichert: academyGroup, academyChapters, related, publishedAt. Kein neues Daten-Endpoint notwendig.

## Prüfung
12 isolierte Chromium-Prüfungen mit Originaldaten und simuliertem Worker erfolgreich (Navigation, Gruppierung/Filter, PIN, Literaturzuordnung und Rückverknüpfung, Veröffentlichung, Fettformatierung, Tabellen-Speicherung und Anzeige, Aktualitätsliste, Mobilansicht, Praxisanleiter, Lehrmeinung und Offline-Fallback). Nicht sämtliche Editorbefehle einzeln getestet. Kein Live-Schreibzugriff auf GitHub oder Cloudflare. Nach dem Deployment mit unkritischem Entwurf die produktive Speicherung und den Medienupload prüfen.
