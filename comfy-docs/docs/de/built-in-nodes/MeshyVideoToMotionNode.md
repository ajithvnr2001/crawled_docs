---
url: https://docs.comfy.org/de/built-in-nodes/MeshyVideoToMotionNode/
title: Meshy: Video zu Bewegung - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2027-01-02T14:19:18.037316+00:00
---

# Meshy: Video zu Bewegung - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/MeshyVideoToMotionNode/

Meshy

# Meshy: Video zu Bewegung - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der Node Meshy: Video to Motion wandelt ein Video einer einzelnen Person in einen Bewegungsclip um

Seite kopierenSeite kopieren

Der Node Meshy: Video to Motion wandelt ein Video einer einzelnen Person in einen Bewegungsclip um, den der Node Meshy: Animate Model über die Meshy API auf eine 3D-Figur anwenden kann.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`Video`| Das Video einer einzelnen Person, das in einen Bewegungsclip umgewandelt werden soll. Filmen Sie eine Person mit dem gesamten Körper im Bild.| VIDEO| Ja| 2 bis 60 Sekunden  
  
**Hinweis:** Das Video muss 2 bis 60 Sekunden lang sein und auf jeder Seite zwischen 300 und 4096 Pixel groß sein; andernfalls löst der Node einen Fehler aus.

## Ausgaben

Ausgabenname| Beschreibung| Datentyp  
---|---|---  
`motion_task_id`| Task-ID des generierten Bewegungsclips für den Node Meshy: Animate Model.| MESHY_MOTION_TASK_ID, STRING  
`GLB`| Der Bewegungsclip als GLB-Datei.| FILE3DGLB  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/MeshyVideoToMotionNode/de.md)

* * *

**Source fingerprint (SHA-256):** `a4a464aec6f834e4b06eb21a5d266f09b5b46264d54efcf6ae417607da54802f`

Zuletzt geändert am 1. Januar 2027

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/MeshyVideoToMotionNode.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/MeshyVideoToMotionNode)

[Meshy: Modell texturieren](https://docs.comfy.org/de/built-in-nodes/MeshyTextureNode)[Rodin 3D Generate - Detail Generate](https://docs.comfy.org/de/built-in-nodes/Rodin3D_Detail)
