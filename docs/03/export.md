# 03.02.04 · DWG-Export und Datenaustausch

## DWG-Übersetzer

Für den Export die vorgesehenen 00 KK-DWG-Übersetzer verwenden.

Relevante Einstellungen:

- DWG-Dateiversion: AutoCAD 2018
- Zeichnungseinheit: Meter
- Projektursprung oder Vermessungspunkt
- Ebenen, Stifte und Farben
- Modellbereich und Papierbereich
- Platzierung von Zeichnungen
- Behandlung externer Referenzen
- Nur sichtbare Ebenen

Siehe: [DWG-Übersetzer](index.md#dwg-ubersetzer)

## Modellbereich und Papierbereich

| Bereich                     | Funktion                                                      |
|-----------------------------|---------------------------------------------------------------|
| Modellbereich (Model Space) | Geometrische Zeichnungsinformationen zur weiteren Bearbeitung |
| Papierbereich (Paper Space) | Plandarstellung mit Layout und Plankopf                       |

!!! warning
    Eine korrekte Darstellung im Papierbereich garantiert nicht, dass der Modellbereich ausschließlich die gewünschten Informationen enthält.

## Ausgeblendete Ebenen

Je nach Einstellung des DWG-Übersetzers können auch ausgeblendete Ebenen exportiert werden.

Die Einstellungen zur Übernahme sichtbarer Ebenen überprüfen.

## Externe Referenzen beim Export

Im Archicad-Projekt angehängte XREFs können beim DWG-Export übernommen werden, auch wenn sie im Layout oder Grundriss nicht sichtbar sind.

Je nach Übersetzereinstellung können zusätzliche DWG-Dateien als externe Referenzen erzeugt werden.

Mögliche Folgen:

- Unbeabsichtigte Weitergabe von Fachplanerzeichnungen.
- Zusätzliche Inhalte im Modellbereich.
- Zusätzliche DWG-Dateien im Exportordner.
- Fehlende Referenzen beim Empfänger.
- Unterschiedliche DWG-Dateiversionen innerhalb eines Datenpakets.

Die Dateiversion zusätzlich erzeugter oder mitgelieferter Referenzdateien überprüfen.

!!! danger
    Das Ausblenden einer XREF ist keine Garantie dafür, dass diese beim Export ausgeschlossen wird.
    
    Exportierte Dateien vor der Weitergabe immer auf unerwünschte Referenzen überprüfen.

## Exportvarianten

| Eigenständige DWG                     | DWG mit XREFs                              |
|---------------------------------------|--------------------------------------------|
| Unabhängig von externen Verknüpfungen | Definierte Referenzstruktur                |
| Einfachere Weitergabe                 | Alle benötigten Referenzdateien mitliefern |

!!! tip
    Empfehlung: Eigenständige DWG-Dateien übermitteln, sofern keine Referenzstruktur ausdrücklich vereinbart wurde.

## Export über Publisher-Sets

Für wiederkehrende Datenübergaben Publisher-Sets anstelle von „Sichern unter“ verwenden.

Vorteile:

- Mehrere Dateien mit einem Klick exportieren.
- Einheitliche Dateibenennung.
- Vordefinierte DWG-Übersetzer.
- Vordefinierte Ablagestruktur.
- Reproduzierbare Datenübergaben.

Siehe: [Publisher-Sets](../04.md#publisher-sets)

## Dateigröße

Elementanzahl, komplexe 2D-Symbole, Schraffuren, Bilder, Referenzen und grafische Überschreibungen beeinflussen die Dateigröße. Interne Exporttests zeigen: Grafische Überschreibungen können die Lesbarkeit verbessern, aber größere Dateien erzeugen. Dateigröße allein ist kein Qualitätsmerkmal.

Siehe: [Objektoptimierung](../05.md#objektoptimierung).

## Qualitätskontrolle vor der Weitergabe

Exportierte DWG-Dateien mit DWG TrueView 2026 überprüfen.

- Papierbereich korrekt
- Modellbereich korrekt
- Maßstab und Zeichnungseinheit korrekt
- Koordinaten und Ausrichtung korrekt
- Keine unerwünschten Ebenen oder Inhalte
- Externe Referenzen überprüft
- Benötigte Referenzdateien vorhanden
- DWG-Dateiversion korrekt
- Dateiname und Planstand korrekt

!!! info
    DWG TrueView 2026 steht auf den KK-Arbeitsplätzen zur Verfügung.

## Tipps & Tricks

!!! tip "Tipps & Tricks"

    - Prüfungsordner: DWG-Dateien zunächst in einen leeren Prüfungsordner exportieren. Dadurch lassen sich zusätzlich erzeugte Referenzdateien leichter erkennen.
    - Ebenenkombinationen: Separate Ebenenkombinationen für die Datenübergabe verwenden, um nur die benötigten Planungsinformationen zu exportieren.
    - Publisher-Sets: Wiederkehrende Exporte über Publisher-Sets standardisieren. Dadurch werden Zeit gespart und Fehler durch manuelle Exporte reduziert.


---


!!! note "Screenshot-Platzhalter"
    DWG TrueView – Modellbereich und Papierbereich

