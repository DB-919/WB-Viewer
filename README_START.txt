BECKER WB VIEWER WEBAPP V1.8
==============================

Vollständige Standalone-WebApp für Wärmebehandlungs-/Loggerdaten.

START
-----
1. index.html per Doppelklick im Browser öffnen.
2. TXT/CSV/TSV auswählen oder per Drag & Drop auf die Fläche ziehen.
3. Die Messdaten werden ausschließlich lokal im Browser verarbeitet.

Für iPhone/iPad oder Installation als WebApp:
- Den kompletten Ordner auf einen normalen Webserver bzw. GitHub Pages laden.
- Im Browser öffnen und anschließend „Zum Home-Bildschirm“ verwenden.
- Bei gehosteter Nutzung wird die App nach dem ersten Laden über den Service Worker offline zwischengespeichert.

ENTHALTENE FUNKTIONEN
---------------------
- Import von MN/AT-Logger-TXT sowie TXT/CSV/TSV-Tabellen.
- Neues „Auto Logging“-CSV-Format mit Geräte-Vorspann (SN/FW/Last adjustment), UTF-16 und den Spalten DD-MM-YY / HH:MM:SS.
- CH1 bis CH4 dürfen in jeder beliebigen Kombination belegt sein; nicht belegte Kanäle (z. B. ---) werden ignoriert, ohne Werte zu verschieben.
- Automatische Erkennung von 1 bis 4 belegten Messkanälen.
- Positionsgetreuer Loggerimport: leere Zwischenkanäle verschieben keine Messwerte.
- Unterstützt sämtliche 15 möglichen nichtleeren Kombinationen aus CH1, CH2, CH3 und CH4.
- Automatische Erkennung von UTF-8/UTF-16-Textdateien.
- Kanal ein-/ausblenden und frei benennen.
- Diagramm optional ab definierter Starttemperatur.
- Zeitachse Minuten/Stunden.
- Diagramm in X und Y beschneidbar: X-Start/X-Ende und Y-Min/Y-Max.
- X-Start und X-Ende können zusätzlich direkt im Diagramm angeklickt werden.
- Manuelle Y-Achsen-Grenzen mit echtem Clipping der Kurven am sichtbaren Plotbereich.
- Bis zu 5 Solltemperaturbereiche mit Sollwert ± Toleranz.
- Haltebereich mit Start/Ende und Setzen direkt im Diagramm.
- Kennwerte/Übersicht zum geladenen Verlauf.
- Performante Darstellung großer Messdateien durch Min/Max-Downsampling.
- Export als PNG, SVG und CSV.
- Drucken bzw. PDF über die Browser-Druckfunktion.
- Responsive Darstellung für Desktop, Tablet und Smartphone.
- Komplett lokale Verarbeitung ohne Upload der Messdaten.

DATEIEN
-------
index.html             eigentliche WebApp; funktioniert auch direkt lokal
manifest.webmanifest   PWA-Metadaten für gehostete Nutzung
service-worker.js      Offline-Cache bei gehosteter Nutzung
icon-180.png           App-Icon iOS
icon-512.png           PWA-App-Icon
CHANGELOG_V1_8.txt     Änderungen dieser Version

HINWEIS
-------
Bei direktem Öffnen per file:// funktioniert der Viewer vollständig. PWA-Installation/Service-Worker benötigen aus Browser-Sicherheitsgründen eine HTTP/HTTPS-Bereitstellung.

NEU IN V1.8
-----------
Einzelmessung: Unter dem Diagrammkopf den Modus „Zoom / Bereich aufziehen“ wählen.
Mit Maus oder Finger ein Rechteck ziehen. Bei einer nahezu waagerechten/senkrechten
Bewegung wird nur die entsprechende Achse gezoomt. Zwei Finger in Zoom- oder
Verschieben-Modus ändern beide Achsen. „Verschieben“ bewegt den Ausschnitt,
„Gesamtansicht“ setzt die Grenzen zurück. Im Modus „Messwerte ansehen“
bleiben Tooltip und bisherige Punktwahl verfügbar.

Kurvenvergleich: Oben auf „Kurvenvergleich“ wechseln und bis zu 12 Dateien laden.
Die Einzelmessung kann auch übernommen werden. Je Datei Kanäle und Name wählen.
Im Modus „Gleicher Kanal“ wird nur der ausgewählte CH1–CH4 berücksichtigt;
fehlende Kanäle werden gemeldet, nicht durch andere ersetzt. Mittelwert wird nur
gebildet, wenn alle ausgewählten Kanäle an einem Messzeitpunkt gültig sind.
Ausrichtung: Messbeginn, erste gemeinsame Zieltemperatur, Beginn eines stabilen
Sollbereichs (alle gewählten Kanäle innerhalb Toleranz über Mindestdauer) oder
manuelle Minuten seit Messbeginn. Bei nicht gefundenem Referenzpunkt wird die
Messung ausgeschlossen und eine Meldung angezeigt. Negative Zeiten vor der
Referenz sind möglich. Originalzeiten bleiben erhalten.

Statistik: sichtbarer X-Bereich, optional zusätzlich Haltezeitfenster. Y-Grenzen
wirken ausschließlich grafisch. Mittelwerte sind arithmetische Messpunktmittel.
Zeit im Sollband ist die Summe gültiger benachbarter Intervalle mit beiden
Endpunkten im Band (keine Interpolation, keine Überbrückung von Messlücken).
Kanal-DeltaT: Differenz gleichzeitig gemessener Temperaturen aller ausgewählten
Kanäle. Referenzvergleich: Differenz der Mittelwerte im gemeinsamen Zeitfenster,
keine punktweise Differenzkurve und keine automatische QS-Freigabe.
CSV-Messwerte enthält Originalzeit und relative Zeit; Statistik separat exportierbar.
SVG/PNG enthält Diagramm und Legende; PDF über Browser-Druck inkl. Statistik.
Die Vergleichsauswahl wird beim Neuladen nicht gespeichert.

UPDATE: Alle Dateien der V1.8 gemeinsam ersetzen. Bei gehosteter PWA nach dem
Update ggf. Seite schließen und erneut öffnen, damit der neue Cache aktiv wird.
