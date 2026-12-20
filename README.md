# Belege

Web-App (PWA) fürs Handy: Rechnungen fotografieren, automatisch zuschneiden, als PDF nach dem Schema
`Re-<Kürzel>-TTMMJJ.pdf` speichern, Daten auslesen und quartalsweise exportieren oder per Mail teilen.

- Läuft komplett im Browser, Daten bleiben auf dem Gerät (IndexedDB). Sicherung/Wiederherstellung als JSON.
- Auslesen: Texterkennung auf dem Gerät (tesseract.js, Deutsch) oder optional Claude-API mit eigenem Schlüssel.
- Hosting: GitHub Pages (statische Dateien, kein Build-Schritt).

Drittbibliotheken in `vendor/`: tesseract.js / tesseract.js-core (Apache-2.0), @anthropic-ai/sdk (MIT).

`claude-artifact/index.html` ist die erste Version als Claude-Artefakt (Speicher und Auslesen über die Claude-Plattform). Die PWA im Hauptordner ist die aktuelle Fassung.
