---
url: https://docs.comfy.org/de/built-in-nodes/SelectVAEDevice/
title: VAE-Ger\u00e4t ausw\u00e4hlen - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:38:12.106464+00:00
---

# VAE-Gerät auswählen - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/SelectVAEDevice/

Multigpu

# VAE-Gerät auswählen - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Dieser Node ermöglicht es Ihnen, manuell auszuwählen, auf welchem GPU-Gerät das VAE-Modell platziert werden soll.

Seite kopierenSeite kopieren

## Übersicht

Dieser Node ermöglicht es Ihnen, manuell auszuwählen, auf welchem GPU-Gerät das VAE-Modell platziert werden soll. Standardmäßig wird der VAE auf dem vom Modell-Loader zugewiesenen Gerät platziert, aber Sie können ihn an eine bestimmte GPU binden (z. B. `gpu:0`, `gpu:1`). Wenn das ausgewählte Gerät auf Ihrem Rechner nicht verfügbar ist, reicht der Node den VAE unverändert durch und protokolliert eine Meldung, anstatt fehlzuschlagen.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`vae`| Das VAE-Modell, das einem bestimmten Gerät zugewiesen werden soll.| VAE| Ja|   
`device`| Das Zielgerät für den VAE. `"default"` stellt das vom Loader zugewiesene Gerät wieder her. `"gpu:N"` bindet den VAE an die N-te verfügbare GPU. CPU ist keine unterstützte Auswahl und wird ignoriert, falls angegeben. (Standard: `"default"`)| COMBO| Ja| `"default"`  
`"gpu:0"`  
`"gpu:1"`  
`"gpu:2"`  
`"gpu:3"`  
`"gpu:4"`  
`"gpu:5"`  
`"gpu:6"`  
`"gpu:7"`  
  
## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`vae`| Das VAE-Modell, jetzt dem ausgewählten Gerät zugewiesen. Wenn das angeforderte Gerät nicht verfügbar oder ungültig ist, wird der VAE unverändert durchgereicht.| VAE  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/SelectVAEDevice/de.md)

* * *

**Source fingerprint (SHA-256):** `011154043fc02f930b0074de656bb24baf4dfe74bcfd2e89ea76284f0a5b7d8e`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/SelectVAEDevice.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/SelectVAEDevice)

[Modellgerät auswählen](https://docs.comfy.org/de/built-in-nodes/SelectModelDevice)[Comfy Cloud Flux 2 Text zu Bild [BETA]](https://docs.comfy.org/de/built-in-nodes/ComfyCloudFlux2TextToImageNode)
