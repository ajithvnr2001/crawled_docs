---
url: https://docs.comfy.org/de/built-in-nodes/Hi3DTextureModelNode/
title: Hi3D: Modell texturieren - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-21T16:43:27.479883+00:00
---

# Hi3D: Modell texturieren - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/Hi3DTextureModelNode/

3d

# Hi3D: Modell texturieren - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Bemalen Sie ein vorhandenes GLB-Modell mit Hi3D anhand eines Referenzbilds.

Seite kopierenSeite kopieren

Bemalen Sie ein vorhandenes GLB-Modell mit Hi3D anhand eines Referenzbilds. Die Geometrie bleibt erhalten, nur die Oberfläche ändert sich; dadurch erhält ein Scan- oder Tonmodell eine neue Oberfläche, ohne dass ein Remeshing erforderlich ist.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`model_3d`| Beliebiges GLB-Modell, texturiert oder nicht. Die Geometrie bleibt erhalten.| FILE3D| Ja| GLB  
`Bild`| Referenzbild, das die neuen Farben liefert.| IMAGE| Ja| Einzelbild  
`Modell`| Textur-Stufe. `"Flash"` erzeugt eine 4096-px-Textur, `"Quality"` eine 8192-px-Textur (Standard: `"Quality"`).| COMBO| Ja| `"Flash"`  
`"Quality"`  
`pbr`| Fügt eine Metallic-Roughness-Map hinzu (Standard: True).| BOOLEAN| Ja| True oder False  
`seed`| Seed, der steuert, ob der Node erneut ausgeführt wird; die Ergebnisse sind unabhängig vom Seed nicht deterministisch (Standard: 42).| INT| Ja| 0 bis 2147483647  
  
**Hinweis:** Die Eingabe muss eine GLB-Datei sein. Der Node prüft das Format vor dem Hochladen und lehnt alles andere ab.

## Ausgaben

Ausgabenname| Beschreibung| Datentyp  
---|---|---  
`GLB`| Das neu bemalte Modell im GLB-Format.| FILE3DGLB  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Hi3DTextureModelNode/de.md)

* * *

**Source fingerprint (SHA-256):** `50dad7242d6389d6dc99b4fbbb1ec3d750efb3d6d71a279ebe3ea9f7e3fa0cc3`

Zuletzt geändert am 21. Dezember 2026

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/Hi3DTextureModelNode.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/Hi3DTextureModelNode)

[Hi3D: Modell texturieren (Mehransicht)](https://docs.comfy.org/de/built-in-nodes/Hi3DTextureModelMultiViewNode)[ByteDance Seed Audio 1.0](https://docs.comfy.org/de/built-in-nodes/ByteDanceSeedAudio)
