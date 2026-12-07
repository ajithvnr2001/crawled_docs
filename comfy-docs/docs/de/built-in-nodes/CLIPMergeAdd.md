---
url: https://docs.comfy.org/de/built-in-nodes/CLIPMergeAdd/
title: CLIPMergeAdd - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:05.151366+00:00
---

# CLIPMergeAdd - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/CLIPMergeAdd/

Merging

# CLIPMergeAdd - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der CLIPMergeAdd-Node kombiniert zwei CLIP-Modelle, indem er Patches aus dem zweiten Modell zum ersten Modell hinzufügt.

Seite kopierenSeite kopieren

Der CLIPMergeAdd-Node kombiniert zwei CLIP-Modelle, indem er Patches aus dem zweiten Modell zum ersten Modell hinzufügt. Er erstellt eine Kopie des ersten CLIP-Modells und übernimmt selektiv Schlüssel-Patches aus dem zweiten Modell, wobei Positions-IDs und Logit-Scale-Parameter ausgeschlossen werden. Dadurch können Sie CLIP-Modellkomponenten zusammenführen und gleichzeitig die Struktur des Basismodells beibehalten.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`clip1`| Das Basis-CLIP-Modell, das geklont und als Grundlage für das Zusammenführen verwendet wird| CLIP| Ja| -  
`clip2`| Das sekundäre CLIP-Modell, das Schlüssel-Patches bereitstellt, die dem Basismodell hinzugefügt werden| CLIP| Ja| -  
  
Schlüssel aus `clip2`, die auf `.position_ids` oder `.logit_scale` enden, werden übersprungen, sodass diese Parameter die Werte von `clip1` behalten.

## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`CLIP`| Ein zusammengeführtes CLIP-Modell, das die Struktur des Basismodells mit hinzugefügten Patches aus dem sekundären Modell enthält| CLIP  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/CLIPMergeAdd/de.md)

* * *

**Source fingerprint (SHA-256):** `e6271ea9139598eb580f79ce63ff5d92307d7ed93f57cdc666c5e022b671a0dd`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/CLIPMergeAdd.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/CLIPMergeAdd)

[Checkpoint speichern](https://docs.comfy.org/de/built-in-nodes/CheckpointSave)[CLIPMergeSimple](https://docs.comfy.org/de/built-in-nodes/CLIPMergeSimple)
