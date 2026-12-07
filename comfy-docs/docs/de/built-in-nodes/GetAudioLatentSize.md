---
url: https://docs.comfy.org/de/built-in-nodes/GetAudioLatentSize/
title: Audio-Latent-Gr\u00f6\u00dfe abrufen - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:23.038553+00:00
---

# Audio-Latent-Größe abrufen - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/GetAudioLatentSize/

Latent

# Audio-Latent-Größe abrufen - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Liest ein Audio-Latent und gibt dessen Länge, die Anzahl der Audiokanäle und die Batch-Größe zurück, sodass diese Werte wiederverwendet werden können

Seite kopierenSeite kopieren

Liest ein Audio-Latent und gibt dessen Länge, die Anzahl der Audiokanäle und die Batch-Größe zurück, sodass diese Werte wiederverwendet werden können, ohne das Audio zu dekodieren. Verwenden Sie ihn, um Rauschmasken zu dimensionieren oder Audio- und Videolängen vor dem Sampling anzugleichen. Die gemessenen Werte werden außerdem direkt am Node selbst angezeigt.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`latent`| Das zu untersuchende Audio- oder Audio/Video-Latent. Wenn das Latent mehrere Streams enthält, wird der Audio-Stream gemessen.| LATENT| Ja| -  
  
## Ausgaben

Ausgabenname| Beschreibung| Datentyp  
---|---|---  
`length`| Die Länge des Audio-Latents, angegeben in Latent-Zellen statt in Audio-Samples.| INT  
`audio_channels`| Die Anzahl der Audiokanäle. Latents ohne Audiokanal-Dimension geben einen Kanal an.| INT  
`batch_size`| Die Anzahl der Latents im Batch.| INT  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/GetAudioLatentSize/de.md)

* * *

**Source fingerprint (SHA-256):** `82bac0636a070d14a8845c3f4a5e73359c1d943ce223be3b93212ef25d44b1a8`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/GetAudioLatentSize.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/GetAudioLatentSize)

[Leeres latentes Bild](https://docs.comfy.org/de/built-in-nodes/EmptyLatentImage)[Latent-Komposition](https://docs.comfy.org/de/built-in-nodes/LatentComposite)
