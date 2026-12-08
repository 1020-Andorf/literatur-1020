# OST 1020 – Ausbildungsportal, Update 700

## Installation

1. Bestehenden GitHub-Stand sichern (Commit/Backup). Bei produktiven Änderungen seit dem ZIP-Export die geänderten Frontend-Dateien vor dem Überschreiben vergleichen.
2. Das empfohlene Frontend-Update entpacken und alle enthaltenen Dateien in das Hauptverzeichnis des vorhandenen Repositorys kopieren. Änderungen committen und GitHub Pages neu veröffentlichen lassen.
3. Die Seite neu laden (ggf. Browsercache aktualisieren). Die Versionsparameter der eingebundenen Skripte wurden erhöht.
4. Startseite, Praxisanleiter, Wissen & Lernen und Lehrmeinung kontrollieren. Über die bisherige Redaktionsfunktion mit der bestehenden PIN anmelden. Einen unkritischen Testentwurf anlegen, speichern, erneut laden und archivieren. Bei Bedarf Upload mit einer unkritischen Testdatei prüfen.

Die Worker-Implementierung, config.js, data/ und assets/ bleiben unverändert. Kein Worker-Neudeployment für dieses Frontend vorgesehen. Das vollständige Repository ist eine alternative Momentaufnahme auf Basis des hochgeladenen ZIPs, keine Sicherung des gegenwärtigen Live-Workers. Das Frontend-Update ist deshalb vorzuziehen.

## Inhalte und Bedienung

- Praxisanleiter: fünf vorhandene Übungschecklisten und VitaSim-Bedienungsanleitung (fünf Abschnitte mit 25 Schritten).
- Wissen & Lernen: ABCDE-Lernkapitel, themenübergreifende Inhalte und separater Reiter Literatur & Guidelines. Bestehende Inhalte werden anhand ihrer Themen zugeordnet. Die Zuordnung kann in der Redaktion nachgepflegt werden.
- 14 zusätzliche Lernvorlagen sind fachlich noch nicht freigegebene Entwürfe. Ihre Texte sind im Bearbeitungsmodus sichtbar. Für eine Veröffentlichung fachlich prüfen, ggf. korrigieren, Quellen und lokale Lehrmeinung ergänzen und als veröffentlicht speichern. Beim Speichern wird die Vorlage in den vorhandenen knowledgeModules-Datensatz übernommen.
- Lehrmeinung: bestehende Änderungen chronologisch, mit Bisher/Neu und Quellen.
- Die Redaktion erlaubt Bearbeiten, Neuanlage, Verknüpfungen, Archivieren und je nach Inhalt Datei-Upload. Lernfortschrittsmarkierungen bleiben lokal im Browser, nicht in der Prüfungsdokumentation.
- Alte Inhalte und Dateien wurden nicht gelöscht; die Hauptnavigation ist reduziert. Alte Spezialseiten bleiben erhalten.

## Technische Hinweise und Tests

Die bisherige Worker-URL, PIN-Authentifizierung und Content-/Media-Schnittstellen werden wiederverwendet. Bei nicht erreichbarem Worker ist eine statische Leseansicht mit den vorhandenen JSON-Daten möglich. Bei Schreibzugriffen wird der aktuelle Datenstand benötigt. Gleichzeitige Bearbeitungen werden vor dem Speichern auf geänderte Datensätze geprüft; dies ersetzt keine serverseitige atomare Versionskontrolle.

JavaScript-Syntaxprüfung erfolgreich. 23 isolierte Chromium-Prüfungen mit Originaldaten, lokal eingebettetem HTML/CSS/JS und simulierten API-Antworten erfolgreich: Navigation, Suche, Inhalte, PIN, Bearbeiten/Neuanlage/Freigabe/Archivierung, Querverweise, PDF-Upload, Konflikterkennung, mobile Layouts (390 px), JSON-Fallback. Keine Live-Netzwerkzugriffe oder produktive Worker-Schreibtests; produktive Authentifizierung und Medienupload nach Deployment kontrollieren.

GitHub Pages und die zugrunde liegenden öffentlichen Datendateien sind keine vertrauliche Ablage. Auch unveröffentlichte Entwürfe können technisch im Quellcode bzw. in öffentlich ausgelieferten Daten verfügbar sein. Insbesondere vorhandene Zugangsdaten in der VitaSim-Anleitung prüfen und vertrauliche Angaben entfernen/ändern. Die Redaktions-PIN ist Schreibschutz, kein allgemeiner Leseschutz. Keine Patientendaten ablegen.
