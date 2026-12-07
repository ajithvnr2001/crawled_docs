---
url: https://docs.comfy.org/de/built-in-nodes/VAEEncode/
title: VAE kodieren - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:38:24.617344+00:00
---

# VAE kodieren - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/VAEEncode/

Latent

# VAE kodieren - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Dieser Node ist dafür ausgelegt, Bilder mithilfe eines angegebenen VAE-Modells in eine Latent-Raum-Darstellung zu kodieren.

Seite kopierenSeite kopieren

Dieser Node ist dafür ausgelegt, Bilder mithilfe eines angegebenen VAE-Modells in eine Latent-Raum-Darstellung zu kodieren. Er abstrahiert die Komplexität des Kodierungsprozesses und bietet einen unkomplizierten Weg, Bilder in ihre Latent-Repräsentationen umzuwandeln.

## Eingaben

Parameter| Beschreibung| Datentyp  
---|---|---  
`Pixel`| Der Parameter `pixels` repräsentiert die Bilddaten, die in den Latent-Raum kodiert werden sollen. Er spielt eine entscheidende Rolle bei der Bestimmung der ausgegebenen Latent-Repräsentation, indem er als direkte Eingabe für den Kodierungsprozess dient.| `IMAGE`  
`vae`| Der Parameter `vae` gibt das Variational-Autoencoder-Modell an, das zur Kodierung der Bilddaten in den Latent-Raum verwendet werden soll. Er ist wesentlich für die Definition des Kodierungsmechanismus und der Eigenschaften der erzeugten Latent-Repräsentation.| VAE  
  
## Ausgaben

Parameter| Beschreibung| Datentyp  
---|---|---  
`latent`| Die Ausgabe ist eine Latent-Raum-Darstellung des Eingabebildes, die dessen wesentliche Merkmale in komprimierter Form zusammenfasst.| `LATENT`  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/VAEEncode/de.md)

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/VAEEncode.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/VAEEncode)

[VAE dekodieren (gekachelt)](https://docs.comfy.org/de/built-in-nodes/VAEDecodeTiled)[VAE-Audio kodieren](https://docs.comfy.org/de/built-in-nodes/VAEEncodeAudio)
