BECKER WB VIEWER WEBAPP V2.0
==============================

Standalone-WebApp für Wärmebehandlungs-/Loggerdaten mit Einzelanalyse, Mehrfachvergleich
und intelligenter zeitlicher Kurvenausrichtung.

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
- Eigene Referenzmessung auswählbar.
- Gemeinsamer Zoom/Pan und X-/Y-Ausschnitt.
- Punktweise ΔT-Kurve zur Referenz und Referenztoleranzband.
- Vergleichsprojekt (*.wbcompare.json) inklusive Messwert-Snapshot und Einstellungen speicherbar.
- Vergleichsstatistik mit Min/Max/Mittelwert, Spanne, Sollbandzeit, Überschwinger,
  Mittelwertdifferenz, Kanal-Homogenität, verwendeter Ausrichtung und Matching-Qualität.

NEU IN V2.0
-----------
1. AUSRICHTUNG ÜBER TEMPERATUR X
   - Frei vorgegebene Temperatur X dient als gemeinsamer Nullpunkt.
   - Richtung wählbar: steigend, fallend oder automatisch.
   - Die Durchgangszeit wird zwischen zwei gültigen Messpunkten linear interpoliert.
   - So liegen die Kurven ab dem gleichen thermischen Ereignis exakt übereinander.

2. AUTOMATISCHES KURVEN-MATCHING
   - Eine Messung wird als Referenz gewählt.
   - Andere Messungen werden ausschließlich auf der Zeitachse verschoben.
   - Temperaturen werden niemals korrigiert oder vertikal verschoben.
   - Das Matching bewertet Temperaturform, Niveau, Steigungsverlauf und gültige Überlappung.
   - Suchbereich frei einstellbar (Standard ±90 min).
   - Pro Messung wird die erkannte Zeitverschiebung und eine Matching-Qualität in % angezeigt.
   - Messlücken werden bei der Interpolation nicht überbrückt.

3. AUTO-MODUS
   - Je Messung wird automatisch eine sinnvolle Ausrichtung gewählt.
   - Bevorzugt wird ein ausreichend zuverlässiges Kurven-Matching.
   - Falls das Matching die eingestellte Mindestqualität nicht erreicht, werden
     stabiler Sollbereich bzw. Temperatur-X-Anker als Rückfall verwendet.
   - Wenn kein zuverlässiger Anker gefunden wird, bleibt die Messung am Messbeginn.
   - Die tatsächlich verwendete Methode wird direkt bei jeder Messung und in der Statistik angezeigt.

4. SPEICHERN / LADEN
   - Die neuen Einstellungen Temperatur-X-Richtung, Matching-Suchbereich und
     Mindestqualität werden im Vergleichsprojekt gespeichert.
   - V1.9-Vergleichsprojekte bleiben weiterhin ladbar; fehlende V2.0-Einstellungen
     verwenden die Standardwerte der V2.0.

HINWEISE ZUR VERGLEICHSMATHEMATIK
---------------------------------
- Für Temperatur-X und Matching wird zur Ermittlung des Zeitversatzes der Mittelwert
  der für die jeweilige Messung ausgewählten gültigen Kanäle verwendet.
- Im Modus „Alle gewählten Kanäle“ werden danach weiterhin alle einzelnen Kanäle gezeichnet.
- Matching verändert ausschließlich X (Zeit). Ein realer Temperaturversatz bleibt sichtbar.
- ΔT = T(Vergleich) - T(Referenz) am gleichen ausgerichteten Zeitpunkt.
- Zwischen gültigen Nachbarpunkten darf linear interpoliert werden; erkannte Messlücken
  werden weder für Matching noch für ΔT künstlich geschlossen.
- Matching-Qualität ist ein Vergleichsindikator, keine QS-Freigabe.
- Kanal-ΔT in der Statistik = Tmax - Tmin der gleichzeitig gültigen Kanäle einer Messung.
- Keine automatische werkstoffspezifische Gut/Schlecht-Entscheidung.

DATEIEN
-------
index.html             eigentliche WebApp; funktioniert auch direkt lokal
manifest.webmanifest   PWA-Metadaten für gehostete Nutzung
service-worker.js      Offline-Cache bei gehosteter Nutzung
icon-180.png           App-Icon iOS
icon-512.png           PWA-App-Icon
IMPORT_TEST.html       manueller Importtest
CHANGELOG_V2_0.txt     Änderungen dieser Version
CHANGELOG_V1_9.txt     Änderungen der Vorversion

UPDATE
------
Alle Dateien der V2.0 gemeinsam ersetzen. Bei gehosteter PWA nach dem Update ggf.
Seite schließen und erneut öffnen, damit der neue Cache aktiv wird.
