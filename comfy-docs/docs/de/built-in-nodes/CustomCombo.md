---
url: https://docs.comfy.org/de/built-in-nodes/CustomCombo/
title: Benutzerdefinierte Auswahl - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:12.814331+00:00
---

# Benutzerdefinierte Auswahl - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/CustomCombo/

Utilities

# Benutzerdefinierte Auswahl - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der Custom Combo-Node ermöglicht es Ihnen, Ihre eigene Liste von Textoptionen für ein Dropdown-Menü zu definieren, anstatt aus festen Werten auszuwählen.

Seite kopierenSeite kopieren

Der Custom Combo-Node ermöglicht es Ihnen, Ihre eigene Liste von Textoptionen für ein Dropdown-Menü zu definieren, anstatt aus festen Werten auszuwählen. Es ist ein frontend-orientierter Node, der auch eine Backend-Darstellung besitzt, sodass Workflows, die ihn enthalten, kompatibel bleiben. Wenn Sie eine Option auswählen, gibt der Node den ausgewählten Text und seine Indexposition aus.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`Auswahl`| Die aus dem benutzerdefinierten Dropdown ausgewählte Textoption. Die Liste der verfügbaren Optionen wird vom Benutzer in der Frontend-Oberfläche des Nodes definiert.| COMBO| Ja| Benutzerdefiniert  
`index`| Ein ganzzahliger Wert, der verwendet werden kann, um einen Index anzugeben. Standard: 0.| INT| Nein| Jede ganze Zahl (Standard: 0)  
  
**Hinweis:** Die Validierung für die Eingaben dieses Nodes ist absichtlich deaktiviert. Dadurch können Sie beliebige benutzerdefinierte Textoptionen im Frontend schreiben, ohne dass das Backend prüft, ob Ihre Auswahl einer vordefinierten Liste entspricht. Widgets außer dem Combo-Dropdown sind vollständig im Frontend definiert. Dieser Node ist als experimentell gekennzeichnet.

## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`STRING`| Der Textstring der Option, die aus dem benutzerdefinierten Combo-Feld ausgewählt wurde.| STRING  
`INDEX`| Die Indexposition der ausgewählten Option in der Dropdown-Liste.| INT  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/CustomCombo/de.md)

* * *

**Source fingerprint (SHA-256):** `143eafcf32de7ebaf72b5387537154b5deee7d3e3a520a0b2c12ac4fb67890f8`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/CustomCombo.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/CustomCombo)

[Kurveneditor](https://docs.comfy.org/de/built-in-nodes/CurveEditor)[Element aus Liste abrufen](https://docs.comfy.org/de/built-in-nodes/GetItemFromList)
