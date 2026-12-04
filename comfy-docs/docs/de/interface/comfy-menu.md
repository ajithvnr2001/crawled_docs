---
url: https://docs.comfy.org/de/interface/comfy-menu/
title: ComfyUI-Men\u00fc: Eintr\u00e4ge unter Datei, Bearbeiten, Ansicht und Hilfe - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:31.067041+00:00
---

# ComfyUI-Menü: Einträge unter Datei, Bearbeiten, Ansicht und Hilfe - ComfyUI

> Source: https://docs.comfy.org/de/interface/comfy-menu/

## Auf dieser Seite

Nach oben

  * Einträge
    * Datei
    * Bearbeiten
    * Ansicht
    * Hilfe
  * Speicher ohne Neustart freigeben
  * Wo das Menü abweicht
  * Verwandte Seiten



Linke Seitenleiste

# ComfyUI-Menü: Einträge unter Datei, Bearbeiten, Ansicht und Hilfe

Seite kopierenSeite kopieren

Referenz zum Comfy-Menü in der Seitenleiste: alle Einträge unter Datei, Bearbeiten, Ansicht und Hilfe sowie Befehle, die GPU-Speicher ohne Neustart freigeben.

Seite kopierenSeite kopieren

Das Comfy-Menü wird über das Comfy-Logo oben in der linken Seitenleiste geöffnet. Es enthält Befehle, die nicht direkt auf dem Canvas ausgeführt werden: Workflows starten und speichern, Bearbeitungen über die Zwischenablage, Umschalten der Ansicht, Bereinigen des GPU-Speichers und Links zur Hilfe. ![Das über das Comfy-Logo oben in der linken Seitenleiste geöffnete Comfy-Menü](https://mintcdn.com/dripart/zrLpE-zDJsjB7izy/images/interface/comfy-menu/comfy_menu.png?fit=max&auto=format&n=zrLpE-zDJsjB7izy&q=85&s=1ad1d09b4731a6dadfa9556bf6734315) Klicken Sie auf das Logo oder den Chevron daneben, um das Menü zu öffnen. Ein Eintrag mit einem Chevron auf der rechten Seite besitzt ein Untermenü: Fahren Sie mit der Maus darüber, um es zu öffnen.

## Einträge

Eintrag| Funktion  
---|---  
**Neu**|  Startet einen leeren Workflow  
**Datei**|  Workflow öffnen, speichern und exportieren  
**Bearbeiten**|  Rückgängig und Wiederholen, Zwischenablage, Clipspace, Node-Definitionen, GPU-Speicher  
**Ansicht**|  Unteres Panel, Fokusmodus, Minimap, Node-Verbindungen, Zoom  
**Design**|  Untermenü mit integrierten und benutzerdefinierten Designs, das aktive ist mit einem Häkchen markiert  
**Nodes 2.0**|  Schalter für den Nodes-2.0-Renderer, siehe [Nodes 2.0](https://docs.comfy.org/de/interface/nodes-2)  
**Vorlagen durchsuchen**|  Öffnet den Vorlagenbrowser, siehe [Vorlagen](https://docs.comfy.org/de/interface/features/template)  
**Einstellungen**|  Öffnet den Einstellungsdialog, entspricht `Ctrl + ,`  
**Erweiterungen**|  Öffnet den Manager für Custom Nodes und Frontend-Erweiterungen  
**Hilfe**|  Issue-Tracker, Dokumentation, Discord, Forum, Über und Support  
  
### Datei

Eintrag| Tastenkürzel| Funktion  
---|---|---  
**Öffnen**| `Ctrl + O`| Öffnet einen Workflow von der Festplatte  
**Speichern**| `Ctrl + S`| Speichert den aktuellen Workflow  
**Speichern unter**| |  Speichert unter einem neuen Namen  
**Exportieren**| |  Lädt den Workflow als JSON herunter  
**Exportieren (API)**| |  Lädt den Prompt im API-Format herunter, siehe [Workflow-API-Format](https://docs.comfy.org/de/development/api-development/workflow-api-format)  
**Exportieren (Workflow-Bild)**| |  Lädt ein PNG des Canvas mit eingebettetem Workflow herunter. Erfordert Frontend 1.61.4 oder neuer, siehe [Workflows](https://docs.comfy.org/de/basic-concepts/workflow)  
  
### Bearbeiten

Eintrag| Tastenkürzel| Funktion  
---|---|---  
**Rückgängig** / **Wiederholen**| |  Geht durch die Änderungen am Canvas  
**Kopieren** / **Einfügen**| |  Dupliziert die ausgewählten Nodes  
**Alle auswählen**| `Ctrl + A`| Wählt alle Nodes auf dem Canvas aus  
**Workflow löschen**| |  Leert den Canvas. Gespeicherte Workflows bleiben gespeichert  
**Clipspace**| |  Öffnet den Zwischenablagenbereich für Bilder und kopierte Nodes  
**Node-Definitionen aktualisieren**| `R`| Lädt die Node-Definitionen neu, ohne ComfyUI neu zu starten  
**Modelle entladen**| |  Gibt den von geladenen Modellen belegten GPU-Speicher frei  
**Modelle und Ausführungs-Cache entladen**| |  Verwirft zusätzlich zwischengespeicherte Ergebnisse, sodass sie beim nächsten Lauf neu berechnet werden  
  
![Das Untermenü Bearbeiten mit den beiden Einträgen zum Entladen](https://mintcdn.com/dripart/zrLpE-zDJsjB7izy/images/interface/comfy-menu/comfy_menu_edit.png?fit=max&auto=format&n=zrLpE-zDJsjB7izy&q=85&s=7440f5b48363dc5f9e77512d2a7c49d9)

### Ansicht

Eintrag| Tastenkürzel| Funktion  
---|---|---  
**Unteres Panel**| |  Blendet das [untere Panel](https://docs.comfy.org/de/interface/bottom-panel) ein oder aus  
**Vorlagen durchsuchen**| |  Öffnet den Vorlagenbrowser  
**Fokusmodus**| |  Blendet alles außer dem Canvas aus, siehe [Canvas-Steuerung](https://docs.comfy.org/de/interface/canvas-controls)  
**Canvas-Leistung**| |  Blendet die Canvas-Leistungsanzeige ein oder aus  
**Minimap**| `Alt + Shift + M`| Blendet die Minimap ein oder aus  
**Node-Verbindungen**| |  Blendet die Darstellung der Verbindungen ein oder aus  
**Vergrößern** / **Verkleinern**| `Alt + =` / `Alt + -`| Zoomt den Canvas  
**Ansicht anpassen**| `.`| Passt die ausgewählten Nodes ein, bzw. den gesamten Workflow, wenn nichts ausgewählt ist  
  
### Hilfe

Eintrag| Öffnet  
---|---  
**ComfyUI-Probleme**|  Der ComfyUI-Issue-Tracker auf GitHub  
**ComfyUI-Dokumentation**|  docs.comfy.org  
**Comfy-Org Discord**|  Der Discord-Server der Community  
**ComfyUI-Forum**|  Das ComfyUI-Forum  
**Über ComfyUI**|  Versions- und Systeminformationen, siehe [Über](https://docs.comfy.org/de/interface/settings/about)  
**Support kontaktieren**|  Das Support-Formular  
  
## Speicher ohne Neustart freigeben

Zwei Einträge im Menü Bearbeiten geben während einer Sitzung Speicher frei:

  * **Modelle entladen** entfernt alle geladenen Checkpoints, LoRAs und VAEs aus dem GPU-Speicher.
  * **Modelle und Ausführungs-Cache entladen** löscht außerdem zwischengespeicherte Ausführungsergebnisse, sodass der nächste Lauf sie neu berechnet, anstatt sie wiederzuverwenden.

Verwenden Sie den ersten Eintrag, wenn Sie ein anderes Modell laden möchten, und den zweiten, nachdem Sie eine Modelldatei auf der Festplatte geändert haben. Beide sind nur lokal verfügbar: Comfy Cloud blendet sie aus, da der Server den Modellspeicher verwaltet.

## Wo das Menü abweicht

  * **Comfy Cloud** blendet die beiden Einträge zum Entladen aus. Alle anderen Einträge verhalten sich wie hier beschrieben.
  * **Comfy Desktop** ergänzt Einträge im **Hilfe** -Untermenü: Desktop-Benutzerhandbuch, DevTools öffnen, ein Untermenü Ordner öffnen, Nach Updates suchen und Neu installieren.



## Verwandte Seiten

  * [Benutzeroberfläche im Überblick](https://docs.comfy.org/de/interface/overview)
  * [Tastenkürzel](https://docs.comfy.org/de/interface/shortcuts)
  * [Comfy-Einstellungen](https://docs.comfy.org/de/interface/settings/comfy)



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/interface/comfy-menu.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/interface/comfy-menu)

[Benutzeroberfläche im Überblick](https://docs.comfy.org/de/interface/overview)[Assets](https://docs.comfy.org/de/interface/assets)
