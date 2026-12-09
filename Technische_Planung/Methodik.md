# Technische Planung der Mondleuchte

Die [Stückliste](./Stückliste.csv) enthält die Bauteile, Materialien und vorgesehenen Fertigungsverfahren.

## Beschlüsse und Prüfkriterien

| Beschluss | Begründung | Prüfkriterium |
| --- | --- | --- |
| Tragwerk und Deckel getrennt ausführen | Die 19-mm-Bodenplatte nimmt die vier aufgeleimten Rahmenbögen auf. Die Bögen tragen den 3-mm-Deckel. | Die Bögen liegen eben auf der Bodenplatte. Der Deckel sitzt ohne Wippen auf. |
| Leuchtmond bündig einsetzen | Die Oberseiten von Deckel und Mond bilden einen bündigen Übergang. Bei 3 mm Deckelstärke und 2 mm Mondstärke liegt die Mondunterseite nominal 1 mm über der Deckelunterseite. | Auflage im CAD vorsehen. Passung der Öffnung und Höhe der Auflage an einem Probestück prüfen. |
| Sterne als Durchbrüche lasern und gemeinsam mit dem Mond beleuchten | Das LED-Band am oberen Innenrand beleuchtet den transparenten Mond und die Sternlöcher aus derselben Lichtquelle. | LED-Band vor dem Einkleben provisorisch positionieren. Die Sternlöcher sind sichtbar und der Mond leuchtet gleichmässig. |
| Mondphasen mit einem beweglichen Abdeckmond erzeugen | Der schwarze Abdeckmond verändert die sichtbare Leuchtfläche durch Überdeckung. Für die vollständige Abdeckung müssen sich die Mittelpunkte der beiden gleich grossen Scheiben in der geschlossenen Stellung decken. | Drehpunkt, Anlenkung und Endlagen im CAD prüfen. Der Abdeckmond erreicht die vorgesehenen Stellungen und kollidiert auf dem gesamten Stellweg mit keinem benachbarten Bauteil. |

## Arbeitsfolge

1. **CAD für den 3D-Druck.** Beide Mondscheiben modellieren. Die Auflage des Leuchtmonds und den Befestigungspunkt des Abdeckmonds im Zusammenbau festlegen. Druckdateien exportieren und im Slicer vorbereiten.
2. **Laserprogramm für den Deckel.** Aussenkontur, Mondöffnung und Sternmuster als 2D-Schnittdaten erstellen. Mit einem Probeschnitt die Öffnung auf das tatsächliche Druckmass und die Schnittbreite abstimmen.
3. **CNC-Programm für die Rahmenbögen.** Radius, Bogenlänge und Lage der vier Bögen auf der Bodenplatte festlegen. Anschliessend die Fräsbahnen erstellen.
4. **Vormontage und Funktionstest.** Passung, Lichtverteilung und Servobewegung am probeweise zusammengesetzten Aufbau prüfen. Danach die Klebeverbindungen und die Deckelbefestigung ausführen und die Endlagen in der Steuerung einstellen.

## Offene Angaben vor der Fertigungsfreigabe

- **Rahmenbögen.** Radius, Bogenlänge und Position auf der Bodenplatte festlegen.
- **Servoantrieb.** Die Angabe «am Rand zentrisch» lässt offen, wo die Drehachse relativ zum Mittelpunkt des Abdeckmonds liegt. Achslage, Anlenkung und Stellweg festlegen. Diese Geometrie bestimmt die erreichbaren Mondphasen und den benötigten Platz.
- **Elektrik.** LED-Band, Servomodell und genaue Steuerplatine («Pi Nano») bestimmen. Danach die Stromversorgung auf Spannung und Strombedarf der Komponenten abstimmen.
