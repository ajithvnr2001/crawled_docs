---
url: https://docs.comfy.org/de/built-in-nodes/VAEDecode/
title: VAE dekodieren - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:38:23.674254+00:00
---

# VAE dekodieren - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/VAEDecode/

Latent

# VAE dekodieren - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der Node VAEDecode dient zum Dekodieren latenter Repräsentationen in Bilder unter Verwendung eines angegebenen Variational Autoencoders (VAE).

Seite kopierenSeite kopieren

Der Node VAEDecode dient zum Dekodieren latenter Repräsentationen in Bilder unter Verwendung eines angegebenen Variational Autoencoders (VAE). Er erfüllt den Zweck, Bilder aus komprimierten Datenrepräsentationen zu erzeugen, und ermöglicht die Rekonstruktion von Bildern aus ihren Kodierungen im latenten Raum.

## Eingaben

Parameter| Beschreibung| Datentyp  
---|---|---  
`samples`| Der Parameter `samples` repräsentiert die latenten Repräsentationen, die in Bilder dekodiert werden sollen. Er ist entscheidend für den Dekodierungsprozess, da er die komprimierten Daten bereitstellt, aus denen die Bilder rekonstruiert werden.| `LATENT`  
`vae`| Der Parameter `vae` gibt das Variational-Autoencoder-Modell an, das zur Dekodierung der latenten Repräsentationen in Bilder verwendet werden soll. Er ist wesentlich für die Bestimmung des Dekodierungsmechanismus und der Qualität der rekonstruierten Bilder.| VAE  
  
## Ausgaben

Parameter| Beschreibung| Datentyp  
---|---|---  
`image`| Die Ausgabe ist ein Bild, das aus der bereitgestellten latenten Repräsentation unter Verwendung des angegebenen VAE-Modells rekonstruiert wurde.| `IMAGE`  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/VAEDecode/de.md)

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/VAEDecode.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/VAEDecode)

[Video-latent kürzen](https://docs.comfy.org/de/built-in-nodes/TrimVideoLatent)[VAE-Audio dekodieren](https://docs.comfy.org/de/built-in-nodes/VAEDecodeAudio)
