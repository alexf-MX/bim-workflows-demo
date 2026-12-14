# 03.02.01 · Referenzieren

PDF- und Bilddateien dienen als Bestandspläne, Aufmaßpläne, Fachplanerzeichnungen oder visuelle Referenzen.

## Externe Zeichnungen platzieren

1. Datei im vorgesehenen Projektordner ablegen.
2. Grundriss oder Arbeitsblatt öffnen.
3. Ablage → Externe Daten → Externe Zeichnung platzieren auswählen.
4. Datei und gegebenenfalls PDF-Seite auswählen.
5. Zeichnung platzieren.
6. Zeichnung einer geeigneten Ebene zuweisen.
7. Maßstab, Position und Ausrichtung überprüfen.

!!! info
    KK-Vorlage: Für externe Zeichnungen steht die Ebene Import zur Verfügung. Bei Bedarf können projektspezifische Ebenen, Ebenenkombinationen und Grafische Überschreibungsregeln definiert werden.

!!! warning
    Dateien nicht direkt aus E-Mail-Anhängen oder temporären Download-Ordnern platzieren.

!!! warning
    Dateien verknüpfen statt per Copy & Paste einfügen. Dadurch bleiben die Verbindung zur Quelldatei und die Aktualisierungsmöglichkeiten erhalten.

!!! warning
    Zeichnungen möglichst nicht in 2D-Elemente zerlegen. Die Verknüpfung geht verloren und zahlreiche zusätzliche Elemente können entstehen.

!!! tip
    Falls eine Zerlegung erforderlich ist, diese vorzugsweise in einer separaten Archicad-Datei durchführen und nur die benötigten Elemente übernehmen.

Siehe: [Ebenen und Darstellung](../04.md#ebenen-und-darstellung)

## Platzierung im Grundriss oder Arbeitsblatt

| Grundriss                                    | Arbeitsblatt                                       |
|----------------------------------------------|----------------------------------------------------|
| Direkte Überlagerung mit der eigenen Planung | Getrennte Organisation externer Informationen      |
| Sichtbarkeit über Ebenenkombinationen        | Darstellung über Transparentpause                  |
| Zusätzliche Zeichnungselemente im Grundriss  | Keine zusätzlichen Zeichnungselemente im Grundriss |

!!! tip
    Empfehlung: Umfangreiche Bestandspläne in unabhängigen Arbeitsblättern organisieren und bei Bedarf als Transparentpause einblenden.

Siehe: [Arbeitsblätter und Transparentpause](../04.md#arbeitsblatter-und-transparentpause)

## Maßstab überprüfen und korrigieren

1. Eine Referenzstrecke mit bekanntem Maß auswählen.
2. Strecke in Archicad messen.
3. Zeichnung auswählen.
4. Bearbeiten → Verändern → Größe ändern (Strg + Umschalt + H).
5. Größe grafisch anhand der Referenzstrecke oder durch Eingabe eines Faktors korrigieren.
6. Ergebnis anhand einer zweiten Referenzstrecke überprüfen.

!!! warning
    Gescannte Pläne können ungleichmäßig verzerrt sein. Deshalb möglichst in zwei unterschiedlichen Richtungen kontrollieren.

## Position und Ausrichtung überprüfen

- Zeichnung anhand eines eindeutigen Bezugspunkts positionieren.
- Bei Bedarf Zeichnung drehen.
- Position anhand eines zweiten Bezugspunkts überprüfen.

Siehe: [Projektursprung und Vermessungspunkt](../02.md#projektursprung-und-vermessungspunkt)

## Zeichnungs-Manager

Ablage → Externe Daten → Zeichnungs-Manager

Zentrale Verwaltung platzierter Zeichnungen:

- Quelldatei und Speicherort überprüfen.
- Aktualisierungsstatus kontrollieren.
- Zeichnungen aktualisieren.
- Fehlende Verknüpfungen wiederherstellen.
- Neue Quelldateien zuweisen.
- Datei sauber Löschen

## Zeichnungen aktualisieren

1. Bisherigen Planstand archivieren.
2. Aktive Referenzdatei unter gleichem Namen und am gleichen Speicherort ersetzen.
3. Zeichnungs-Manager öffnen.
4. Zeichnung auswählen und aktualisieren.
5. Inhalt, Maßstab und Position überprüfen.

Bei geändertem Dateinamen oder Speicherort die Zeichnung mit der neuen Quelldatei verknüpfen.

## Tipps & Tricks

!!! warning "Drag & Drop bei Bilddateien"
    Beim direkten Ziehen einer Bilddatei aus dem Explorer entsteht eine Abbildung, keine verknüpfte externe Zeichnung.

!!! tip
    Bilddateien über „Externe Zeichnung platzieren“ verknüpfen.

!!! tip
    PDF-Seite ersetzen: Die PDF-Seite einer platzierten Zeichnung über das Kontextmenü ersetzen.

!!! tip
    Zeichnungsrahmen: Zeichnungsrahmen auf relevante Bereiche reduzieren.

!!! tip
    Ebenen sperren: Zeichnungsebenen gegen unbeabsichtigtes Verschieben oder Bearbeiten sperren.

!!! tip
    Planvergleich: Unterschiedliche Planstände über die Transparentpause vergleichen.

## DWG als externe Zeichnung platzieren

Diese Methode eignet sich besonders für Bestandspläne, Aufmaßpläne und Fachplanerzeichnungen, bei denen keine individuelle Steuerung der enthaltenen Ebenen erforderlich ist.

Vorteile:

- Einfache Einbindung und Verwaltung.
- Verknüpfung zur ursprünglichen DWG-Datei.
- Aktualisierung über den Zeichnungs-Manager.
- Keine Übernahme der DWG-Attribute in die Attributstruktur des Archicad-Projekts.
- Die Zeichnung kann als Ganzes verschoben, gedreht und zugeschnitten werden.

Einschränkung: Die enthaltenen CAD-Elemente können nicht direkt bearbeitet werden.

Die Platzierung und Aktualisierung erfolgen wie bei PDF-Dateien.

Siehe: [Externe Zeichnungen platzieren](#externe-zeichnungen-platzieren)


## DWG-Referenz vereinfachen

1. DWG separat öffnen.
2. Nicht benötigte Inhalte entfernen.
3. Vereinfachte DWG speichern.
4. Zeichnung im Projekt mit der vereinfachten Datei verknüpfen.


!!! note "Screenshot-Platzhalter"
    Zeichnungs-Manager und externe Zeichnung

