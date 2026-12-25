# Tageszettel & Eisenhower-Planer (v1.2.0)

Eine reizarme, **100 % lokale Offline-WebApp** (Single-File HTML/CSS/JS + Offline-PWA) für die tägliche Aufgaben-, Wochen- und Prioritätenplanung – ohne eigenen Server, ohne Konto-Zwang, ohne Tracking und ohne externe Abhängigkeiten. Optional mit **Ende-zu-Ende-verschlüsseltem Geräte-Sync** über das eigene GitHub-Konto.

👉 **Direkt im Browser nutzen / als App installieren:**  
https://konzept23.github.io/tagesplaner/

📖 **Ausführliches Benutzerhandbuch (PDF, v1.2.0 – inkl. GitHub-Sync-Anleitung):**  
[Benutzerhandbuch direkt als PDF öffnen](https://konzept23.github.io/tagesplaner/Benutzerhandbuch-Tageszettel-&-Eisenhower-Planer-v1.2.0.pdf) · [In GitHub ansehen](Benutzerhandbuch-Tageszettel-&-Eisenhower-Planer-v1.2.0.pdf)

---

## Neuerungen in v1.2.0

* **Optionaler, verschlüsselter Geräte-Sync (GitHub-Gist):** Wer die App auf PC, Tablet und Smartphone abgleichen möchte, kann in den Einstellungen ein eigenes GitHub-Token (nur Scope `gist`) und eine eigene Sync-PIN hinterlegen. Die App bleibt im Alltag komplett offline und synchronisiert erst auf manuellen Tipp auf **„🔄 Sync“** – lokal verschlüsselt mit **AES-256-GCM** (PBKDF2-SHA256, 150.000 Iterationen). Ohne Einrichtung findet keinerlei Netzwerkzugriff statt.
* **QR-Code-Kopplung mit universellem Kamera-Scanner:** Ein zweites Gerät lässt sich direkt per QR-Code koppeln – inklusive eingebautem Kamera-Scanner für Android/Chrome, Firefox und iPhone/iPad sowie Kopier-Code für Geräte ohne Kamera. Der QR-Code enthält niemals die Sync-PIN.
* **Merge-Engine & dreifaches Sicherheitsnetz:** Aufgaben, Archiv, Export-Vermerke, Bereiche und Zeitbudget werden intelligent zusammengeführt, während Demo-Daten und Hell-/Dunkel-Modus gerätespezifisch bleiben. Gegen Fehlbedienung schützen die **Anki-Richtungswahl** (*⬇️ Cloud → Gerät* / *⬆️ Gerät → Cloud*), eine automatische **Massenlösch-Bremse** sowie die **🕰️ Gist-Zeitmaschine** zum Wiederherstellen früherer Stände.
* **Browser-Speicherschutz:** Fordert beim Start dauerhaften Speicher (`navigator.storage.persist()`) an, damit der Browser lokale PWA-Daten bei knappem Speicher nicht automatisch leert.

### Highlights aus v1.1.x

* **Termin-Filter & „Alle ohne Datum“ unter *Lücke & Suche*:** Schnell-Button **„Alle ohne Datum“** und Filterzeile **„Termin:“** (*Alle / Ohne Datum / Mit Datum*) zum gezielten Sortieren noch nicht terminierter Aufgaben.
* **Einklappbares „Heute bereits geschafft“:** Abgehakte Tagesaufgaben klappen platzsparend als Jalousie mit Zähler zusammen.
* **Matrix-Farben & ruhig ausgegraute Erledigte:** Aufgabenkarten übernehmen durchgehend die Farbe ihres Eisenhower-Quadranten (Q1 Rot, Q2 Blau, Q3 Gelb, Q4 Grau); erledigte Einträge bleiben dezent ausgegraut mit feiner Matrix-Randfarbe.
* **Lücke & Suche (🔍) & Wisch-Funktion (Swipe):** Freitext-Suche (inkl. optionaler Archiv-Suche), Matrix-Vorauswahl sowie direktes Verschieben von Tagesaufgaben per Wisch nach rechts (`+1 Tag`) oder links (`-1 Tag` bzw. ab „Heute“ zurück in die Matrix).

*(Vollständiger Versionsverlauf siehe [`CHANGELOG.md`](CHANGELOG.md).)*

---

## Funktionen im Überblick

* **Tageszettel & rollierende 7-Tage-Leiste:** Tagesplanung mit individuellem Wochentags-Zeitbudget, Überbuchungswarnung, Überfällig-Sammler, Wisch-Verschiebung zwischen Tagen, einklappbarem „Heute bereits geschafft“ und automatischer Verteilung ungeplanter Aufgaben auf freie Zeitfenster.
* **Eisenhower-Matrix (2×2) & Farbcodierung:** Dauerhaft ungefilterte Gesamtübersicht aller offenen Aufgaben (*Sofort erledigen*, *Einplanen & Dranbleiben*, *Kurz klären / Delegieren*, *Parkplatz & Pausenfüller*) plus unsortiertem Eingang – mit durchgängigen Quadranten-Farben im Tageszettel und in der Suche.
* **Lücke & Suche (🔍):** Separater Such-, Termin- (*Alle / Ohne Datum / Mit Datum*), Matrix-, Zeit-, Orts- und Bereichsfilter inklusive optionaler Archiv-Suche, ohne die Matrix zu verändern.
* **🐸 Frosch & 🔄 Laufende Projekte:** Wichtige unangenehme Aufgaben stehen als „Frosch“ automatisch oben; fortlaufende Projekte bleiben beim Abhaken erhalten und verbuchen nur den Arbeitsschritt im Archiv.
* **Einzelschritte-Zerleger:** Große Aufgaben lassen sich direkt im Bearbeiten-Dialog zeilenweise in kleine, abhakbare Einzelschritte aufteilen.
* **Archiv, CSV, JSON-Backups & optionaler GitHub-Sync:** Dauerhaftes Erledigt-Archiv, Zeitraum-Auswahl, Beleg-CSV-Export, Komplett-Backup (`.json`), anonymer Vorlagen-Export (Safe-Join), rückstandsloser Demo-Modus sowie optionaler Ende-zu-Ende-verschlüsselter Geräte-Sync (GitHub-Gist) mit QR-Kopplung, Anki-Richtungswahl und Zeitmaschine.
* **Mobile- & Fehlbedienungsschutz:** Hell-/Dunkel-Modus, Toast mit Sofort-Rückgängig, optionale Spracheingabe sowie eine zweistufige Sicherheitsabfrage mit vertauschten Schaltern bei allen Lösch- und Überschreibaktionen.

---

## Nutzung & Offline-Installation

1. **Online / als Smartphone-App (PWA):** Die GitHub-Pages-Adresse im Browser öffnen und über das Browser-Menü **„App installieren“** bzw. **„Zum Startbildschirm hinzufügen“** ablegen. Dank `manifest.json` und `sw.js` startet die App danach auch im Flugmodus oder ohne Empfang.
2. **Rein lokal (Single-File):** Alternativ einfach die Datei `index.html` herunterladen und direkt per Doppelklick im Browser (`file://`) öffnen – alle Offline-Funktionen laufen komplett ohne Internet. *(Hinweis: Für den optionalen verschlüsselten Sync und den Kamera-QR-Scanner ist aus Browser-Sicherheitsgründen ein Aufruf über `https://` oder `localhost` erforderlich.)*

---

## Datenschutz

Standardmäßig werden alle Aufgaben, Notizen, Einstellungen und Archive ausschließlich lokal im `localStorage` des eigenen Browsers gespeichert. Es werden keine Cookies gesetzt, keine externen Schriftarten oder Skripte nachgeladen und keinerlei Nutzungsdaten übertragen.

Wird optional die **Geräte-Synchronisation** aktiviert, verschlüsselt der Browser die Daten vorab lokal per **AES-256-GCM** (PBKDF2-SHA256) und überträgt ausschließlich den Chiffretext auf manuellen Knopfdruck an den privaten Gist des eigenen GitHub-Kontos (`api.github.com`). Der Entwickler erhält zu keinem Zeitpunkt Zugriff auf Daten, Token oder PIN; die Kamera beim QR-Scan wird ausschließlich lokal im Browser ausgewertet.

---

## ☕ Projekt freiwillig unterstützen

Der **Tageszettel & Eisenhower-Planer** bleibt dauerhaft kostenlos, werbefrei und Open Source. Wenn dir die App im Alltag hilft, kannst du die Weiterentwicklung freiwillig mit einem virtuellen Kaffee unterstützen:

👉 **[Einen Kaffee über Ko-fi ausgeben](https://ko-fi.com/heikolimbeck)**

---

## Lizenz & Autor

Entwickelt von **Heiko Limbeck / Konzept23** ([konzept23.de](https://www.konzept23.de))  
Veröffentlicht als Open Source unter der **MIT-Lizenz** (Details siehe `LICENSE`).
