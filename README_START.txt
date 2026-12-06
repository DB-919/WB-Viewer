BECKER WB VIEWER WEBAPP V1.9
==============================

Standalone-WebApp für Wärmebehandlungs-/Loggerdaten mit Einzelanalyse und Mehrfachvergleich.

START
-----
1. index.html per Doppelklick im Browser öffnen.
2. Für eine Einzelanalyse TXT/CSV/TSV auswählen oder per Drag & Drop laden.
3. Für mehrere Messungen oben auf „Kurvenvergleich“ wechseln.
4. Die Messdaten werden ausschließlich lokal im Browser verarbeitet.

Für iPhone/iPad oder Installation als WebApp:
- Den kompletten Ordner auf einen normalen Webserver bzw. GitHub Pages laden.
- Im Browser öffnen und anschließend „Zum Home-Bildschirm“ verwenden.
- Bei gehosteter Nutzung wird die App nach dem ersten Laden über den Service Worker offline zwischengespeichert.

IMPORT / EINZELMESSUNG
----------------------
- Import von MN/AT-Logger-TXT sowie TXT/CSV/TSV-Tabellen.
- „Auto Logging“-CSV mit Geräte-Vorspann, UTF-16 und DD-MM-YY / HH:MM:SS.
- CH1 bis CH4 in sämtlichen 15 nichtleeren Kombinationen; leere Zwischenkanäle verschieben keine Werte.
- Automatische Erkennung von UTF-8/UTF-16.
- Kanäle ein-/ausblenden und frei benennen.
- Diagramm optional ab definierter Starttemperatur.
- Zeitachse Minuten/Stunden.
- Diagramm in X und Y beschneidbar.
- X-Start und X-Ende zusätzlich direkt im Diagramm anklickbar.
- Zoom/Bereich aufziehen, Pan/Verschieben und Zwei-Finger-Zoom.
- Bis zu 5 Solltemperaturbereiche mit Sollwert ± Toleranz.
- Haltebereich mit Start/Ende und Setzen direkt im Diagramm.
- Kennwerte, PNG/SVG/CSV-Export und Drucken/PDF.
- Min/Max-Downsampling für große Messdateien.

KURVENVERGLEICH
---------------
- Bis zu 12 Messdateien gleichzeitig.
- Alle gewählten Kanäle, gleicher Kanal je Messung oder Mittelwert je Messung.
- Messungen/Kanäle einzeln aktivierbar und frei benennbar.
- Zeitliche Ausrichtung nach Messbeginn, erster gemeinsamer Referenztemperatur,
  Beginn eines stabilen Sollbereichs oder manuellem Referenzpunkt.
- Eigene Referenzmessung auswählbar.
- Gemeinsamer Zoom/Pan und X-/Y-Ausschnitt.
- Vergleichsstatistik mit Min/Max/Mittelwert, Spanne, Sollbandzeit,
  Überschwinger, Mittelwertdifferenz und Kanal-Homogenität.

NEU IN V1.9
-----------
1. PUNKTWEISE DIFFERENZKURVE ZUR REFERENZ
   - Separates ΔT-Diagramm in Kelvin unter dem Temperaturvergleich.
   - 0 K entspricht der ausgewählten Referenzkurve.
   - Für jede Vergleichskurve wird der zeitgleiche Referenzwert verwendet.
   - Bei unterschiedlichen Abtastraten wird zwischen zwei gültigen
     Referenzpunkten linear interpoliert.
   - Messlücken werden nicht überbrückt. Liegt der Vergleichszeitpunkt in einer
     Referenzlücke, wird dort kein ΔT-Wert erzeugt.
   - CSV-Export enthält Vergleichstemperatur, Referenztemperatur und ΔT.
   - ΔT-Diagramm separat als PNG/SVG exportierbar.

2. TOLERANZBAND UM DIE TATSÄCHLICHE REFERENZ
   - „Referenzband einblenden“ zeigt Referenzkurve ± frei einstellbarer Toleranz.
   - Das Referenzband ist unabhängig vom bisherigen Solltemperaturband.
   - Im ΔT-Diagramm entspricht das Band dem Bereich -Toleranz bis +Toleranz um 0 K.
   - Bei mehreren Referenzkanälen wird das Band für jede passende Referenzkurve gezeichnet.

3. VERGLEICHSPROJEKT SPEICHERN / LADEN
   - „Vergleich speichern“ erzeugt eine lokale *.wbcompare.json-Datei.
   - Enthalten sind die bereits eingelesenen Messwerte sowie die komplette
     Vergleichskonfiguration: Reihenfolge, Namen, Aktivzustand, Kanalauswahl,
     manueller Referenzpunkt, Kurvenmodus, Ausrichtung, Sollwert/Toleranzen,
     Referenzmessung, Referenzband, ΔT-Anzeige, Ausschnitt und Haltefenster.
   - Ein gespeichertes Projekt kann über „Vergleich laden“ wiederhergestellt werden,
     ohne dass die ursprünglichen Loggerdateien erneut ausgewählt werden müssen.
   - Die Rohdateien selbst werden nicht verändert und nicht hochgeladen. Die
     Projektdatei enthält einen Snapshot der geparsten Messwerte, nicht die exakten
     Original-Dateibytes.

HINWEISE ZUR VERGLEICHSMATHEMATIK
---------------------------------
- Mittelwertkurve: nur wenn alle dafür ausgewählten Kanäle am Messpunkt gültig sind.
- Referenzausrichtung verschiebt ausschließlich die Zeitachse; Messwerte bleiben unverändert.
- ΔT = T(Vergleich) - T(Referenz) am gleichen ausgerichteten Zeitpunkt.
- Kanal-ΔT in der Statistik = Tmax - Tmin der gleichzeitig gültigen Kanäle einer Messung.
- „Δ Ø zur Ref.“ in der Statistik ist weiterhin der Unterschied der arithmetischen
  Kurvenmittelwerte im gemeinsamen Statistikfenster und ist nicht identisch mit der
  punktweisen ΔT-Kurve.
- Keine automatische QS-Freigabe oder werkstoffspezifische Gut/Schlecht-Entscheidung.

DATEIEN
-------
index.html             eigentliche WebApp; funktioniert auch direkt lokal
manifest.webmanifest   PWA-Metadaten für gehostete Nutzung
service-worker.js      Offline-Cache bei gehosteter Nutzung
icon-180.png           App-Icon iOS
icon-512.png           PWA-App-Icon
IMPORT_TEST.html       manueller Importtest
CHANGELOG_V1_9.txt     Änderungen dieser Version

HINWEIS
-------
Bei direktem Öffnen per file:// funktioniert der Viewer vollständig. PWA-Installation/
Service-Worker benötigen aus Browser-Sicherheitsgründen eine HTTP/HTTPS-Bereitstellung.

UPDATE
------
Alle Dateien der V1.9 gemeinsam ersetzen. Bei gehosteter PWA nach dem Update ggf.
Seite schließen und erneut öffnen, damit der neue Cache aktiv wird.
