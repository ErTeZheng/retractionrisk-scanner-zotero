# RetractionRisk Scanner for Zotero

[English](../#english) · [简体中文](../#简体中文) · [日本語](../#日本語) · [Español](../#español) · [Français](../#français) · [Deutsch](../#deutsch)

Zeigt Rückzugsstatus, PubPeer-Kommentare, negative Erwähnungen auf X und Bluesky sowie farbige Hinweise direkt in Zotero an.

### Installation

> **Installiere für ein Update die neue .xpi-Datei direkt über die vorhandene Version. Deinstalliere die alte Version vorher nicht.**

Lade die neueste .xpi-Datei unter Releases herunter. Öffne in Zotero Tools → Plugins, klicke auf das Zahnrad und wähle Install Add-on From File. GitHubs Source-code-Archive sind keine Installationspakete.

### Farben

| Farbe | Signal |
| --- | --- |
| Dunkelrot | Rückzug oder Expression of Concern. |
| Rot | PubPeer-Kommentare zusammen mit negativen Erwähnungen in sozialen Medien oder eine Erwähnung durch einen wissenschaftlichen Integritätsprüfer. |
| Gelb | PubPeer-Kommentare oder mindestens 50 negative Erwähnungen auf X und Bluesky zusammen. |
| Grau | Kein Schwellenwert erreicht. |

Rot hat Vorrang vor Gelb. Ausnahmen für die Positivliste und Nachrichten/Editorials bleiben bestehen; unbekannte Daten werden gesondert angezeigt.

Kritik ist ein Anlass zur Prüfung und kein Beweis für Fehlverhalten oder eine notwendige Rücknahme.

### Kompatibilität

Das Paket erlaubt Zotero 7–10.

### Daten

Abfragen senden die DOI an die Website, PubPeer und OpenAlex. PDFs, Notizen oder die gesamte Bibliothek werden nicht hochgeladen.

### Repository

Dieses Repository bietet Dokumentation und Installationspakete.
