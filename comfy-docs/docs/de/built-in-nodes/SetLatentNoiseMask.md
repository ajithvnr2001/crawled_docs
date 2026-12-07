---
url: https://docs.comfy.org/de/built-in-nodes/SetLatentNoiseMask/
title: Latent-Rauschmaske festlegen - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:38:12.735024+00:00
---

# Latent-Rauschmaske festlegen - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/SetLatentNoiseMask/

Latent

# Latent-Rauschmaske festlegen - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Dieser Node ist darauf ausgelegt, eine Rauschmaske auf eine Gruppe latenter Samples anzuwenden.

Seite kopierenSeite kopieren

Dieser Node ist darauf ausgelegt, eine Rauschmaske auf eine Gruppe latenter Samples anzuwenden. Er modifiziert die Eingabe-Samples durch Einbindung einer angegebenen Maske und verändert dadurch deren Rauscheigenschaften.

## Eingaben

Parameter| Beschreibung| Datentyp  
---|---|---  
`Samples`| Die latenten Samples, auf die die Rauschmaske angewendet wird. Dieser Parameter ist entscheidend für die Bestimmung des Basis Inhalts, der modifiziert wird.| `LATENT`  
`Maske`| Die auf die latenten Samples anzuwendende Maske. Sie definiert die Bereiche und die Intensität der Rauschveränderung innerhalb der Samples.| `MASK`  
  
## Ausgaben

Parameter| Beschreibung| Datentyp  
---|---|---  
`latent`| Die modifizierten latenten Samples mit der angewendeten Rauschmaske.| `LATENT`  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/SetLatentNoiseMask/de.md)

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/SetLatentNoiseMask.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/SetLatentNoiseMask)

[Latent speichern](https://docs.comfy.org/de/built-in-nodes/SaveLatent)[Video-latent kürzen](https://docs.comfy.org/de/built-in-nodes/TrimVideoLatent)
