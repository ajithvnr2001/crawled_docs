---
url: https://docs.comfy.org/de/built-in-nodes/StableCascade_SuperResolutionControlnet/
title: StableCascade_SuperResolutionControlnet - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:38:14.767153+00:00
---

# StableCascade_SuperResolutionControlnet - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/StableCascade_SuperResolutionControlnet/

Stable Cascade

# StableCascade_SuperResolutionControlnet - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Dieser Node ist Teil der experimentellen Stable-Cascade-Gruppe.

Seite kopierenSeite kopieren

Dieser Node ist Teil der experimentellen Stable-Cascade-Gruppe. Er bereitet Eingaben für die Super-Resolution-Verarbeitung von Stable Cascade vor, indem er ein Eingabebild mit einem VAE kodiert, um eine ControlNet-Eingabe zu erstellen, und indem er leere (mit Nullen gefüllte) Latent-Platzhalter für Stage C und Stage B der Stable-Cascade-Pipeline generiert.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`Bild`| Das Eingabebild, das für die Super-Resolution verarbeitet werden soll. Nur die ersten 3 Farbkanäle (RGB) des Bildes werden zur Kodierung verwendet.| IMAGE| Ja| -  
`vae`| Das VAE-Modell, das zur Kodierung des Eingabebilds verwendet wird| VAE| Ja| -  
  
## Ausgaben

Ausgabenname| Beschreibung| Datentyp  
---|---|---  
`controlnet_input`| Die VAE-kodierte Bildrepräsentation, die als ControlNet-Eingabe geeignet ist| IMAGE  
`stage_c`| Platzhalter-Latent-Repräsentation (mit Nullen gefüllt) für Stage C der Stable-Cascade-Verarbeitung, mit 16 Kanälen und Abmessungen basierend auf der Größe des Eingabebilds geteilt durch 16| LATENT  
`stage_b`| Platzhalter-Latent-Repräsentation (mit Nullen gefüllt) für Stage B der Stable-Cascade-Verarbeitung, mit 4 Kanälen und Abmessungen basierend auf der Größe des Eingabebilds geteilt durch 2| LATENT  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/StableCascade_SuperResolutionControlnet/de.md)

* * *

**Source fingerprint (SHA-256):** `d9eff373ac7736f2e2f9788d1b43c04bb3212422aa1703d1d58ac512ce476925`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/StableCascade_SuperResolutionControlnet.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/StableCascade_SuperResolutionControlnet)

[UNetTemporalAttentionMultiply](https://docs.comfy.org/de/built-in-nodes/UNetTemporalAttentionMultiply)[Differenzielle Diffusion](https://docs.comfy.org/de/built-in-nodes/DifferentialDiffusion)
