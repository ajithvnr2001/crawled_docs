---
url: https://docs.comfy.org/de/built-in-nodes/MeshyRefineNode/
title: Meshy: Entwurfsmodell verfeinern - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:47.766048+00:00
---

# Meshy: Entwurfsmodell verfeinern - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/MeshyRefineNode/

Meshy

# Meshy: Entwurfsmodell verfeinern - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der Node Meshy: Refine Draft Model nimmt ein 3D-Entwurfsmodell aus einer vorherigen Meshy-Aufgabe entgegen und verbessert es

Seite kopierenSeite kopieren

Der Node Meshy: Refine Draft Model nimmt ein 3D-Entwurfsmodell aus einer vorherigen Meshy-Aufgabe entgegen und verbessert es; optional können Texturen mithilfe eines Text-Prompts oder eines Referenzbilds hinzugefügt werden. Er übermittelt den Verfeinerungsauftrag an die Meshy-API und gibt das fertige Modell nach Abschluss der Aufgabe als GLB- und FBX-Dateien zurück.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`model`| Das KI-Modell, das zum Verfeinern des Entwurfsmodells verwendet wird.| COMBO| Ja| `"meshy-7.1"`  
`"meshy-7"`  
`"meshy-6"`  
`"latest"`  
`meshy_task_id`| Die eindeutige Aufgaben-ID des Entwurfsmodells, das Sie verfeinern möchten.| MESHY_TASK_ID, STRING| Ja| -  
`enable_pbr`| PBR-Maps (Metallic, Roughness, Normal) zusätzlich zur Grundfarbe generieren. Hinweis: Dies sollte auf false gesetzt werden, wenn der Sculpture-Stil verwendet wird, da der Sculpture-Stil einen eigenen Satz von PBR-Maps generiert. (Standard: False)| BOOLEAN| Ja| -  
`texture_prompt`| Geben Sie einen Text-Prompt an, um den Texturierungsprozess zu steuern. Maximal 600 Zeichen. Kann nicht gleichzeitig mit `texture_image` verwendet werden. (Standard: leere Zeichenkette)| STRING| Ja| Maximal 600 Zeichen  
`texture_image`| Es darf nur eines von `texture_image` oder `texture_prompt` gleichzeitig verwendet werden.| IMAGE| Nein| -  
`texture_resolution`| Auflösung der Grundfarbtextur. Höhere Auflösungen erfassen mehr Oberflächendetails.| COMBO| Ja| `"2k"`  
`"4k"`  
`"8k"`  
  
**Hinweis:** Die Eingaben `texture_prompt` und `texture_image` schließen sich gegenseitig aus. Sie können im selben Vorgang nicht sowohl einen Text-Prompt als auch ein Bild für die Texturierung angeben.

## Ausgaben

Ausgabenname| Beschreibung| Datentyp  
---|---|---  
`model_file`| Der Dateiname des generierten GLB-Modells. (Nur zur Abwärtskompatibilität)| STRING  
`meshy_task_id`| Die eindeutige Aufgaben-ID für den übermittelten Verfeinerungsauftrag.| MESHY_TASK_ID, STRING  
`GLB`| Das fertig verfeinerte 3D-Modell im GLB-Format.| FILE3DGLB  
`FBX`| Das fertig verfeinerte 3D-Modell im FBX-Format.| FILE3DFBX  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/MeshyRefineNode/de.md)

* * *

**Source fingerprint (SHA-256):** `fa15faa0d5bada54579c310c96451db0ed06a803d2cd2e1eeb949a5e5f556145`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/MeshyRefineNode.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/MeshyRefineNode)

[Meshy: Mehrere Bilder zu Modell](https://docs.comfy.org/de/built-in-nodes/MeshyMultiImageToModelNode)[Meshy: Modell riggen](https://docs.comfy.org/de/built-in-nodes/MeshyRigModelNode)
