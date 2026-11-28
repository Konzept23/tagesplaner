# Tageszettel & Eisenhower-Planer

Eine reizarme, **100 % lokale Offline-WebApp** (Single-File HTML/CSS/JS + Offline-PWA) für die tägliche Aufgaben-, Wochen- und Prioritätenplanung – ohne Server, ohne Konto, ohne Tracking und ohne externe Abhängigkeiten.

👉 **Direkt im Browser nutzen / als App installieren:**  
[https://konzept23.github.io/tagesplaner/](https://konzept23.github.io/tagesplaner/)

---

## Funktionen im Überblick

* **Tageszettel & rollierende 7-Tage-Leiste:** Tagesplanung mit individuellem Wochentags-Zeitbudget, Überbuchungswarnung, Überfällig-Sammler und automatischer Verteilung ungeplanter Aufgaben auf freie Zeitfenster.
* **Eisenhower-Matrix (2×2):** Dauerhaft ungefilterte Gesamtübersicht aller offenen Aufgaben (*Sofort erledigen*, *Einplanen & Dranbleiben*, *Kurz klären / Delegieren*, *Parkplatz & Pausenfüller*) plus unsortiertem Eingang.
* **Spontane Lücke nutzen:** Separater Zeit-, Orts- und Bereichsfilter (z. B. 15–120 Min., unterwegs/zuhause), ohne die Matrix zu verändern.
* **🐸 Frosch & 🔄 Laufende Projekte:** Wichtige unangenehme Aufgaben stehen als „Frosch“ automatisch oben; fortlaufende Projekte bleiben beim Abhaken erhalten und verbuchen nur den Arbeitsschritt im Archiv.
* **Einzelschritte-Zerleger:** Große Aufgaben lassen sich direkt im Bearbeiten-Dialog zeilenweise in kleine, abhakbare Einzelschritte aufteilen.
* **Archiv, CSV & JSON-Backups:** Dauerhaftes Erledigt-Archiv mit Zeitraum-Auswahl, Beleg-CSV-Export, Komplett-Backup (`.json`), anonymem Vorlagen-Export (Safe-Join) und rückstandslosem Demo-Modus.
* **Mobile- & Fehlbedienungsschutz:** Hell-/Dunkel-Modus, Toast mit Sofort-Rückgängig, optionale Spracheingabe sowie eine zweistufige Sicherheitsabfrage mit vertauschten Schaltern bei allen Lösch- und Überschreibaktionen.

---

## Nutzung & Offline-Installation

1. **Online / als Smartphone-App (PWA):** Die GitHub-Pages-Adresse im Browser öffnen und über das Browser-Menü **„App installieren“** bzw. **„Zum Startbildschirm hinzufügen“** ablegen. Dank `manifest.json` und `sw.js` startet die App danach auch im Flugmodus oder ohne Empfang.
2. **Rein lokal (Single-File):** Alternativ einfach die Datei `index.html` herunterladen und direkt per Doppelklick im Browser (`file://`) öffnen – alle Funktionen laufen komplett ohne Internet.

---

## Datenschutz

Alle Aufgaben, Notizen, Einstellungen und Archive werden ausschließlich lokal im `localStorage` des eigenen Browsers gespeichert. Es werden keine Cookies gesetzt, keine externen Schriftarten oder Skripte nachgeladen und keinerlei Nutzungsdaten übertragen.

---

## Lizenz & Autor

Entwickelt von **Heiko Limbeck / Konzept23** ([konzept23.de](https://www.konzept23.de))  
Veröffentlicht als Open Source unter der **MIT-Lizenz** (Details siehe `LICENSE`).