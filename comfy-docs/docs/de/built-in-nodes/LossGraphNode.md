---
url: https://docs.comfy.org/de/built-in-nodes/LossGraphNode/
title: Loss-Graph darstellen - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:42.808119+00:00
---

# Loss-Graph darstellen - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/LossGraphNode/

Training

# Loss-Graph darstellen - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der LossGraphNode erstellt ein Liniendiagramm der Trainings-Loss-Werte über die Trainingsschritte und zeigt es als Vorschaubild an.

Seite kopierenSeite kopieren

Der LossGraphNode erstellt ein Liniendiagramm der Trainings-Loss-Werte über die Trainingsschritte und zeigt es als Vorschaubild an. Er liest Loss-Werte von einem Trainings-Node, stellt sie in einem Diagramm mit beschrifteten Achsen sowie minimalen/maximalen Loss-Werten dar und gibt das Diagramm als Bildvorschau in der UI zurück. Dieser Node ist als experimentell gekennzeichnet und ein Ausgabe-Node.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`loss`| Loss-Map vom Trainings-Node. Sie muss einen Schlüssel `loss` mit einer Liste numerischer Loss-Werte enthalten.| LOSS_MAP| Ja| -  
`filename_prefix`| Präfix für das gespeicherte Loss-Diagrammbild. (Standard: “loss_graph”)| STRING| Ja| -  
  
## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`ui.images`| Das generierte Loss-Diagrammbild, das als Vorschau angezeigt wird.| IMAGE  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/LossGraphNode/de.md)

* * *

**Source fingerprint (SHA-256):** `b1f0b72a03d4ce2d9461fc6e312bd1e847455f7dd5227667876a945494ea8cdb`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/LossGraphNode.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/LossGraphNode)

[Trainingsdatensatz laden](https://docs.comfy.org/de/built-in-nodes/LoadTrainingDataset)[Trainingsdatensatz erstellen](https://docs.comfy.org/de/built-in-nodes/MakeTrainingDataset)
