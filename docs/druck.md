# Druckanleitung für den Snapmaker U1

[3MF-Projekt herunterladen](../source_files/Otoscope_U1_PETG.3mf) · [Stückliste](bom.md) · [Montage](../assembly/)

## Projekt laden

1. Lade die 3MF über **Download raw file** herunter. Öffne sie in **Snapmaker Orca** als vollständiges Projekt. Beim reinen Geometrieimport fehlen die Druckeinstellungen.
2. Übernimm die Projekteinstellungen, falls der Slicer nachfragt. Wähle die tatsächlich eingelegte PETG-Spule und prüfe die Druckplatte. Ein späterer Profilwechsel kann Einstellungen zurücksetzen.
3. Vergleiche die folgenden Werte mit dem geladenen Projekt. Falls ein Wert abweicht, korrigiere ihn vor dem Slicen. Speichere eigene Änderungen als neues 3MF-Projekt.

## Sollwerte

Die Werte beschreiben dieses Projekt für eine 0,4-mm-Düse. Prüfe, ob die Temperaturen zu deiner PETG-Spule passen.

| Einstellung | Wert |
| --- | --- |
| Drucker und Düse | Snapmaker U1, 0,4 mm |
| Prozess | 0.20mm Standard @Snapmaker U1 (0.4 nozzle) mit den folgenden Änderungen |
| Material | Generic PETG @U1 0.4 nozzle, 1,75 mm, ein Filament für Bauteile und Stützen |
| Druckplatte | Textured PEI Plate |
| Düse / Bett | 255 °C / 80 °C ab der ersten Schicht |
| Maximaler Volumenstrom | 10 mm³/s |
| Schichthöhe / erste Schicht | 0,20 mm / 0,20 mm |
| Wandschleifen | 4 |
| Deckschichten oben / unten | 6 / 5 |
| Füllung | 20 % Gyroid |
| Außenwand / Innenwand | 50 / 90 mm/s |
| Elefantenfuß-Kompensation | 0,15 mm |
| Brim | **Auto**, Objektabstand 0,20 mm. Das gespeicherte Breitenfeld beträgt 4 mm. Die Automatik entscheidet je Bauteil. |
| Stützen | **Ein · Tree (auto) · Stil Default · Threshold angle 25°** |
| Nur auf Druckplatte | Ein |
| Abstand zur Stütze in Z oben / unten | 0,24 / 0,16 mm |
| Abstand zur Stütze in XY | 0,40 mm |
| Interface oben / unten | 3 / 2 Schichten, jeweils 0,50 mm Abstand zwischen den Linien |
| Prime Tower | Aus |

## Eine Platte mit sieben Einzelteilen

Drucke jedes Teil einmal bei 100 % Maßstab. Die Gesamtbaugruppe und die Kamerareferenzmodelle dienen der Ansicht und gehören nicht auf die Druckplatte.

| Teil | Ausrichtung |
| --- | --- |
| Grip Sleeve und Cable Spool | Aufrecht, breite Bodenfläche unten |
| Camera Mount Left und Right | Flache Außenseite unten, Kabelkanäle offen nach oben |
| Phone Clamp Base | Liegend auf der breiten Rückseite |
| Sliding Jaw | Flache Stirnseite unten wie im Projekt |
| Adjustment Knob | Flache Seite unten, Gewindeachse senkrecht |

## Vorschau und Nacharbeit

Beim Testschnitt mit Snapmaker Orca wurde G-Code erzeugt. Das Protokoll meldete fehlende Systemprofilverweise sowie Probleme bei der Berechnung der Ausschlussflächen und möglicher Stützpositionen. Ein physischer Testdruck dieser Datei steht aus.

- Prüfe in der ersten Schicht die sieben Auflageflächen, den automatisch erzeugten Brim und den Abstand zu gesperrten Druckbettbereichen.
- Blättere durch die Stützschichten. Kontrolliere besonders die Überhänge der Griffhülse und der Klemme. Prüfe, ob die Stützen vom Druckbett aus erreichbar und später entfernbar sind. Bei ungestützten Bereichen oder Kollisionen die Ausrichtung anpassen und erneut slicen.
- Entferne nach dem Abkühlen Brim und Stützen. Prüfe Kabelkanäle, Gewinde, Schiebeführungen und Bajonett auf Reste. Teste die Passung ohne Kamera und Smartphone.

Für die Druckteile gelten die [Lizenzhinweise der Baugruppen](../source_files/README.md#licence-and-use-restrictions).
