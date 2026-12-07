---
url: https://docs.comfy.org/de/built-in-nodes/CLIPTextEncodeHunyuanDiT/
title: CLIP-Textkodierung (Hunyuan Image) - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:05.680560+00:00
---

# CLIP-Textkodierung (Hunyuan Image) - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/CLIPTextEncodeHunyuanDiT/

Hunyuan Image

# CLIP-Textkodierung (Hunyuan Image) - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der Node CLIPTextEncodeHunyuanDiT wandelt Textbeschreibungen in ein Format um, das das HunyuanDiT-Modell verstehen kann.

Seite kopierenSeite kopieren

Der Node `CLIPTextEncodeHunyuanDiT` wandelt Textbeschreibungen in ein Format um, das das HunyuanDiT-Modell verstehen kann. Er ist ein erweiterter Conditioning-Node, der für die duale Text-Encoder-Architektur von HunyuanDiT entwickelt wurde. Er verarbeitet zwei separate Texteingaben durch unterschiedliche Tokenizer und kombiniert deren Ergebnisse zu einer einzelnen Conditioning-Ausgabe.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`clip`| Eine CLIP-Modellinstanz, die zur Text-Tokenisierung und -Kodierung verwendet wird und zentral für die Erzeugung von Konditionierungen ist.| CLIP| Ja| -  
`bert`| Texteingabe zur Kodierung über den BERT-Tokenizer. Bevorzugt Phrasen und Schlüsselwörter. Unterstützt mehrzeilige und dynamische Prompts.| STRING| Ja| -  
`mt5xl`| Texteingabe zur Kodierung über den mT5-XL-Tokenizer. Unterstützt mehrzeilige und dynamische Prompts (mehrsprachig). Kann vollständige Sätze und komplexe Beschreibungen verwenden.| STRING| Ja| -  
  
## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`CONDITIONING`| Die kodierte Conditioning-Ausgabe, die sowohl BERT- als auch mT5-XL-tokenisierten Text kombiniert und für die weitere Verarbeitung in Generierungsaufgaben verwendet wird.| CONDITIONING  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/CLIPTextEncodeHunyuanDiT/de.md)

* * *

**Source fingerprint (SHA-256):** `550e8c09b8b74974576a852a9b690a87a0156ef49fe7ec1050b10415c6af78aa`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/CLIPTextEncodeHunyuanDiT.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/CLIPTextEncodeHunyuanDiT)

[Hunyuan3Dv2ConditioningMultiView](https://docs.comfy.org/de/built-in-nodes/Hunyuan3Dv2ConditioningMultiView)[HunyuanImageToVideo](https://docs.comfy.org/de/built-in-nodes/HunyuanImageToVideo)
