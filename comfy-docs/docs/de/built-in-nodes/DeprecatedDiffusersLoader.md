---
url: https://docs.comfy.org/de/built-in-nodes/DeprecatedDiffusersLoader/
title: DeprecatedDiffusersLoader - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:13.051371+00:00
---

# DeprecatedDiffusersLoader - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/DeprecatedDiffusersLoader/

Loaders

# DeprecatedDiffusersLoader - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der DiffusersLoader-Node ist für das Laden von Modellen aus der Diffusers-Bibliothek konzipiert und übernimmt insbesondere das Laden von UNet-

Seite kopierenSeite kopieren

Der DiffusersLoader-Node ist für das Laden von Modellen aus der Diffusers-Bibliothek konzipiert und übernimmt insbesondere das Laden von UNet-, CLIP- und VAE-Modellen basierend auf den angegebenen Modellpfaden. Er erleichtert die Integration dieser Modelle in das ComfyUI-Framework und ermöglicht erweiterte Funktionalitäten wie Text-zu-Bild-Generierung, Bildbearbeitung und mehr.

## Eingaben

Parameter| Beschreibung| Datentyp  
---|---|---  
`model_path`| Gibt den Pfad zu dem zu ladenden Modell an. Dieser Pfad ist entscheidend, da er bestimmt, welches Modell für nachfolgende Operationen verwendet wird, und die Ausgabe sowie die Fähigkeiten des Nodes beeinflusst.| COMBO[STRING]  
  
## Ausgaben

Parameter| Beschreibung| Datentyp  
---|---|---  
`model`| Das geladene UNet-Modell, das Teil des Ausgabe-Tupels ist. Dieses Modell ist wesentlich für Aufgaben der Bildsynthese und Bildbearbeitung innerhalb des ComfyUI-Frameworks.| MODEL  
`clip`| Das geladene CLIP-Modell, das im Ausgabe-Tupel enthalten ist, falls angefordert. Dieses Modell ermöglicht erweiterte Fähigkeiten zum Verständnis und zur Bearbeitung von Text und Bildern.| CLIP  
`vae`| Das geladene VAE-Modell, das im Ausgabe-Tupel enthalten ist, falls angefordert. Dieses Modell ist entscheidend für Aufgaben, die die Manipulation im latenten Raum und die Bilderzeugung betreffen.| VAE  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/DeprecatedDiffusersLoader/de.md)

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/DeprecatedDiffusersLoader.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/DeprecatedDiffusersLoader)

[DeprecatedCheckpointLoader](https://docs.comfy.org/de/built-in-nodes/DeprecatedCheckpointLoader)[SaveLoRANode](https://docs.comfy.org/de/built-in-nodes/SaveLoRANode)
