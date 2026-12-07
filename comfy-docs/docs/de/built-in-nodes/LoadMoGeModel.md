---
url: https://docs.comfy.org/de/built-in-nodes/LoadMoGeModel/
title: MoGe-Modell laden - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:42.357736+00:00
---

# MoGe-Modell laden - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/LoadMoGeModel/

Loaders

# MoGe-Modell laden - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Lädt ein MoGe-Modell (Monokulare Geometrie) aus einer Datei und bereitet es für die Verwendung in Aufgaben zur Geometrieschätzung vor.

Seite kopierenSeite kopieren

Lädt ein MoGe-Modell (Monokulare Geometrie) aus einer Datei und bereitet es für die Verwendung in Aufgaben zur Geometrieschätzung vor. Der Node liest die ausgewählte Modelldatei aus dem Ordner `geometry_estimation` und initialisiert das MoGe-Modell mit den darin gespeicherten Gewichten.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`model_name`| Der Name der zu ladenden MoGe-Modelldatei. Wählen Sie aus den Modelldateien, die im Ordner `geometry_estimation` Ihrer ComfyUI-Installation verfügbar sind.| COMBO| Ja| Liste der verfügbaren Modelldateien im Ordner `geometry_estimation`  
  
## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`MOGE_MODEL`| Die geladene MoGe-Modellinstanz, bereit zur Verwendung in Workflows zur Geometrieschätzung.| MOGE_MODEL  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/LoadMoGeModel/de.md)

* * *

**Source fingerprint (SHA-256):** `b5b55f94d3762852d5a1480c0b00d15da4e534adbeb544bf7c47da012e5a6353`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/LoadMoGeModel.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/LoadMoGeModel)

[Gesichtserkennungsmodell laden (MediaPipe)](https://docs.comfy.org/de/built-in-nodes/LoadMediaPipeFaceLandmarker)[LoRA laden (Bypass) (Zum Debuggen)](https://docs.comfy.org/de/built-in-nodes/LoraLoaderBypass)
