# Änderungsprotokoll (Changelog)

Alle wesentlichen Änderungen am **Tageszettel & Eisenhower-Planer** im Überblick.

---

## [v1.1.0] – 2026-12-17

### Neu
* **Matrix-Farbcodierung im Tageszettel & unter „Lücke & Suche“:** Offene Aufgabenkarten übernehmen durchgehend die Farbe ihres Eisenhower-Quadranten (Q1 Rot, Q2 Blau, Q3 Gelb, Q4 Grau, Eingang Lila) inklusive Quadranten-Badge.
* **Lücke & Suche (🔍):**
  * Neues Freitext-Suchfeld (durchsucht Titel, Notizen, Bereiche und Quadranten) mit Löschen-Button (`✕`) und Spracheingabe (`🎤`).
  * Kompakter `🔍`-Schnellzugriff in der oberen Kopfzeile.
  * Neue Matrix-Vorauswahl (`Alle`, `Q1 Sofort`, `Q2 Einplanen`, `Q3 Klären`, `Q4 Parkplatz`, `Eingang`).
  * „Alles zeigen“-Button zum vollständigen Zurücksetzen aller Filter.
  * Automatischer Hinweis, wenn ein aktiver Zeitfilter Suchtreffer ausblendet – mit Ein-Klick-Umschaltung auf *Alle Zeiten*.
  * Optionale Checkbox **„Auch erledigte Aufgaben durchsuchen“** für das Erledigt-Archiv.
* **Wisch-Funktion (Swipe) im Tageszettel:**
  * **Nach rechts wischen:** Verschiebt die Aufgabe auf den nächsten Tag (`+1 Tag`).
  * **Nach links wischen:** Verschiebt auf den vorherigen Tag (`-1 Tag`); bei Aufgaben auf „Heute“ wird das Datum entfernt und die Aufgabe landet wieder offen in ihrer Matrix-Kategorie.
  * Scroll-Schutz gegen versehentliches Auslösen, farbiges Ziel-Feedback beim Ziehen, Sofort-Rückgängig im Toast sowie dezente `←` / `→`-Buttons auf Desktop-Geräten.

### Geändert
* **Ausgegraute Erledigte:** Einträge unter *„Heute bereits geschafft“* und *„Ältere erledigte Aufgaben“* sind ruhig ausgegraut und behalten nur einen entsättigten Farbstreifen samt Kürzel (`Q1`–`Q4`) ihrer ehemaligen Matrix-Kategorie.
* **Abhak-Button (`✓`):** Neutral gestaltet, damit im Tageszettel die Matrix-Prioritätsfarben statt Grün dominieren.
* **Archiv-CSV & Text-Export:** Enthält nun zusätzlich die Spalte `Matrix` (`Q1`–`Q4` / `Eingang`).
* **Offline-Service-Worker (`sw.js`):** Cache-Version auf `v1.1.0` aktualisiert.

---

## [v1.0.1] – 2026-11-28

### Erste stabile Veröffentlichung (Offline-PWA)
* Tageszettel mit rollierender 7-Tage-Leiste und wochentagsspezifischem Zeitbudget.
* Vollständige 2×2-Eisenhower-Matrix mit Eingang, Frosch (`🐸`), laufenden Projekten (`🔄`) und Einzelschritte-Zerleger.
* Reiter *„Lücke nutzen“* mit Zeit-, Orts- und Bereichsfilter.
* Dauerhaftes Erledigt-Archiv mit Zeitraum-Auswahl, Beleg-CSV, JSON-Komplett-Backup, anonymem Vorlagen-Export (Safe-Join) und Demo-Modus.
* Hell-/Dunkel-Modus, zweistufige Sicherheitsabfrage mit vertauschten Schaltern sowie Offline-Betrieb via `manifest.json` und `sw.js`.
