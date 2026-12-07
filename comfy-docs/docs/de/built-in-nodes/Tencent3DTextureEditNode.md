---
url: https://docs.comfy.org/de/built-in-nodes/Tencent3DTextureEditNode/
title: Hunyuan3D: 3D-Textur bearbeiten - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:38:17.207430+00:00
---

# Hunyuan3D: 3D-Textur bearbeiten - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/Tencent3DTextureEditNode/

Tencent

# Hunyuan3D: 3D-Textur bearbeiten - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Dieser Node verwendet die Tencent Hunyuan3D API, um die Texturen eines 3D-Modells zu bearbeiten.

Seite kopierenSeite kopieren

Dieser Node verwendet die Tencent Hunyuan3D API, um die Texturen eines 3D-Modells zu bearbeiten. Sie stellen ein 3D-Modell und eine Textbeschreibung der gewünschten Änderungen bereit, und der Node gibt eine neue Version des Modells zurück, bei der die Texturen gemäß Ihrem Prompt neu gezeichnet wurden.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`model_3d`| 3D-Modell im FBX-Format. Das Modell sollte weniger als 100000 Flächen haben.| FILE3D| Ja| FBX, Any  
`prompt`| Beschreibt die Texturbearbeitung. Unterstützt bis zu 1024 UTF-8-Zeichen.| STRING| Ja|   
`seed`| Seed steuert, ob der Node erneut ausgeführt werden soll; die Ergebnisse sind unabhängig vom Seed nicht deterministisch. (Standard: 0)| INT| Nein| 0 bis 2147483647  
  
**Hinweis:** Die Eingabe `model_3d` muss eine Datei im FBX-Format sein. Andere 3D-Dateiformate werden von diesem Node nicht unterstützt. Der Parameter `prompt` ist erforderlich und muss zwischen 1 und 1024 Zeichen lang sein.

## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`GLB`| Das verarbeitete 3D-Modell im GLB-Format.| FILE3D  
`OBJ`| Das verarbeitete 3D-Modell im OBJ-Format.| FILE3D  
`texture_image`| Das neu generierte Texturbild für das 3D-Modell.| IMAGE  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Tencent3DTextureEditNode/de.md)

* * *

**Source fingerprint (SHA-256):** `eedddc8bd47a4af6e45a516f2817e7c1dded575d9e28ea9b66a1d7a39b93526c`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/Tencent3DTextureEditNode.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/Tencent3DTextureEditNode)

[Hunyuan3D: 3D-Teil](https://docs.comfy.org/de/built-in-nodes/Tencent3DPartNode)[Hunyuan3D: Bild(er) zu Modell](https://docs.comfy.org/de/built-in-nodes/TencentImageToModelNode)
