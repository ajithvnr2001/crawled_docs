---
url: https://docs.comfy.org/de/built-in-nodes/VAESave/
title: VAESave - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:38:24.826879+00:00
---

# VAESave - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/VAESave/

Merging

# VAESave - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der VAESave-Node dient zum Speichern von VAE-Modellen zusammen mit ihren Metadaten, einschließlich Prompts und zusätzlicher PNG-Informationen

Seite kopierenSeite kopieren

Der VAESave-Node dient zum Speichern von VAE-Modellen zusammen mit ihren Metadaten, einschließlich Prompts und zusätzlicher PNG-Informationen, in einem angegebenen Ausgabeverzeichnis. Er kapselt die Funktionalität, den Modellzustand und zugehörige Informationen in einer Datei zu serialisieren, was die Bewahrung und Weitergabe trainierter Modelle erleichtert.

## Eingaben

Parameter| Beschreibung| Datentyp  
---|---|---  
`vae`| Das zu speichernde VAE-Modell. Dieser Parameter ist entscheidend, da er das Modell repräsentiert, dessen Zustand serialisiert und gespeichert werden soll.| VAE  
`filename_prefix`| Ein Präfix für den Dateinamen, unter dem das Modell und seine Metadaten gespeichert werden. Dies ermöglicht eine organisierte Speicherung und ein einfaches Auffinden von Modellen.| STRING  
  
## Ausgaben

Der Node hat keine Ausgabetypen.

> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/VAESave/de.md)

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/VAESave.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/VAESave)

[LoRA-Gewichte speichern](https://docs.comfy.org/de/built-in-nodes/SaveLoRA)[Model Merge MiniMax H3](https://docs.comfy.org/de/built-in-nodes/ModelMergeMiniMaxH3)
