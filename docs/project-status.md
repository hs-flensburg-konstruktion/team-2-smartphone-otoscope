# Smartphone-Otoskop – Projektstatus und Entwicklungslog

Team 2 hat ein kompaktes Smartphone-Otoskop entwickelt. [Anforderungsliste](requirements/requirements.md) · [Funktionsstruktur](functional-structure.docx)

## Funktionsweise

Das Smartphone versorgt die USB-Kamera und ihre LEDs mit Strom und zeigt das Livebild an. Vor dem Einschieben richtet man die Kamera im Livebild an einer waagerechten Kante aus. Die beiden Hälften des Kamerahalters nehmen die Kamera auf und führen das Kabel im Bogen zum Wickelkern. Vor der Kamera sitzt der austauschbare Ohrtrichter.

Das 5 m lange Originalkabel liegt aufgewickelt im Griff. Der Bajonettverschluss verbindet die Griffhülse mit dem Wickelkern. Das Bedienteil sitzt außen an der Griffhülse. Die Handyhalterung wird von hinten in die beiden Führungen eingeschoben. Mit dem Knauf lässt sich das Smartphone zwischen der festen Backe und dem Schieber einspannen.

[Montage mit Video](../assembly/) · [Druckanleitung](druck.md) · [Stückliste](bom.md)

## Konstruktionsentscheidungen

### Griff und Kabeltrommel

| Stand | Entscheidung und Grund |
| --- | --- |
| V1 – Runder Griff | Der erste Entwurf diente zur Erprobung der Grundform. Beim Versuch, das Kabel zu kürzen, ließen sich die feinen Adern nur schwer löten. Deshalb blieb das Originalkabel für die weiteren Entwürfe ungekürzt. |
| V2 – Offene Trommel | Die Trommel unten am Griff nahm die überschüssige Kabellänge auf. Die Wicklung war zugänglich, lag aber offen. |
| V3 – Aufgeklipste Hülle | Eine abnehmbare Hülle deckte die Wicklung ab und ließ sich für den Zugang zum Kabel lösen. |
| V4 – Bajonettverschluss | Eine kurze Drehung verriegelt die Hülse. Zum Austausch der Kamera lässt sich der Wickelkern wieder entnehmen, ohne das Kabel zu trennen. |

### Kamerahalter und Smartphone

Der erste Kamerahalter (V1) bildete die benötigte Form ab. Bei V2 stand die Druckbarkeit im Vordergrund. Für V3 verkleinerten wir den Halter, damit er besser in den Griff passt. Die zwei Hälften lassen sich mit offenen Kabelkanälen nach oben drucken. Bei der Montage kann man das Kabel direkt einlegen.

Die Handyhalterung sitzt auf zwei Schienen. Dadurch lässt sie sich unabhängig vom Kameramodul abnehmen. Der Schieber passt die Klemmweite an das Smartphone an.

## Funktionstest und nächste Version

**Ergebnis des Teamtests:** Im Teamtest funktionierte der aufgebaute Prototyp wie vorgesehen. Die Maxpow-Kamera lieferte ein Livebild. Der DocCheck-Guck-Ohrtrichter mit 4 mm Öffnung passte auf die Aufnahme. Die alternative Vorth-Kamera wurde noch nicht getestet.

Der Funktionstest gibt noch keinen Aufschluss über die Lebensdauer des Kabels. Ein externer Nutzertest ist bislang nicht dokumentiert.

| Geplante Änderung | Ziel und Prüfung am nächsten Prototyp |
| --- | --- |
| Bedienteil an der Kabeltrommel statt an der Griffhülse befestigen | Trommel und Bedienteil sollen sich gemeinsam entnehmen lassen. Beim Einsetzen und Herausnehmen prüfen, ob das Kabel locker bleibt. Im montierten Zustand müssen die Tasten erreichbar sein. |
| Kabelführung überarbeiten | Das Risiko eines Kabelbruchs durch enge Biegungen und Zug reduzieren. Die Übergänge am Kamerahalter und am Bedienteil verrunden und die Zugentlastung prüfen. Nach wiederholter Montage auf Knicke, Quetschstellen und Zug an den Anschlüssen achten. |

## Arbeitsaufteilung

### Julian ([Ju111an](https://github.com/Ju111an))

- Griff und Kabeltrommel bis zum Bajonettverschluss weiterentwickelt. Das Kürzen des Kabels erprobt und die Lösung mit ungekürztem Originalkabel umgesetzt.
- Kamerahalter für den Druck und den Einbau in den Griff überarbeitet. Prototypen gedruckt und montiert.
- Die finalen Komponenten in SolidCraft zur [Gesamtbaugruppe](../assembly/) zusammengeführt, die Einbaurichtung der Handyhalterung korrigiert und STEP- und STL-Dateien bereitgestellt.
- Das 3MF-Druckprojekt, die Druckanleitung mit Slicer-Bildern, die Stückliste und die Montageanleitung mit Video erstellt.
- Die Projektdateien auf GitHub strukturiert, ältere Stände archiviert und die Lizenzhinweise zusammengeführt.

Aktham Taoufik Saadi:
- Anforderungsliste erstellt
- Funktionsstrucktur erstellt
- Erster Entwurf von dem griff Erstellt
- Zweiter Entwurf Ergonomischer und mit neuem Design
- Anforderungsliste und Funktionsstruktur auf Englisch übersetzt

### Paul Wilde ([PaulderPaul](https://github.com/PaulderPaul))
* Prototyping/CAD modelling ([Modelle](../archive/source_files/versions_by_PaulderPaul))
  * Handyhalterung Prototyp
  * Prototyp für Griff und Kabelhalterung
* [Phone Holder](../source_files/phone_holder/) Anpassung
* Ideenfindung
* An Allgemeiner GitHub-Struktur mitgearbeitet
* Archive [source_files](../archive/source_files/) sortiert und aufgeräumt
* Erste Version vom [License text](../README.md) geschriben

## Frühere Konzepte und Beschaffung

Die folgenden Angaben dokumentieren die Konzeptphase. Für den Nachbau gilt die [aktuelle Stückliste](bom.md).

- **Konzept 1** hat einen kompakten Kopf mit fester Klemmung, Kabelführung und Knickschutz.
- **Konzept 2** hat einen abnehmbaren Kopf mit separatem Griff, Adapterhülse und Kameraeinsatz.

### Bauteile und Beschaffung

| Konzept | Teile für den 3D-Druck |
|---|---|
| 1 | Kopf, Kabelführung, Sicherung |
| 2 | Ohrtrichter, Kopfgehäuse, Griff, Kameraeinsatz |

Beschafft wurden eine USB-Endoskopkamera und zwei Typen Einweg-Ohrtrichter. [Kamera](https://www.amazon.de/dp/B07R6PPGQY) · [GUCK](https://www.doccheckshop.de/p/100167-3-einweg-ohrtrichter-guck/) · [Standard](https://www.doccheckshop.de/p/103157-0-einmal-trichter/)

## Wochenlog

Die Einträge beruhen auf dem Vorlesungsplan und den Projektunterlagen.

### 15. Dezember 2026 – Finaler Stand

- Griff V4 und Kamerahalter V3 in der Gesamtbaugruppe dokumentiert. Die Klemmbacken zeigen von der Kameraspitze weg.
- Druckprojekt, Montagevideo und Stückliste veröffentlicht. Die Befestigung des Bedienteils und die Kabelführung als nächste Arbeitspunkte festgehalten.

### 8. Dezember 2026 – Repository und Dokumentation

- Projektdateien ins Team-Repository übernommen. Am 9. Dezember Doku übersetzt und Altstände archiviert. [README](../README.md) · [Archiv](../archive/README.md)
- Anforderungen gebündelt und USB-Anbindung sowie Kassette mit zwei Wickellagen im Griff dokumentiert. [Anforderungsliste](requirements/requirements.md)
- Als Nächstes Biegeradien, Einschub und Entnahme mit dem 5-m-Kabel prüfen.
- Anforderungsliste und Funktionsstruktur auf Englisch übersetzt
### 1. Dezember 2026 – Abgabe und Nutzertest

- Englische README, CAD und STEP, Stückliste und Montageanleitung für die Abgabe eingeplant.
- Externen Nutzertest zu Griff, Kabel und Livebild vorgesehen.
- Zweiter Entwurf Ergonomischer und mit neuem Design
### 24. November 2026 – Passung und Druck

- Im FabLab standen Passung von Handyhalter und Kameraeinsatz sowie der Halt der Rastungen im Fokus.
- Für den nächsten Druck Spiel, Ausrichtung und wiederholbare Montage einplanen.

### 17. November 2026 – Griff und Kabelführung

- Griff leichter auslegen und gegen Biegung und Verdrehung stabil halten.
- Kabelauslass mit sanftem Bogen und Zugentlastung vorsehen.
### 10. November 2026 – CAD

- Fügestellen und Schnapphaken vorgesehen.
- Handyhalter mit Führungsschiene, Reibklemmung, Aussparungen und Neigung ausgearbeitet.
- Ergonomie des ersten Entwurfs überarbeitet.
### 3. November 2026 – Erste Druckergebnisse

- Beim ersten Druck von Konzept 2 Passungsprobleme erkannt. CAD-Korrekturen vorgesehen.
- Erstdruck von Konzept 1 für den Griff- und Kabelführungstest geplant.
- Danach Anforderungen und Funktionsstruktur schärfen, beide Konzepte montieren und vergleichen.

### 27. Oktober 2026 – Prototypenreview

- Review zu Passungen, Rastungen und Zerlegen des Gehäuses.
- Bauraum für USB-Endoskop und Kabel im CAD prüfen.
- Ersten Griffentwurf erstellt.
### 20. Oktober 2026 – Schraubenlose Montage

- Schnappverbindungen für den Zugang zu Kopf und Kamera vorgesehen.
- Passprobe mit Gehäuse, Kameraeinsatz und Originalteilen eingeplant.

### 13. Oktober 2026 – Arztgespräch und erste Entwürfe
- Funktionsstruktur erstellt.
- Fragen zur Einhandbedienung, Reinigung und Bildanzeige fürs Arztgespräch.
- CAD-Entwürfe und Bestellliste für Kamera und Ohrtrichter als nächste Aufgaben festgehalten.

### 6. Oktober 2026 – Anforderungen und Funktionen
- Anforderungsliste erstellt
- Anforderungen an Bedienung, Bild, Ohrtrichteraufnahme und Druckbarkeit gesammelt.
- Beleuchtung, Sicht und Bildübertragung als Teilfunktionen vorgesehen. [Funktionsstruktur](functional-structure.docx)

### 29. September 2026 – Bauraum und CAD

- Platzbedarf für Kamera und Kabel sowie Wandstärken und Überhänge als Prüfpunkte notiert.

### 22. September 2026 – Projektstart

- Open-Hardware-Ansatz und Projektauftrag vorgestellt.
- Digitales Upgrade mit Kamera, Smartphone und bestehender Ohrtrichteraufnahme als Aufgabe umrissen.
