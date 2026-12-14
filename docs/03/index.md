# 03.01 · Grundlagen

## Arten externer Planungsinformationen

| Planungsinformationen           | Dateiformate                          |
|---------------------------------|---------------------------------------|
| 2D-Planungsgrundlagen (Non-BIM) | PDF, DWG, DXF, Bilddateien            |
| Punktwolken                     | E57, XYZ                              |
| BIM-Modelle                     | IFC, PLN, PLA, RVT                    |
| Weitere Informationen           | XLSX, CSV, technische Dokumentationen |

## Grundprinzipien

- Originaldateien unverändert archivieren.
- Externe Informationen vor der Verwendung überprüfen.
- Verknüpfen statt kopieren.
- Eigene und externe Planungsinformationen getrennt halten.
- Gemeinsame Projektbezugspunkte abstimmen.
- Aktuelle Planstände sicherstellen.

Siehe: [Projektstart und Datenorganisation](../02.md)



!!! note "Screenshot-Platzhalter"
    Übersicht externer Planungsinformationen



---

## 03.02 · Interoperabilität mit Non-BIM-Dateien

Ziel: Ein zuverlässiger digitaler Informationsaustausch mit Projektbeteiligten, die nicht modellbasiert arbeiten.

### Informationsanforderungen und Austauschregeln

| Anforderung        | KK                                                                                                  |
|--------------------|------------------------------------------------------------------------------------------------------------|
| Dateiformat        | PDF, DWG, DXF, Bilddateien                                                                                 |
| DWG-Dateiversion   | AutoCAD 2018 für ausgehende Dateien                                                                        |
| Zeichnungseinheit  | Meter (m). Bei eingehenden Dateien die jeweilige Einheit berücksichtigen.                                  |
| Koordinaten        | Gemeinsamen Projektbezugspunkt abstimmen: Projektursprung oder Vermessungspunkt.                           |
| Ausrichtung        | Einheitliche Gebäudeausrichtung                                                                            |
| Geschosszuordnung  | Eindeutige Geschossbezeichnung                                                                             |
| Ebenen und Inhalte | **Nur** benötigte fachplanerspezifische Informationen übermitteln.                                         |
| Dateibenennung     | **OFFEN – abzustimmen**                                                                                    |
| Planstand          | **OFFEN – Konvention definieren**                                                                          |
| Informationsstatus | **OFFEN – abzustimmen**                                                                                    |
| Externe Referenzen | Bewusst mitliefern, binden oder ausschließen.                                                              |
| Austauschplattform | Aktuell E-Mail. **Perspektivisch Nextcloud als gemeinsame Datenumgebung (CDE – Common Data Environment).** |

!!! info
    Fachplaner sollten nur die für unsere Planung relevanten Inhalte liefern. Bereits vorhandene Planungsgrundlagen, beispielsweise unsere eigenen Wände, müssen nicht erneut übermittelt werden.

[Richtlinie zum digitalen Planungs- und Datenaustausch](../06.md#datenaustausch)

### Verwaltung externer Planungsinformationen

- Eingegangen: Noch nicht geprüft.
- Geprüft: Zur vorgesehenen Verwendung freigegeben.
- Archiviert: Nicht mehr aktueller Planstand.

Neue Dateien erst nach Prüfung als aktive Planungsgrundlage übernehmen.

Siehe: [Projektstart und Datenorganisation](../02.md)


## Einbindungsmethode auswählen

| Methode | Verwendung |
|---|---|
| [Referenzieren](referenzieren.md) | Externe Zeichnung |
| [Integrieren](integrieren.md) | Bearbeitbare Elemente |
| [Koordinieren](koordinieren.md) | XREF |
| [DWG-Export](export.md) | Datenübergabe |


!!! note "Screenshot-Platzhalter"
    Diagramm: Referenzieren · Integrieren · Koordinieren

## DWG-Übersetzer

Für den Import und Export von DWG-Dateien in Metern steht der KK-Übersetzer 00 zur Verfügung.

!!! danger
    Den Standardübersetzer 00 nicht verändern.
    
    Bei abweichenden Projektanforderungen den Übersetzer duplizieren und projektspezifisch anpassen.



!!! note "Screenshot-Platzhalter"
    Zentraler Speicherort des DWG-Übersetzers (anonymisiert)


!!! note "Creative Drop"
    Video folgt – Externe Planungsinformationen.
