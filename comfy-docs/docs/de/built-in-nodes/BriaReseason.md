---
url: https://docs.comfy.org/de/built-in-nodes/BriaReseason/
title: Bria Jahreszeit \u00e4ndern - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:01.943764+00:00
---

# Bria Jahreszeit ändern - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/BriaReseason/

Bria

# Bria Jahreszeit ändern - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Dieser Node versetzt ein Bild mithilfe von Bria in eine andere Jahreszeit.

Seite kopierenSeite kopieren

Dieser Node versetzt ein Bild mithilfe von Bria in eine andere Jahreszeit. Die gesamte Szene wird neu gerendert, sodass sich die Umgebung über die Jahreszeit selbst hinaus ändern kann. Bria rendert das gesamte Bild mit etwa 1 Megapixel neu, daher ist das Ergebnis nicht pixelgenau am Eingabebild ausgerichtet.

## Eingaben

### Gemeinsame Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`Bild`| Das Bild, das in eine andere Jahreszeit versetzt werden soll. Ein etwaiger Alphakanal wird entfernt, bevor das Bild gesendet wird.| IMAGE| Ja| -  
`Jahreszeit`| Die anzuwendende Jahreszeit.| COMBO| Ja| `"spring"`  
`"summer"`  
`"autumn"`  
`"winter"`  
`Moderation`| Moderationseinstellungen. Legt fest, ob Inhaltsmoderationsoptionen für diese Anfrage konfiguriert werden.| DYNAMIC_COMBO| Ja| `"false"`  
`"true"`  
  
### Moderationseingaben

Diese Optionen werden angezeigt, wenn `moderation` auf `"true"` gesetzt ist.

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`visual_input_moderation`| Aktiviert die Inhaltsmoderation für das Eingabebild (Standard: false).| BOOLEAN| Nein| true  
false  
`visual_output_moderation`| Aktiviert die Inhaltsmoderation für das generierte Ausgabebild (Standard: false).| BOOLEAN| Nein| true  
false  
  
## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`IMAGE`| Das neu gerenderte Bild in der ausgewählten Jahreszeit.| IMAGE  
`structured_prompt`| Strukturierte Beschreibung des bearbeiteten Bildes für eine nachfolgende Bearbeitung mit Bria FIBO Image Edit.| STRING  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/BriaReseason/de.md)

* * *

**Source fingerprint (SHA-256):** `3bb9ee1c00c91759cc6f972e2ba8708ae73a186f4b66bf6669937e561efad0a4`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/BriaReseason.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/BriaReseason)

[Bria Objekt ersetzen](https://docs.comfy.org/de/built-in-nodes/BriaReplaceObject)[Bria Foto restaurieren](https://docs.comfy.org/de/built-in-nodes/BriaRestorePhoto)
