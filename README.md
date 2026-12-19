# Tageszettel & Eisenhower-Planer (v1.1.1)

Eine reizarme, **100 % lokale Offline-WebApp** (Single-File HTML/CSS/JS + Offline-PWA) für die tägliche Aufgaben-, Wochen- und Prioritätenplanung – ohne Server, ohne Konto, ohne Tracking und ohne externe Abhängigkeiten.

👉 **Direkt im Browser nutzen / als App installieren:**  
https://konzept23.github.io/tagesplaner/

📖 **Ausführliches Benutzerhandbuch (PDF, v1.1.1):**  
[Benutzerhandbuch direkt als PDF öffnen](https://konzept23.github.io/tagesplaner/Benutzerhandbuch-Tageszettel-&-Eisenhower-Planer-v1.1.1.pdf) · [In GitHub ansehen](Benutzerhandbuch-Tageszettel-&-Eisenhower-Planer-v1.1.1.pdf)

---

## Neuerungen in v1.1.1

* **Termin-Filter & „Alle ohne Datum“ unter *Lücke & Suche*:** Mit dem neuen Schnell-Button **„Alle ohne Datum“** und der Filterzeile **„Termin:“** (*Alle / Ohne Datum / Mit Datum*) lassen sich noch nicht terminierte Aufgaben (z. B. Q4-Parkplatz, Eingang oder unverteilte Q1–Q3-Aufgaben) sofort herausfiltern und anschließend weiter nach Dauer, Quadrant, Ort, Bereich oder Stichwort einschränken.
* **Einklappbares „Heute bereits geschafft“:** Abgehakte Aufgaben des aktuellen Tages werden im Tageszettel jetzt platzsparend als standardmäßig zugeklappte Jalousie mit Stückzahlangabe (z. B. *„Heute bereits geschafft (4)“*) dargestellt, damit der Tageszettel nach unten hin kurz und übersichtlich bleibt.

### Highlights aus v1.1.0

* **Matrix-Farben im gesamten Planer:** Aufgaben im Tageszettel, bei überfälligen Aufgaben und unter *Lücke & Suche* übernehmen automatisch die Farbe ihres Eisenhower-Quadranten (Q1 Rot, Q2 Blau, Q3 Gelb, Q4 Grau).
* **Ruhig ausgegraute Erledigte:** Abgehakte Einträge sind dezent ausgegraut und lassen ihre ehemalige Matrix-Farbe nur noch zart am linken Rand durchscheinen.
* **Lücke & Suche (🔍):** Freitext-Suche (inkl. Spracheingabe und 🔍-Schnellzugriff im Header), Matrix-Vorauswahl, automatischer Hinweis bei aktivem Zeitfilter sowie optionale Suche im Erledigt-Archiv.
* **Wisch-Funktion (Swipe) im Tageszettel:** Nach rechts wischen verschiebt auf den nächsten Tag, nach links auf den vorherigen Tag – auf „Heute“ löst ein Linkswisch das Datum und legt die Aufgabe wieder offen in ihrer Matrix-Kategorie ab (inkl. Sofort-Rückgängig und Pfeil-Buttons am PC).

*(Vollständiger Versionsverlauf siehe [`CHANGELOG.md`](CHANGELOG.md).)*

---

## Funktionen im Überblick

* **Tageszettel & rollierende 7-Tage-Leiste:** Tagesplanung mit individuellem Wochentags-Zeitbudget, Überbuchungswarnung, Überfällig-Sammler, Wisch-Verschiebung zwischen Tagen, einklappbarem „Heute bereits geschafft“ und automatischer Verteilung ungeplanter Aufgaben auf freie Zeitfenster.
* **Eisenhower-Matrix (2×2) & Farbcodierung:** Dauerhaft ungefilterte Gesamtübersicht aller offenen Aufgaben (*Sofort erledigen*, *Einplanen & Dranbleiben*, *Kurz klären / Delegieren*, *Parkplatz & Pausenfüller*) plus unsortiertem Eingang – mit durchgängigen Quadranten-Farben im Tageszettel und in der Suche.
* **Lücke & Suche (🔍):** Separater Such-, Termin- (*Alle / Ohne Datum / Mit Datum*), Matrix-, Zeit-, Orts- und Bereichsfilter inklusive optionaler Archiv-Suche, ohne die Matrix zu verändern.
* **🐸 Frosch & 🔄 Laufende Projekte:** Wichtige unangenehme Aufgaben stehen als „Frosch“ automatisch oben; fortlaufende Projekte bleiben beim Abhaken erhalten und verbuchen nur den Arbeitsschritt im Archiv.
* **Einzelschritte-Zerleger:** Große Aufgaben lassen sich direkt im Bearbeiten-Dialog zeilenweise in kleine, abhakbare Einzelschritte aufteilen.
* **Archiv, CSV & JSON-Backups:** Dauerhaftes Erledigt-Archiv (ruhig ausgegraut mit Matrix-Randfarbe), Zeitraum-Auswahl, Beleg-CSV-Export, Komplett-Backup (`.json`), anonymer Vorlagen-Export (Safe-Join) und rückstandsloser Demo-Modus.
* **Mobile- & Fehlbedienungsschutz:** Hell-/Dunkel-Modus, Toast mit Sofort-Rückgängig, optionale Spracheingabe sowie eine zweistufige Sicherheitsabfrage mit vertauschten Schaltern bei allen Lösch- und Überschreibaktionen.

---

## Nutzung & Offline-Installation

1. **Online / als Smartphone-App (PWA):** Die GitHub-Pages-Adresse im Browser öffnen und über das Browser-Menü **„App installieren“** bzw. **„Zum Startbildschirm hinzufügen“** ablegen. Dank `manifest.json` und `sw.js` startet die App danach auch im Flugmodus oder ohne Empfang.
2. **Rein lokal (Single-File):** Alternativ einfach die Datei `index.html` herunterladen und direkt per Doppelklick im Browser (`file://`) öffnen – alle Funktionen laufen komplett ohne Internet.

---

## Datenschutz

Alle Aufgaben, Notizen, Einstellungen und Archive werden ausschließlich lokal im `localStorage` des eigenen Browsers gespeichert. Es werden keine Cookies gesetzt, keine externen Schriftarten oder Skripte nachgeladen und keinerlei Nutzungsdaten übertragen.

---

## ☕ Projekt freiwillig unterstützen

Der **Tageszettel & Eisenhower-Planer** bleibt dauerhaft kostenlos, werbefrei und Open Source. Wenn dir die App im Alltag hilft, kannst du die Weiterentwicklung freiwillig mit einem virtuellen Kaffee unterstützen:

👉 **[Einen Kaffee über Ko-fi ausgeben](https://ko-fi.com/heikolimbeck)**

---

## Lizenz & Autor

Entwickelt von **Heiko Limbeck / Konzept23** ([konzept23.de](https://www.konzept23.de))  
Veröffentlicht als Open Source unter der **MIT-Lizenz** (Details siehe `LICENSE`).
