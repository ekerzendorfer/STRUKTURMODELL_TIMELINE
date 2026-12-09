# STRUKTURMODELL_TIMELINE – V0.1 Prüffassung

CHEMIE mit KI – Teil 3. Eigenständige browserbasierte Präsentation für Unterricht, Beamer und Online-Begleitkurs. Noch nicht freigegeben.

## Start
- `index.html` lokal im Browser öffnen; keine Installation, kein Server für die Grundfunktionen.
- Präsentation oder Übersicht, direkte Stationswahl, Zurück/Weiter, Tastatur (Pfeile, Pos1/Ende außerhalb fokussierter Steuerelemente), Beamer-Modus, Druckübersicht.
- Deep links: `index.html#1951`, `index.html#2024` etc.
- 13 Stationen, je Leitfrage, kurze Darstellung, Evidenz, Modellgrenze, aufdeckbare Denkfrage und Quellen.
- 3D-Beispiele laden freiwillig aus RCSB; 3Dmol.js wird erst bei Bedarf per CDN geladen. Bei Netz-/WebGL-Fehler bleibt der externe PDB-Link. Keine eigene KI oder Strukturrechnung.
- 1MBN, 7RSA, 1D3Z, 3J5P, 4PH9 sind experimentelle Referenzdatensätze; nicht alle sind Originaldatensätze des historischen Ereignisses. Für 1D3Z zeigt der Viewer Modell 1. Schemata sind eigene didaktische Grafiken, keine Originalbilder und keine gemessenen Daten.
- Levinthal-Schieberegler: 3^n formale Kombinationen, kein kinetisches Modell.

## Umfang und Abgrenzung
Historische Auswahl, nicht vollständige Chronik. Keine Behauptung, experimentelle Methoden seien durch KI abgelöst. Klassische Computerchemie, KI-Strukturvorhersage und experimentelle Evidenz werden getrennt. Boltz-2-Affinitätsschätzung ist nicht klinische Wirksamkeit. Quellen je Station; historische Bildquellen und Lizenzen können in späteren Fassungen ergänzt werden.

## Abnahme
Siehe docs/ABNAHME_V0.1.md. Keine Änderungen anderer CHEMIE-mit-KI-Repositories. GitHub Pages nach Autorenfreigabe einrichten; main enthält nur Initialisierung.

## V0.2 – historische Quellen und Layout (09.12.2026)

14 Stationen, Hell/Dunkel-Umschaltung mit lokaler Einstellung, Titelumbruch, korrigierte AlphaFold-2-Grafik, historische Bildquellen, freier Kryo-EM-Volltext, CASP-Ersatzlinks, Ausblick 2026+. Bei 1951, 1950er und 1960er optional lokale Bilddateien anzeigen und drehen. Keine Bilder aus Nobelvorträgen oder dem MRC-Archiv werden ohne geklärte Nutzungsrechte ins öffentliche Repository kopiert. Die Bildquellen sind direkt verlinkt; lokale Vorschau nutzt nur temporäre Objekt-URLs. Bei Myoglobin eine platzsparende verlinkte Bildserie. V0.1 bleibt erhalten, main unverändert. Siehe docs/ABNAHME_V0.2.md.

### Praktische Abnahme V0.2 – 09.12.2026

Alle sieben Prüfpunkte bestanden, einschließlich tatsächlicher 3D-Ansichten. Details: [Abnahmeprotokoll](docs/ABNAHME_V0.2.md). Die abgenommene Version bleibt bis zur ausdrücklichen Veröffentlichungsfreigabe im Entwicklungsbranch. Keine weiteren Programmänderungen.
