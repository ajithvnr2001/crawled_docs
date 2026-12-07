---
url: https://docs.comfy.org/de/built-in-nodes/ImageOnlyCheckpointLoader/
title: Nur Checkpoint-Bild laden (img2vid-Modell) - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:30.285172+00:00
---

# Nur Checkpoint-Bild laden (img2vid-Modell) - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/ImageOnlyCheckpointLoader/

Loaders

# Nur Checkpoint-Bild laden (img2vid-Modell) - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Dieser Node erkennt Modelle im Ordner ComfyUI/models/checkpoints und liest außerdem Modelle aus zusätzlichen Pfaden

Seite kopierenSeite kopieren

Dieser Node erkennt Modelle im Ordner `ComfyUI/models/checkpoints` und liest außerdem Modelle aus zusätzlichen Pfaden, die in der Datei extra_model_paths.yaml konfiguriert sind. Manchmal müssen Sie die **ComfyUI-Oberfläche aktualisieren** , damit sie die Modelldateien aus dem entsprechenden Ordner lesen kann. Dieser Node ist auf das Laden von Checkpoints speziell für bildbasierte Modelle in Workflows zur Videogenerierung spezialisiert. Er ruft die erforderlichen Komponenten aus einem gegebenen Checkpoint effizient ab und konfiguriert sie, wobei der Schwerpunkt auf bildbezogenen Aspekten des Modells liegt.

## Eingaben

Feld| Beschreibung| Datentyp  
---|---|---  
`ckpt_name`| Gibt den Namen des zu ladenden Checkpoints an; entscheidend, um die korrekte Checkpoint-Datei aus einer vordefinierten Liste zu identifizieren und abzurufen.| COMBO[STRING]  
  
## Ausgaben

Feld| Beschreibung| Datentyp  
---|---|---  
`model`| Gibt das Hauptmodell zurück, das aus dem Checkpoint geladen wurde und für die Bildverarbeitung in Kontexten der Videogenerierung konfiguriert ist.| MODEL  
`clip_vision`| Stellt die CLIP-Vision-Komponente aus dem Checkpoint bereit, zugeschnitten auf Bildverständnis und Merkmalsextraktion.| `CLIP_VISION`  
`vae`| Liefert die Variational Autoencoder (VAE)-Komponente, die für Bildmanipulations- und Generierungsaufgaben unerlässlich ist.| VAE  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ImageOnlyCheckpointLoader/de.md)

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/ImageOnlyCheckpointLoader.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/ImageOnlyCheckpointLoader)

[Hypernetwork laden](https://docs.comfy.org/de/built-in-nodes/HypernetworkLoader)[Latent-Upscale-Modell laden](https://docs.comfy.org/de/built-in-nodes/LatentUpscaleModelLoader)
