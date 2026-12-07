---
url: https://docs.comfy.org/de/built-in-nodes/BriaRelight/
title: Bria Beleuchtung \u00e4ndern - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:01.452891+00:00
---

# Bria Beleuchtung ändern - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/BriaRelight/

Bria

# Bria Beleuchtung ändern - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Dieser Node ändert die Lichtatmosphäre und die Lichtrichtung eines Bildes mithilfe von Bria.

Seite kopierenSeite kopieren

Dieser Node ändert die Lichtatmosphäre und die Lichtrichtung eines Bildes mithilfe von Bria. Das Bild wird von Bria neu gerendert, daher ist das Ergebnis nicht pixelgenau zum Eingabebild; das gesamte Bild wird mit etwa 1 Megapixel neu erzeugt.

## Eingaben

### Gemeinsame Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`Bild`| Das Bild, dessen Licht geändert wird. Ein etwaiger Alphakanal wird entfernt, bevor das Bild hochgeladen wird.| IMAGE| Ja| -  
`light_type`| Lichtatmosphäre, die angewendet werden soll.| COMBO| Ja| `"midday"`  
`"blue hour light"`  
`"low-angle sunlight"`  
`"sunrise light"`  
`"spotlight on subject"`  
`"overcast light"`  
`"soft overcast daylight lighting"`  
`"cloud-filtered lighting"`  
`"fog-diffused lighting"`  
`"moonlight lighting"`  
`"starlight nighttime"`  
`"soft bokeh lighting"`  
`"harsh studio lighting"`  
`light_direction`| Woher das Licht kommt. Atmosphären mit hartem Licht wie midday, spotlight on subject und harsh studio lighting reagieren am stärksten darauf.| COMBO| Ja| `"front"`  
`"side"`  
`"bottom"`  
`"top-down"`  
`Moderation`| Moderations-Einstellungen. Wählen Sie `"true"`, um die Moderationsoptionen einzublenden, oder `"false"`, um ohne sie auszuführen.| DYNAMIC_COMBO| Ja| `"false"`  
`"true"`  
  
### Moderationseingaben

Diese Optionen werden angezeigt, wenn `moderation` auf `"true"` gesetzt ist.

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`visual_input_moderation`| Aktiviert die Inhaltsmoderation für das Eingabebild. Standard: false.| BOOLEAN| Nein| `true`  
`false`  
`visual_output_moderation`| Aktiviert die Inhaltsmoderation für das generierte Ausgabebild. Standard: false.| BOOLEAN| Nein| `true`  
`false`  
  
Hinweis: Bria rendert das gesamte Bild mit etwa 1 Megapixel neu, daher ist das Ergebnis nicht pixelgenau zum Eingabebild.

## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`image`| Das von Bria zurückgegebene neu beleuchtete Bild.| IMAGE  
`structured_prompt`| Strukturierte Beschreibung des bearbeiteten Bildes für eine nachfolgende Bearbeitung mit Bria FIBO Image Edit.| STRING  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/BriaRelight/de.md)

* * *

**Source fingerprint (SHA-256):** `21fbe2186c99a7e8d99d5659ac25c3ab1a757492916dba4135487d4b293cb4f6`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/BriaRelight.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/BriaRelight)

[Bria Auflösung erhöhen](https://docs.comfy.org/de/built-in-nodes/BriaIncreaseResolution)[Bria Bildhintergrund entfernen](https://docs.comfy.org/de/built-in-nodes/BriaRemoveImageBackground)
