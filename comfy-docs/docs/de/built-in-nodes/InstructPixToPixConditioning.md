---
url: https://docs.comfy.org/de/built-in-nodes/InstructPixToPixConditioning/
title: InstructPixToPixConditioning - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:31.975146+00:00
---

# InstructPixToPixConditioning - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/InstructPixToPixConditioning/

Instructpix2pix

# InstructPixToPixConditioning - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der InstructPixToPixConditioning-Node bereitet Konditionierungsdaten für die InstructPix2Pix-Bildbearbeitung vor

Seite kopierenSeite kopieren

Der InstructPixToPixConditioning-Node bereitet Konditionierungsdaten für die InstructPix2Pix-Bildbearbeitung vor, indem er positive und negative Text-Prompts mit Bilddaten kombiniert. Er kodiert das Eingabebild durch ein VAE in eine latente Repräsentation und hängt dieses Latent sowohl an die positive als auch an die negative Konditionierung an, während er außerdem ein dazu passendes leeres Latent zurückgibt. Bildabmessungen werden automatisch auf Vielfache von 8 Pixeln zugeschnitten, damit das VAE sie verarbeiten kann.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`positiv`| Positive Konditionierungsdaten, die Text-Prompts und Einstellungen für gewünschte Bildeigenschaften enthalten| CONDITIONING| Ja| -  
`negativ`| Negative Konditionierungsdaten, die Text-Prompts und Einstellungen für unerwünschte Bildeigenschaften enthalten| CONDITIONING| Ja| -  
`vae`| VAE-Modell, das zum Kodieren von Eingabebildern in latente Repräsentationen verwendet wird| VAE| Ja| -  
`Pixel`| Eingabebild, das verarbeitet und in den latenten Raum kodiert werden soll| IMAGE| Ja| -  
  
**Hinweis:** Die Abmessungen des Eingabebildes werden automatisch durch mittiges Zuschneiden auf Vielfache von 8 Pixeln sowohl in der Breite als auch in der Höhe angepasst, um die Kompatibilität mit dem VAE-Kodierungsprozess sicherzustellen.

## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`positive`| Positive Konditionierungsdaten, wobei das kodierte Bild-Latent als `concat_latent_image` angehängt ist| CONDITIONING  
`negative`| Negative Konditionierungsdaten, wobei das kodierte Bild-Latent als `concat_latent_image` angehängt ist| CONDITIONING  
`latent`| Latenter Tensor aus Nullen mit denselben Abmessungen wie das kodierte Bild| LATENT  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/InstructPixToPixConditioning/de.md)

* * *

**Source fingerprint (SHA-256):** `e9a5a05cdeafe9337ca2033111f1ad4f7314fa33d71a4764f62919857efc79f4`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/InstructPixToPixConditioning.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/InstructPixToPixConditioning)

[TextEncodeHunyuanVideo_ImageToVideo](https://docs.comfy.org/de/built-in-nodes/TextEncodeHunyuanVideo_ImageToVideo)[TextEncodeJoyImageEdit](https://docs.comfy.org/de/built-in-nodes/TextEncodeJoyImageEdit)
