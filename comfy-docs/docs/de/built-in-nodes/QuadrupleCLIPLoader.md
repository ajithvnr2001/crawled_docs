---
url: https://docs.comfy.org/de/built-in-nodes/QuadrupleCLIPLoader/
title: CLIP laden (vierfach) - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:38:00.187172+00:00
---

# CLIP laden (vierfach) - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/QuadrupleCLIPLoader/

Loaders

# CLIP laden (vierfach) - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der Quadruple CLIP Loader, QuadrupleCLIPLoader, ist einer der Kern-Nodes von ComfyUI und wurde ursprünglich hinzugefügt

Seite kopierenSeite kopieren

Der Quadruple CLIP Loader, QuadrupleCLIPLoader, ist einer der Kern-Nodes von ComfyUI und wurde ursprünglich hinzugefügt, um das Modell HiDream I1 zu unterstützen. Wenn dieser Node fehlt, versuchen Sie, ComfyUI auf die neueste Version zu aktualisieren, um die Node-Unterstützung sicherzustellen. Er benötigt 4 CLIP-Modelle, die den Parametern `clip_name1`, `clip_name2`, `clip_name3` und `clip_name4` entsprechen, und stellt eine CLIP-Modell-Ausgabe für nachfolgende Nodes bereit. Dieser Node erkennt Modelle im Ordner `ComfyUI/models/text_encoders` und liest außerdem Modelle aus zusätzlichen Pfaden, die in der Datei extra_model_paths.yaml konfiguriert sind. Manchmal müssen Sie nach dem Hinzufügen von Modellen die **ComfyUI-Oberfläche neu laden** , damit sie die Modelldateien im entsprechenden Ordner lesen kann.

> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/QuadrupleCLIPLoader/de.md)

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/QuadrupleCLIPLoader.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/QuadrupleCLIPLoader)

[Load PhotoMaker Model](https://docs.comfy.org/de/built-in-nodes/PhotoMakerLoader)[Style Model laden](https://docs.comfy.org/de/built-in-nodes/StyleModelLoader)
