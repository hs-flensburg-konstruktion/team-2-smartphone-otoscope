# Anforderungsliste für das Smartphone-Otoskop

**Team 2 · Konstruktion 3 · Hochschule Flensburg**

Das handgeführte Otoskop verbindet Endoskopkamera, Beleuchtung, Kamerakabel, Controller und Smartphone. Es soll den Gehörgang digital sichtbar machen und die Aufnahme und Speicherung von Fotos und Videos auf dem Smartphone ermöglichen.

## Muss-Anforderungen

| ID | Bereich | Anforderung und Prüfkriterium |
|---|---|---|
| A-01 | Ohrtrichter | Gängige medizinische Einweg-Ohrtrichter lassen sich über eine Standard-Klemmaufnahme sicher befestigen und wechseln. Konkrete Referenztrichter für die Passprobe festlegen. |
| A-02 | Schnittstelle Kopf–Griff | Optikkopf und Griff sind für die Wartung trennbar. Eine formschlüssige Schnappverbindung sichert den Kopf ohne zusätzliche Bolzen. |
| A-03 | Sensorfühler | Für den kompakten Sensorfühler nennt die aktualisierte Liste maximal **120 × 30 × 30 mm**. Messgrenzen des Fühlers vor der Maßprüfung festlegen. |
| A-04 | Einhandbedienung | Der Griff liegt sicher, rutschfest und bequem in einer Hand. Das Otoskop lässt sich mit einer Hand führen und bedienen. Smartphone, Controller und Kabel lassen die Griffzone und die Sicht auf den Untersuchungsbereich frei. |
| A-05 | Gewicht und Balance | Das Otoskop wiegt **höchstens 300 g ohne Smartphone**. Kamera, Controller und Kabel bei der Wägung mit erfassen. Der Schwerpunkt liegt möglichst nahe an der Griffachse, damit das Gerät ausgewogen in der Hand liegt. |
| A-06 | Smartphoneaufnahme | Das Smartphone sitzt sicher und lässt sich während der Nutzung ablesen und bedienen. Die Aufnahme soll unterschiedliche Gerätegrößen mit und ohne Hülle abdecken. Den Größenbereich durch Passproben festlegen. |
| A-07 | Kamera und Bild | Das Endoskop-Kameramodul hat maximal **Ø 5,0 mm**. Die Aufnahme fixiert das Modul und ermöglicht eine klare, vergrößerte Sicht. |
| A-08 | Beleuchtung | Eine weiße Ring-LED leuchtet das Sichtfeld aus und lässt sich steuern. Helligkeit und Lichtfarbe bleiben während des Betriebs stabil. Die Funktionsstruktur nennt **mindestens 50 lx**. Messabstand und erlaubte Abweichungen sind offen. |
| A-09 | Strom und Daten | Das Smartphone versorgt Kamera und Beleuchtung direkt über USB. Das Livebild wird kabelgebunden über USB übertragen und steht nach dem Anstecken per Plug and Play zur Verfügung. |
| A-10 | App und Medien | Die App zeigt das Livebild an und ermöglicht Aufnahme und Speicherung von Fotos und Videos. |
| A-11 | Kabelaufnahme | Die Konstruktion nimmt das vollständige **5 m lange Kabel mit Ø 4,2 mm** kompakt und geordnet auf, einschließlich der freien Anschlusslängen. **Ø 20 mm Wickelinnendurchmesser** ist für die Wicklung vorgegeben. Mit dem Originalkabel auf Quetschungen, Knicke und Zug an den Steckern prüfen. |
| A-12 | Kabelführung | Ein Kabelende führt zum Kamerakopf, das andere zum Controller im Griffbereich. Das Kabel lässt sich einlegen und entnehmen, ohne es zu beschädigen. Die Übergänge schützen das Kabel vor Abknicken und die Anschlüsse vor Zug. |
| A-13 | Controller | Der Controller sitzt sicher im Griffbereich. Bedienelemente und Anschlüsse bleiben bei der vorgesehenen Griffhaltung nutzbar und für Wartung und Montage zugänglich. |
| A-14 | Mechanische Belastbarkeit | Die Konstruktion trägt das Gewicht aller Komponenten und hält den üblichen Handhabungskräften stand. Kopf, Griff, Kassette, Controller und Smartphone bleiben gegen Lösen, Verdrehen und Verrutschen gesichert. Zusätzlich fordert die aktualisierte Liste Sturzsicherheit aus **2 m Höhe**. |
| A-15 | Umgebung | Das Gerät funktioniert bei **10–45 °C**. Für den Schutz vor Fremdkörpern und Tropfwasser ist mindestens **IP42** gefordert. Die Geltungsgrenze der Schutzart bei offener Kassette ist festzulegen. |
| A-16 | Werkstoffbeständigkeit | UV-stabilisiertes Filament schützt das Polymer vor Versprödung. Relevante Oberflächen sind gegen die vorgesehenen alkohol- und methanolhaltigen Mittel beständig. Prüfmittel, Konzentrationen und Einwirkzeiten festlegen. |
| A-17 | Hygiene und Wartung | Für Reinigung und Wartung lässt sich das Gerät leicht zerlegen und wieder montieren. Kamera, Kabel und Controller sind zugänglich. |
| A-18 | Herstellung und Montage | Die Bauteile lassen sich mit einem üblichen FDM-Drucker im FabLab zuverlässig und reproduzierbar herstellen. Die aktualisierte Liste nennt **PETG oder PLA**. Passungen sichern die Funktion nach dem Druck. Der Aufbau kommt ohne zusätzliche Schrauben, Normteile oder Klebstoff für die Fügeverbindungen aus. |
| A-19 | Projektdokumentation | Im Repository stehen die CAD-Daten im STEP-Format, eine Stückliste und eine Montageanleitung zur Verfügung. |

## Wünsche

| ID | Bereich | Ziel |
|---|---|---|
| W-01 | Kompaktheit | Den Aufbau kompakt halten und die Zahl der Teile und beweglichen Verbindungen gering halten. |
| W-02 | Fertigungsaufwand | Druckzeit, Materialbedarf und Nachbearbeitung gering halten. |
| W-03 | Reinigungsgerechte Geometrie | Glatte, gut zugängliche Flächen und nach Möglichkeit Radien von **mindestens 1 mm** vorsehen, um Schmutzfallen zu reduzieren. |
| W-04 | Kreislauffähigkeit | Wenn möglich recyclingfähigen Kunststoff einsetzen. |
| W-05 | Kosten | Ein Komponentenbudget von **bis zu 20 €** anstreben. Die zum Budget gehörenden Komponenten festlegen. |

## Vorgaben für die Griff- und Kassettenvariante

| Bauteil | Vorgabe |
|---|---|
| Grundgriff | **Ø 40 mm außen und 130 mm Länge** für die Handzone. |
| Wicklung | Zwei Kabellagen innerhalb des Griffs auf einem Kern mit **Ø 20 mm**. Im unteren Bereich sind zusätzliche Wickellagen zulässig. |
| Kassette | Von unten in den Griff einsteckbar und herausnehmbar. Eine offene Bauweise ist zulässig. |

Der CAD-Prototyp V13 modelliert eine offene Kassette mit **Ø 75 × 34 mm** und drei zusätzlichen Wickellagen unter dem Griff. Diese Maße und die Zahl der unteren Lagen sind Konstruktionswerte des Prototyps. Für die Funktionsprüfung muss der gesamte Kabelweg einschließlich der Übergänge und Anschlüsse mit dem realen Kabel aufgebaut werden.

## Offene Entscheidungen und Nachweise

- **Abmessungen und Gewicht:** Klären, worauf sich die frühere Fühlergrenze **120 × 30 × 30 mm** genau bezieht. Zulässige Gesamtabmessungen und Gewichtsgrenze des fertig bestückten Geräts mit Smartphone festlegen. Die ältere Markdown-Liste nennt **200–300 g**. Für das Otoskop ohne Smartphone gilt die präzisere Obergrenze aus der aktualisierten Liste.
- **Kompatibilität:** Unterstützte Smartphone-Maße einschließlich Hülle, USB-Anschlüsse und App-Plattformen sowie geeignete Einweg-Ohrtrichter festlegen.
- **Kabel und Montage:** Die vollen 5 m mit Originalkabel, Steckern und Controller einbauen. Freie Anschlusslängen, Biegeradien an den Übergängen, Einschub, Entriegelung und Entnahme im Versuch überprüfen.
- **Mechanik:** Prüfkräfte für Halterung und Rastungen, Anzahl der Steckzyklen und Aufbau der 2-m-Sturzprüfung festlegen. Griffwand, Drucktoleranzen und Haltekraft am gedruckten Prototyp prüfen.
- **Optik und Umgebung:** Messbedingungen für 50 lx, Geltungsbereich von IP42 sowie Mittel und Verfahren für die Reinigung und Materialprüfung festlegen.

## Grundlagen

- Prioritäten und Grenzwerte stammen vorrangig aus der [aktualisierten Anforderungsliste](Aktu.Anforderungsliste.docx). Die dort festgelegte USB-Versorgung und -Datenübertragung ersetzen den früheren Ansatz mit Bluetooth und fünf Stunden Akkulaufzeit. **20 € als Wunsch** ersetzt die frühere Budgetforderung von **12 €**. PETG und PLA sind die aktuellen Materialoptionen. [Erste Anforderungsliste](Anforderungsliste_Otoskop_Gruppe_2.docx)
- Die Funktionsstruktur ergänzt Bildspeicherung, Vergrößerung, Beleuchtungssteuerung und den Beleuchtungswert. [Funktionsstruktur](../Funktionsstruktur.docx)
- Die Maße und Wickellagen der Griffvariante stammen aus der anschließenden Konstruktionsabstimmung. Der Projektstand dokumentiert die vorherigen Konzepte, Bauteile und Druckversuche. [Projektstand](../projektstand.md)
- Gestaltungsreferenz für die Smartphoneaufnahme. [Bike Phone Mount](https://vedanshblog.netlify.app/bike-phone-mount/)
