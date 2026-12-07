---
url: https://docs.comfy.org/de/built-in-nodes/MeshyAnimateModelNode/
title: Meshy: Modell animieren - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:47.451062+00:00
---

# Meshy: Modell animieren - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/MeshyAnimateModelNode/

Meshy

# Meshy: Modell animieren - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Dieser Node wendet eine bestimmte Animationsaktion auf einen zuvor geriggten 3D-Charakter unter Verwendung des Meshy-Dienstes an.

Seite kopierenSeite kopieren

Dieser Node wendet eine bestimmte Animationsaktion auf einen zuvor geriggten 3D-Charakter unter Verwendung des Meshy-Dienstes an. Er nimmt eine Aufgaben-ID aus einem früheren Rigging-Vorgang und eine Aktions-ID entgegen, um die gewünschte Animation aus der Bibliothek auszuwählen, und gibt anschließend das animierte Modell sowohl im GLB- als auch im FBX-Dateiformat zurück.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`rig_task_id`| Die eindeutige Aufgaben-ID aus einem zuvor abgeschlossenen Meshy-Charakter-Rigging-Vorgang.| MESHY_RIGGED_TASK_ID, STRING| Ja| N/A  
`action_id`| Die ID-Nummer der anzuwendenden Animationsaktion. Eine Liste der verfügbaren Werte finden Sie unter <https://docs.meshy.ai/en/api/animation-library>. (Standard: 0)| INT| Ja| 0 bis 696  
  
## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`model_file`| Eine Zeichenkettenkennung für das animierte Modell. Diese Ausgabe wird nur aus Gründen der Abwärtskompatibilität bereitgestellt.| STRING  
`GLB`| Die animierte 3D-Modell-Datei im GLB-Format.| FILE3DGLB  
`FBX`| Die animierte 3D-Modell-Datei im FBX-Format.| FILE3DFBX  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/MeshyAnimateModelNode/de.md)

* * *

**Source fingerprint (SHA-256):** `d2fe5e62d8261880fe55cf305bc8bac4cb85367914d9ddfe2308ad1b43c85a16`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/MeshyAnimateModelNode.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/MeshyAnimateModelNode)

[LoRA trainieren](https://docs.comfy.org/de/built-in-nodes/TrainLoraNode)[Meshy: Bild zu Modell](https://docs.comfy.org/de/built-in-nodes/MeshyImageToModelNode)
