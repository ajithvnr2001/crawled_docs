---
url: https://docs.comfy.org/de/built-in-nodes/VOIDWarpedNoiseSource/
title: VOIDWarpedNoiseSource - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:38:25.343884+00:00
---

# VOIDWarpedNoiseSource - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/VOIDWarpedNoiseSource/

Void

# VOIDWarpedNoiseSource - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Dieser Node wandelt einen LATENT (z. B. die Ausgabe des Nodes VOIDWarpedNoise) in eine NOISE-Quelle um.

Seite kopierenSeite kopieren

Dieser Node wandelt einen LATENT (z. B. die Ausgabe des Nodes VOIDWarpedNoise) in eine NOISE-Quelle um. Dadurch können Sie vorberechnetes gewarpetes Rauschen in Nodes einspeisen, die eine Rauschenquelle erwarten, wie etwa SamplerCustomAdvanced.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`warped_noise`| Latent mit gewarpetem Rauschen von VOIDWarpedNoise| LATENT| Ja| N/A  
  
## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`NOISE`| Eine NOISE-Quelle, die das übergebene Latent umschließt und mit SamplerCustomAdvanced verwendet werden kann| NOISE  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/VOIDWarpedNoiseSource/de.md)

* * *

**Source fingerprint (SHA-256):** `61d7c82cb8a2acba28f980c4c42c6d4be12788b27676a5d30885799cf9c36185`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/VOIDWarpedNoiseSource.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/VOIDWarpedNoiseSource)

[VOIDWarpedNoise](https://docs.comfy.org/de/built-in-nodes/VOIDWarpedNoise)[Leeres YuE2-Latent-Audio](https://docs.comfy.org/de/built-in-nodes/EmptyYuE2LatentAudio)
