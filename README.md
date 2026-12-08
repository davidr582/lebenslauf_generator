# Lebenslauf Studio

`index.html` per Doppelklick in einem aktuellen Browser öffnen. Keine Installation, kein Server und keine Internetverbindung erforderlich.

1. **Persönliches:** Kontaktdaten und optional ein Bewerbungsfoto. Für das Foto lassen sich Größe, Form (eckig, abgerundet, rund) und Position (links oder rechts) einstellen.
2. **Erfahrung, Ausbildung, Projekte, Kenntnisse:** Jeder Schritt und jedes Feld ist optional. Stationen, Projekte und Zertifikate lassen sich einzeln hinzufügen und entfernen; sie erscheinen in der eingegebenen Reihenfolge. Projekte haben neben Zeitraum und Beschreibung optional Technologien und einen Link. Zertifikate haben Aussteller, Datum, optional „gültig bis“ und einen Nachweis-Link oder eine Zertifikats-ID. Webadressen sind im PDF anklickbar.
3. **Unterschrift:** Wahlweise keine, eine leere Linie zum Unterschreiben von Hand, direkt mit Maus, Finger oder Stift gezeichnet, als hochgeladenes Bild (der weiße Hintergrund wird automatisch entfernt) oder als Schriftzug aus den auf dem Gerät installierten Handschrift-Schriften. Dazu Tintenfarbe, Größe, Ort und Datum (leer = heute).
4. **Layout:** Schriftgröße, Zeilenabstand und Abstände zwischen Abschnitten einstellen, Schnellauswahl „Kompakt / Standard / Großzügig“ sowie die Akzentfarbe. Die Reihenfolge der Abschnitte lässt sich mit ↑/↓ ändern, zum Beispiel Projekte vor die Berufserfahrung. Die Vorschau zeigt die Seite in echter A4-Proportion; gestrichelte Linien markieren, wo ungefähr eine neue Seite beginnt, und oben steht die ungefähre Seitenzahl.
5. **Export:** **HTML herunterladen** erstellt einen eigenständigen Lebenslauf inklusive eingebettetem Foto, Unterschrift und Druckfunktion. **Als PDF speichern** öffnet den Druckdialog des Browsers. Dort „Als PDF speichern“, A4 und deaktivierte Kopf- und Fußzeilen wählen.

Alle Daten werden lokal im Browser verarbeitet. Nur bei aktiviertem „Entwurf auf diesem Gerät speichern“ werden Eingaben im lokalen Browserspeicher behalten. Auf gemeinsam genutzten Geräten diese Option deaktivieren. „Alle Angaben zurücksetzen“ entfernt den Entwurf. Der HTML-Export enthält die eingegebenen persönlichen Daten; er ist ein fertiges Dokument, kein wieder importierbarer Editor-Entwurf.

## Technischer Aufbau

Eine einzelne HTML-Datei mit CSS und JavaScript, ohne Bibliotheken, externe Schriften oder Netzwerkzugriffe. PDF-Ausgabe über die Browser-Druckfunktion mit A4-Druckformatierung (Seitenränder 18 mm). Die Vorschau ist 210 mm breit, nutzt dieselben pt-Schriftgrößen wie der Druck und wird nur optisch skaliert, damit der Seitenumbruch in der Vorschau dem PDF entspricht.

Fotos (PNG, JPEG oder WebP, maximal 10 MB) werden lokal auf maximal 600 Pixel verkleinert und eingebettet. Unterschriften werden immer als zugeschnittenes, transparentes PNG eingebettet, auch der Schriftzug. Dadurch sieht er auf jedem Gerät gleich aus, selbst wenn die Schrift dort nicht installiert ist.
