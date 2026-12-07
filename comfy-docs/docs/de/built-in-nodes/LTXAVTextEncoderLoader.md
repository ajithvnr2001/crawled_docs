---
url: https://docs.comfy.org/de/built-in-nodes/LTXAVTextEncoderLoader/
title: LTXV-Audio-Text-Encoder laden - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:35.544773+00:00
---

# LTXV-Audio-Text-Encoder laden - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/LTXAVTextEncoderLoader/

Loaders

# LTXV-Audio-Text-Encoder laden - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Dieser Node lädt einen spezialisierten Textencoder für das LTXV-Audiomodell.

Seite kopierenSeite kopieren

Dieser Node lädt einen spezialisierten Textencoder für das LTXV-Audiomodell. Er kombiniert eine Textencoder-Datei mit einer Checkpoint-Datei, um ein CLIP-Modell zu erstellen, das zur Textkonditionierung in der Audiogenerierung verwendet wird. Laut Beschreibung des Nodes sollte der Textencoder ein Gemma 3 12B- oder ein passendes Gemma 4-Modell sein.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`Text-Encoder`| Der Dateiname des zu ladenden LTXV-Textencoder-Modells. Die verfügbaren Optionen werden aus dem Ordner `text_encoders` geladen.| COMBO| Ja| Mehrere Optionen verfügbar  
`Checkpoint-Name`| Der Dateiname des zu ladenden Checkpoints. Die verfügbaren Optionen werden aus dem Ordner `checkpoints` geladen.| COMBO| Ja| Mehrere Optionen verfügbar  
`Gerät`| Gibt das Gerät an, auf das das Modell geladen werden soll. Verwenden Sie `"cpu"`, um das Laden auf die CPU zu erzwingen. Das Standardverhalten (`"default"`) verwendet die automatische Gerätezuweisung des Systems (Standard: `"default"`). Dies ist ein erweiterter Parameter.| COMBO| Nein| `"default"`  
`"cpu"`  
  
**Hinweis:** Die Parameter `text_encoder` und `ckpt_name` arbeiten zusammen. Der Node lädt beide angegebenen Dateien, um ein einzelnes, funktionsfähiges CLIP-Modell zu erstellen. Die Dateien müssen mit der LTXV-Architektur kompatibel sein, und der Textencoder sollte ein Gemma 3 12B- oder ein passendes Gemma 4-Modell sein.

## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`clip`| Das geladene LTXV-CLIP-Modell, bereit zur Verwendung für die Kodierung von Text-Prompts für die Audiogenerierung.| CLIP  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/LTXAVTextEncoderLoader/de.md)

* * *

**Source fingerprint (SHA-256):** `1f3df2c1791203ba849a87897de14052e0cb8370100dbca19df4cf30169a0a2a`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/LTXAVTextEncoderLoader.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/LTXAVTextEncoderLoader)

[LoRA-Modell laden](https://docs.comfy.org/de/built-in-nodes/LoraModelLoader)[LTXV Audio VAE laden](https://docs.comfy.org/de/built-in-nodes/LTXVAudioVAELoader)
