---
url: https://docs.comfy.org/de/built-in-nodes/MagnificImageUpscalerPreciseV2Node/
title: Magnific-Bild-Upscale (Pr\u00e4zise V2) - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:45.900371+00:00
---

# Magnific-Bild-Upscale (Präzise V2) - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/MagnificImageUpscalerPreciseV2Node/

Magnific

# Magnific-Bild-Upscale (Präzise V2) - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der Magnific Image Upscale (Precise V2)-Node führt eine hochgenaue Bild-Hochskalierung mit feiner Kontrolle über Schärfe, Körnung und Detailverbesserung durch.

Seite kopierenSeite kopieren

Der Magnific Image Upscale (Precise V2)-Node führt eine hochgenaue Bild-Hochskalierung mit feiner Kontrolle über Schärfe, Körnung und Detailverbesserung durch. Er verarbeitet Bilder über eine externe API und unterstützt eine maximale Ausgabeauflösung von 10060×10060 Pixeln. Der Node bietet verschiedene Verarbeitungsstile und kann die Eingabe automatisch herunterskalieren, wenn die angeforderte Ausgabe die maximal zulässige Größe überschreiten würde.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`image`| Das Eingabebild, das hochskaliert werden soll. Es ist genau ein Bild erforderlich. Die Mindestabmessungen betragen 160x160 Pixel. Das Seitenverhältnis muss zwischen 1:3 und 3:1 liegen.| IMAGE| Ja| -  
`scale_factor`| Der gewünschte Hochskalierungsfaktor.| COMBO| Ja| `"2x"`  
`"4x"`  
`"8x"`  
`"16x"`  
`flavor`| Verarbeitungsstil: sublime für allgemeine Verwendung, photo für Fotografien, photo_denoiser für verrauschte Fotos.| COMBO| Ja| `"sublime"`  
`"photo"`  
`"photo_denoiser"`  
`sharpen`| Intensität der Bildschärfe. Höhere Werte erhöhen Kantendefinition und Klarheit. Standard: 7.| INT| Ja| 0 bis 100  
`smart_grain`| Intelligente Körnungs-/Texturverbesserung, um zu verhindern, dass das Bild zu glatt oder künstlich aussieht. Standard: 7.| INT| Ja| 0 bis 100  
`ultra_detail`| Steuert feine Details, Texturen und Mikrodetails, die beim Hochskalieren hinzugefügt werden. Standard: 30.| INT| Ja| 0 bis 100  
`auto_downscale`| Skaliert das Eingabebild automatisch herunter, wenn die Ausgabe die maximale Auflösung überschreiten würde. Standard: False. Dies ist eine erweiterte Einstellung.| BOOLEAN| Ja| -  
  
**Hinweis:** Wenn `auto_downscale` deaktiviert ist und die angeforderte Ausgabegröße (Eingabeabmessungen × `scale_factor`) 10060x10060 Pixel überschreitet, löst der Node einen Fehler aus. Wenn `auto_downscale` aktiviert ist, versucht der Node, einen optimalen Skalierungsfaktor zu finden, der den Qualitätsverlust minimal hält.

## Ausgaben

Ausgabenname| Beschreibung| Datentyp  
---|---|---  
`image`| Das resultierende hochskalierte Bild.| IMAGE  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/MagnificImageUpscalerPreciseV2Node/de.md)

* * *

**Source fingerprint (SHA-256):** `aeb2b3569fd7b1d2417890586b8ac84ff921c4405f63f190188af93044ccfd28`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/MagnificImageUpscalerPreciseV2Node.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/MagnificImageUpscalerPreciseV2Node)

[Magnific-Bild-Upscale (Kreativ)](https://docs.comfy.org/de/built-in-nodes/MagnificImageUpscalerCreativeNode)[Meta Muse Bildbearbeitung](https://docs.comfy.org/de/built-in-nodes/MetaMuseImageEditApi)
