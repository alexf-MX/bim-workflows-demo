# 03.02.03 · Koordinieren

## DWG als XREF verknüpfen

Diese Methode eignet sich besonders für die regelmäßige Zusammenarbeit und Koordination mit externen Fachplanern.

Vorteile:

- Verknüpfung zur ursprünglichen DWG-Datei.
- Individuelle Steuerung der enthaltenen Ebenen.
- Einbindung in Ebenenkombinationen.
- Gezielte grafische Unterscheidung externer Planungsinformationen.
- Aktualisierung über den XREF-Manager ohne erneute Platzierung.

!!! warning
    Beim Anhängen einer XREF werden externe Attribute, insbesondere Ebenen, in das Archicad-Projekt übernommen.

!!! tip
    XREFs verwenden, wenn die Ebenenstruktur der externen Zeichnung für die eigene Planung und Fachkoordination benötigt wird.

## XREF anhängen

XREF (External Reference) ermöglicht die Verknüpfung externer CAD-Dateien unter Berücksichtigung ihrer Ebenenstruktur.

1. DWG-Datei im vorgesehenen Projektordner ablegen.
2. Grundriss oder Arbeitsblatt öffnen.
3. Ablage → Externe Daten → XREF anhängen auswählen.
4. DWG-Datei und geeigneten DWG-Übersetzer auswählen.
5. Referenztyp festlegen.
6. Referenz anhand des abgestimmten Projektbezugspunkts platzieren.
7. Position, Skalierung und Drehwinkel überprüfen.

!!! info
    Bei einem korrekt abgestimmten Projektbezugspunkt ist keine manuelle Ausrichtung erforderlich.

## Referenztypen

| Typ                   | Funktion                                                            |
|-----------------------|---------------------------------------------------------------------|
| Anhängen (Attachment) | Referenz kann bei weiterer Referenzierung mitgeführt werden.        |
| Überlagern (Overlay)  | Verhindert die Weitergabe der Referenz bei weiterer Referenzierung. |

!!! tip
    Empfehlung: Überlagern verwenden, sofern keine Weitergabe verschachtelter Referenzen erforderlich ist.

!!! warning
    Der Referenztyp allein verhindert nicht die unbeabsichtigte Übernahme einer XREF beim DWG-Export aus Archicad.

## XREF-Manager

| Funktion  | Verwendung                             |
|-----------|----------------------------------------|
| Anhängen  | Neue Referenz hinzufügen               |
| Neu laden | Aktuellen Planstand übernehmen         |
| Nicht laden  | Referenz temporär deaktivieren; Ebenen bleiben erhalten         |
| Lösen     | Referenz und zugehörige XREF-Ebenen entfernen                     |
| Binden    | Zeichnungsinhalte dauerhaft übernehmen |

!!! warning
    Beim Binden geht die aktive Verknüpfung zur Quelldatei verloren.

## Mehrere XREFs organisieren

Fachplanerzeichnungen möglichst getrennt nach Fachdisziplin und Geschoss einbinden.

Beispiele:

- ELT_EG
- HKLS_EG
- Brandschutz_EG
- Bestand_EG

Dadurch können einzelne Referenzen unabhängig voneinander dargestellt und aktualisiert werden.

## XREF aktualisieren

!!! info
    Vorteil: Neue Fachplanerstände können ohne erneutes Platzieren und Ausrichten übernommen werden. Dadurch reduziert sich der Arbeitsaufwand bei regelmäßigen Planlieferungen erheblich.

1. Bisherigen Planstand archivieren.
2. Aktive DWG-Datei unter gleichem Namen und am gleichen Speicherort ersetzen.
3. XREF-Manager öffnen.
4. Referenz auswählen → Neu laden.
5. Änderungen und Position überprüfen.

Bei geändertem Dateinamen oder Speicherort muss die Verknüpfung angepasst bzw. neu erstellt werden.

Bei Verwendung von Nextcloud die vollständige Synchronisierung abwarten.

## Planstände verwalten

Beispiel einer möglichen Ordnerstruktur:

- Archiv/
  - ELT_EG_2026-12-01.dwg
  - ELT_EG_2026-12-07.dwg
- Aktuell/
  - ELT_EG.dwg

Die XREF-Verknüpfung verweist auf die Datei im Ordner Aktuell.

OFFEN: Einheitliche Ordnerstruktur und Dateibenennung abstimmen.

## Ebenen und Darstellung

- Sichtbarkeit über Ebenenkombinationen steuern.
- Eigene und externe Planung grafisch unterscheiden.
- Fachdisziplinen bei Bedarf grafisch unterscheiden.
- Fachplaner bei überflüssigen Ebenen und Inhalten um bereinigte Dateien bitten.

!!! tip
    Nur die tatsächlich benötigten Planungsinformationen übernehmen. Dadurch bleiben Archicad-Projekte übersichtlich und unnötige Datenmengen werden vermieden.

Siehe: [Fachkoordination und Farbzuordnung](../07.md#fachkoordination).

Siehe: [Ebenen und Darstellung](../04.md#ebenen-und-darstellung) · [Fachkoordination](../07.md)

## Tipps & Tricks

!!! tip
    XREFs entladen: Nicht benötigte XREFs temporär entladen.

!!! tip
    Arbeitsblätter: XREFs in unabhängigen Arbeitsblättern organisieren.

!!! tip
    Frühere Planstände: Frühere Planstände temporär als zusätzliche Referenz anhängen.

!!! tip
    Planvergleich: Unterschiedliche Planstände über die Transparentpause vergleichen.



!!! note "Screenshot-Platzhalter"
    XREF-Manager und Ebenenstruktur


Siehe auch: [Issue Management](../06.md#issue-management) · [Planstände](../02.md#dateinamen-versionen-und-freigaben)
