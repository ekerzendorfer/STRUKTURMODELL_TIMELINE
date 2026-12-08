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
