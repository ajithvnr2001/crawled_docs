---
url: https://docs.comfy.org/de/built-in-nodes/LtxApiVideoAlphaGen/
title: LTX Video AlphaGen - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:43.673997+00:00
---

# LTX Video AlphaGen - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/LtxApiVideoAlphaGen/

Video

# LTX Video AlphaGen - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Extrahiert eine Graustufen-Alpha-Matte, weiß für den Vordergrund, die dem Eingabevideo Bild für Bild entspricht.

Seite kopierenSeite kopieren

Extrahiert eine Graustufen-Alpha-Matte, weiß für den Vordergrund, die dem Eingabevideo Bild für Bild entspricht. Geben Sie die Matte an Get Video Components und Image To Mask weiter, um sie in eine Maske umzuwandeln. Audio wird nicht beibehalten.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`Video`| Video, das als Matte extrahiert werden soll, bis zu 10 Sekunden und 3840x2160 in beliebiger Ausrichtung.| VIDEO| Ja| -  
`Seed`| Steuert, ob der Node erneut ausgeführt wird; die Ergebnisse sind unabhängig vom Seed nicht deterministisch. Standard: 42.| INT| Nein| 0 bis 4294967295  
  
## Ausgaben

Ausgabenname| Beschreibung| Datentyp  
---|---|---  
`matte`| Die Alpha-Matte als Video, ein Frame pro Eingabeframe und ohne Audio.| VIDEO  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/LtxApiVideoAlphaGen/de.md)

* * *

**Source fingerprint (SHA-256):** `54a8304c2d092a736ad7fb86c8497aceda6340886beb81b6068a3de5a387a746`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/LtxApiVideoAlphaGen.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/LtxApiVideoAlphaGen)

[FLUX 3 Max Text zu Video](https://docs.comfy.org/de/built-in-nodes/Flux3MaxTextToVideoNode)[LTX Video Reframe](https://docs.comfy.org/de/built-in-nodes/LtxApiVideoReframe)
