---
url: https://docs.comfy.org/de/built-in-nodes/SeedVR2Conditioning/
title: SeedVR2-Conditioning anwenden - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:38:11.461857+00:00
---

# SeedVR2-Conditioning anwenden - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/SeedVR2Conditioning/

Conditioning

# SeedVR2-Conditioning anwenden - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Erstellt positive und negative Konditionierung aus einem VAE-Latent zur Verwendung mit dem SeedVR2-Modell.

Seite kopierenSeite kopieren

Erstellt positive und negative Konditionierung aus einem VAE-Latent zur Verwendung mit dem SeedVR2-Modell. Es validiert das Eingabe-Latent und die Modellstruktur, fügt dem Latent einen Maskenkanal hinzu und gibt beide Conditioning-Ausgaben zurück.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`model`| Das SeedVR2-Modell.| MODEL| Ja| -  
`vae_conditioning`| Das SeedVR2-VAE-Latent, aus dem die Konditionierung erstellt wird (Anzeigename: latent).| LATENT| Ja| -  
  
Hinweis: Das `vae_conditioning`-Latent muss ein 5-D-Tensor im Comfy-Channel-First-Layout (B, C, T, H, W) sein, wobei C die erwartete Kanalanzahl des SeedVR2-VAE ist. Der Node löst einen Fehler aus, wenn das Latent nicht 5-D ist, wenn die Kanalanzahl nicht übereinstimmt oder wenn der Tensor im Channel-Last-Layout vorzuliegen scheint. Die Eingabe `model` muss die erwartete SeedVR2-Struktur aufweisen; der Node löst ihr internes Diffusionsmodell auf und liest dessen positive und negative Konditionierung aus. Intern fügt der Node dem Latent einen konstanten Maskenkanal hinzu und hängt die resultierende Konditionierung sowohl an die positive als auch an die negative Conditioning-Ausgabe an.

## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`positive`| Die positive Konditionierung für das Sampling.| CONDITIONING  
`negative`| Die negative Konditionierung für das Sampling.| CONDITIONING  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/SeedVR2Conditioning/de.md)

* * *

**Source fingerprint (SHA-256):** `28e508bdd776e2e3f5f2f93bfc29a1a1d1c34a11dbdc7f421d197ddbfa85f0f5`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/SeedVR2Conditioning.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/SeedVR2Conditioning)

[Conditioning speichern](https://docs.comfy.org/de/built-in-nodes/SaveConditioning)[Style Model anwenden](https://docs.comfy.org/de/built-in-nodes/StyleModelApply)
