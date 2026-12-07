---
url: https://docs.comfy.org/de/built-in-nodes/SeedVR2TemporalMerge/
title: SeedVR2-Latents zusammenf\u00fchren - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:38:11.882603+00:00
---

# SeedVR2-Latents zusammenführen - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/SeedVR2TemporalMerge/

Seedvr

# SeedVR2-Latents zusammenführen - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Dieser Node rekombiniert gesampelte latente zeitliche SeedVR2-Chunks zu einem einzelnen Latent voller Länge.

Seite kopierenSeite kopieren

Dieser Node rekombiniert gesampelte latente zeitliche SeedVR2-Chunks zu einem einzelnen Latent voller Länge. Wenn eine zeitliche Überlappung angegeben ist, überblendet er jeden überlappenden Bereich mit einem Hann-Fenster, um sanfte Übergänge zwischen den Chunks zu erzeugen; wenn die Überlappung 0 ist, führt er eine einfache Verkettung durch.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`latents`| Die gesampelten zeitlichen Chunks in Sequenzreihenfolge.| LATENT| Ja| Liste von Latents  
`temporal_overlap`| Die `temporal_overlap`-Ausgabe von Split SeedVR2 Latent. 0 = einfache Verkettung. (Standard: 0)| INT| Ja| 0 bis 16384  
  
**Hinweis:** Der Wert `temporal_overlap` muss größer oder gleich 0 sein. Alle Chunks müssen 5-dimensionale Video-Latents (B, C, T, H, W) sein und in jeder Dimension außer der zeitlichen Achse (T) übereinstimmen; nur der letzte Chunk darf kürzer als die anderen sein. Wenn nur ein Chunk bereitgestellt wird, wird er unverändert zurückgegeben.

## Ausgaben

Ausgabenname| Beschreibung| Datentyp  
---|---|---  
`latent`| Das rekombinierte Latent voller Länge.| LATENT  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/SeedVR2TemporalMerge/de.md)

* * *

**Source fingerprint (SHA-256):** `647653fc651462f62bcc9dca2919cfcaa4b476b4c679b0a1111698facab83f28`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/SeedVR2TemporalMerge.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/SeedVR2TemporalMerge)

[SeedVR2-Latent aufteilen](https://docs.comfy.org/de/built-in-nodes/SeedVR2TemporalChunk)[Leeres Stable Cascade Latent-Bild](https://docs.comfy.org/de/built-in-nodes/StableCascade_EmptyLatentImage)
