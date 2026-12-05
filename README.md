# Mein Lebensrad

Interaktives Lebensrad im Design-System René Sahm. Eine einzelne statische Seite (`index.html`), läuft auf GitHub Pages ohne Build-Schritt.

## Ablauf

1. **Werte:** 12 Bereiche (aus der PDF-Vorlage) auf einer Skala von 0 bis 10, per Tipp oder Ziehen am Rad oder per Regler. Datum ist voreingestellt.
2. **Reflexion:**
   - 01 Drei Fokusbereiche für die nächsten 12 Monate (Auswahl aus den 12 Bereichen, sortiert nach Wert)
   - 02 Je Bereich: Was fehlt für eine 10?
   - 03 Je Bereich: konkreter erster Schritt, heute
   - 04 Wann spüre ich, dass ich auf dem richtigen Weg bin?
3. **Ergebnis:** Rad mit hervorgehobenen Fokusbereichen, Antworten, Button „PDF herunterladen“, CTA „Standortgespräch buchen“.

Alle Eingaben bleiben im `localStorage` des Browsers (Schlüssel `lebensrad-v1`). Die Seite verschickt nichts und hat kein Backend. Beim nächsten Besuch startet sie mit der Startseite; wer schon Angaben gemacht hat, kann dort weitermachen.

## PDF-Download

Der Button „PDF herunterladen“ baut im Browser einen A4-Report und lädt ihn als `Lebensrad-JJJJ-MM-TT.pdf` herunter:

1. Titelblatt (Navy): „Mein Lebensrad“, Datum, die drei Fokusbereiche
2. Das Rad mit allen 12 Werten, nach Oberbereichen
3. Die drei Fokusbereiche mit „Was fehlt für eine 10“ und „Erster Schritt“, dazu die Antwort auf Frage 4 (lange Antworten brechen automatisch auf weitere Seiten um)
4. Abschlussseite (Navy) mit „Standortgespräch buchen“, im PDF anklickbar

Die PDF-Seiten sind Bilder (aus dem HTML gerendert), der Text im PDF ist daher nicht markierbar. Dafür sieht der Report überall gleich aus.

Die Bibliotheken dafür liegen in `vendor/` (html2canvas 1.4.1, jsPDF 2.5.1, beide MIT-Lizenz). Sie werden erst beim Klick geladen und kommen vom eigenen Server, nicht von einem CDN.

## Sichtbarkeit

Die Seite ist öffentlich erreichbar, aber für Suchmaschinen gesperrt: `<meta name="robots" content="noindex, nofollow">` im `<head>`. Bewusst gibt es keine `robots.txt` mit `Disallow`, denn sonst könnten Suchmaschinen das `noindex` nicht lesen und würden die Adresse unter Umständen trotzdem listen. Die Adresse wird nur im Webinar und in Mails verteilt.

## Design

Farben, Schriften und Abstände folgen dem Design-System „René Sahm“ (Stand 04.12.2026): sieben Markenfarben (`navy`, `petrol`, `mittelblau`, `hellblau`, `kuehlweiss`, `highlight`, `amber`) und sieben Funktionsfarben, als CSS-Variablen in `:root`. `amber` ist nur für CTA-Buttons (Label in `navy`, Versalien), Hervorhebungen auf dunklem Grund laufen über `highlight`, auf hellem über `highlight-ink`.

## Inhalte ändern

- Bereiche und Oberbereiche: `AREAS` und `GROUPS` im Script
- CTA-Link: `#ctaBtn` (aktuell `https://www.renesahm.de/widget/bookings/standort-call`)
- Farben und Schriften: CSS-Variablen in `:root`, übernommen aus dem Design-System René Sahm

## Veröffentlichen mit GitHub Pages

Repository → Settings → Pages → Source: „Deploy from a branch“ → Branch `main`, Ordner `/ (root)` → Save.
