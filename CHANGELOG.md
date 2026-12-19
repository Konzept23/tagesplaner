# Änderungsprotokoll (Changelog)

Alle wesentlichen Änderungen am **Tageszettel & Eisenhower-Planer** im Überblick.

---

## [v1.2.0] – 2026-12-19

### Neu
* **Optionaler, Ende-zu-Ende-verschlüsselter Geräte-Sync (GitHub-Gist):**
  * Neue, standardmäßig inaktive Einstellungs-Jalousie **„Geräte-Synchronisation (GitHub-Gist, optional)“** – solange kein eigenes Token hinterlegt ist, arbeitet die App weiter zu 100 % offline ohne jeden Netzwerkzugriff.
  * Rein manueller Abgleich über einen kompakten **„🔄 Sync“**-Button in der Kopfzeile (inklusive Änderungs-Indikator) – kein automatischer Hintergrund-Traffic.
  * Lokale Zero-Knowledge-Verschlüsselung vor jedem Upload mit **AES-256-GCM** und **PBKDF2-SHA256 (150.000 Iterationen)** ohne unsicheren Fallback; optionaler Sitzungs-Modus für fremde/geteilte PCs (`sessionStorage`).
* **Zweitgeräte-Kopplung per QR-Code & universellem Kamera-Scanner:**
  * Lokaler SVG-QR-Generator (ISO/IEC 18004) auf dem Erstgerät; der QR-Code enthält bewusst nur Token und Gist-ID, **niemals** die Sync-PIN.
  * Eingebauter universeller Kamera-QR-Scanner (Hardware-`BarcodeDetector` unter Android/Chrome sowie integrierter JavaScript-QR-Decoder mit Reed-Solomon-Fehlerkorrektur für Firefox und iPhone/iPad) plus Kopplungs-Code (`TP2SYNC:...`) für Geräte ohne Kamera.
* **Intelligentes Zusammenführen (Merge) & dreifaches Sicherheitsnetz:**
  * Automatischer Abgleich offener Aufgaben (`id` + `letzteBearbeitung`), 90-Tage-Löschliste (`deletedIds`) strikt getrennt von einem geleerten/neuen Gerät, Vereinigung von Archiv, Export-Vermerken (`exportedDays`), Bereichen (Safe-Join) und Zeitbudget (`budgetUpdatedAt`). Demo-Daten und Hell-/Dunkel-Modus bleiben gerätespezifisch.
  * **Anki-Richtungswahl:** Zwei Einbahnstraßen-Buttons (**⬇️ Cloud → Gerät** und **⬆️ Gerät → Cloud**), jeweils abgesichert durch die zweistufige Sicherheitsabfrage.
  * **Massenlösch-Bremse:** Stoppt den regulären Sync automatisch, sobald mehr als 50 % der offenen Aufgaben (ab 4 Aufgaben) entfernt würden, und bietet eine direkte Richtungswahl an.
  * **🕰️ Gist-Zeitmaschine:** Liste früherer, automatisch von GitHub gesicherter Stände (mit Datum und Uhrzeit) zum gezielten Entschlüsseln und Wiederherstellen – zusätzlich zum lokalen Sofort-Rückgängig im Toast.
* **Browser-Speicherschutz:** Fordert beim App-Start `navigator.storage.persist()` an, um den lokalen PWA-Speicher besser vor automatischem Bereinigen durch das System zu schützen.

### Geändert
* **Datenschutzerklärung (DSGVO):** Um einen eigenen Abschnitt zum optionalen, Ende-zu-Ende-verschlüsselten GitHub-Gist-Sync und zur rein lokalen Kamera-Auswertung beim QR-Scan erweitert.
* **Kurzanleitung & Legende:** Um den Hinweis zum optionalen GitHub-Sync ergänzt.
* **Offline-Service-Worker (`sw.js`) & Manifest:** Cache-Version und Asset-Parameter auf `v1.2.0` aktualisiert.

---

## [v1.1.1] – 2026-12-18

### Neu
* **Termin-Filter unter „Lücke & Suche“:**
  * Neue Filterzeile **„Termin:“** mit den Optionen `Alle`, `Ohne Datum (X)` (inklusive Live-Zähler) und `Mit Datum` – frei kombinierbar mit Matrix (`Q1`–`Q4` / `Eingang`), Zeit, Ort, Bereich und Stichwortsuche.
  * Neuer Schnell-Button **„Alle ohne Datum“** direkt neben *„Alles zeigen“*, um mit einem Tipp alle noch nicht terminierten Aufgaben anzuzeigen und anschließend gezielt einzugrenzen.
  * Überschrift und Trefferzeile kennzeichnen den aktiven Termin-Filter eindeutig (z. B. *„Ohne Datum – Komplett erledigen (bis 30 Min)“*).

### Geändert
* **Einklappbares „Heute bereits geschafft“:** Die Liste der heute abgehakten Aufgaben im Tageszettel ist nun – analog zu *„Ältere erledigte Aufgaben“* – als standardmäßig zugeklappte Jalousie (`<details>`) mit Zähler umgesetzt, damit der Tageszettel nach unten hin kurz und ruhig bleibt.
* **Demo-Modus:** Um eine 5. Beispielaufgabe ohne Datum (Q4 Parkplatz) ergänzt, um den neuen *„Ohne Datum“*-Filter direkt testen zu können.
* **Offline-Service-Worker (`sw.js`):** Cache-Version auf `v1.1.1` aktualisiert.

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
