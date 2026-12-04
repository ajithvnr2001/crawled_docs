---
url: https://docs.comfy.org/de/tutorials/basic/multiple-loras/
title: ComfyUI mit mehreren LoRAs: Loader verketten f\u00fcr gemischte Stile - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:39.393366+00:00
---

# ComfyUI mit mehreren LoRAs: Loader verketten für gemischte Stile - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/basic/multiple-loras/

## Auf dieser Seite

Nach oben

  * Modelle installieren
  * Workflow mit mehreren LoRAs
  * Workflow Schritt für Schritt vervollständigen
  * Selbst ausprobieren



Einfache Beispiele

# ComfyUI mit mehreren LoRAs: Loader verketten für gemischte Stile

Seite kopierenSeite kopieren

Wenden Sie zwei oder mehr LoRA-Modelle gleichzeitig in ComfyUI an, indem Sie Load LoRA-Nodes verketten und Stile und Charaktere in einer Generierung mischen.

Seite kopierenSeite kopieren

In unserem [ComfyUI LoRA-Beispiel](https://docs.comfy.org/de/tutorials/basic/lora) haben wir vorgestellt, wie Sie ein einzelnes LoRA-Modell laden und verwenden, und dabei die Verkettungsmöglichkeit des Nodes erwähnt. ![LoRA-Nodes verketten](https://mintcdn.com/dripart/OltlUSVBSNcJsDMs/images/tutorial/basic/lora/chain_link.png?fit=max&auto=format&n=OltlUSVBSNcJsDMs&q=85&s=905ee3b2883bf67bd986989f57f62caf) Dieses Tutorial zeigt, wie Sie mehrere `Load LoRA`-Nodes verketten, um zwei LoRA-Modelle gleichzeitig anzuwenden: [blindbox_V1Mix](https://civitai.com/models/25995?modelVersionId=32988) und [MoXinV1](https://civitai.com/models/12597?modelVersionId=14856). Der folgende Vergleich zeigt die einzelnen Effekte dieser LoRAs mit identischen Parametern: ![Vergleich der Effekte einzelner LoRAs](https://mintcdn.com/dripart/OltlUSVBSNcJsDMs/images/tutorial/basic/multiple_loras/compare.png?fit=max&auto=format&n=OltlUSVBSNcJsDMs&q=85&s=3f26ac1b06c82aa86bf13062a1409131) Durch das Verketten mehrerer LoRA-Modelle erreichen wir einen gemischten Stil im Endergebnis: ![Ergebnis mit mehreren LoRAs](https://mintcdn.com/dripart/OltlUSVBSNcJsDMs/images/tutorial/basic/multiple_loras/multiple_loras.png?fit=max&auto=format&n=OltlUSVBSNcJsDMs&q=85&s=f96d5ad3564a7ce69c8acc643eab0776)

## Modelle installieren

Laden Sie die Datei [dreamshaper_8.safetensors](https://civitai.com/api/download/models/128713?type=Model&format=SafeTensor&size=pruned&fp=fp16) herunter und legen Sie sie in Ihrem Ordner `ComfyUI/models/checkpoints` ab. Laden Sie die Datei [blindbox_V1Mix.safetensors](https://civitai.com/api/download/models/32988?type=Model&format=SafeTensor&size=full&fp=fp16) herunter und legen Sie sie in Ihrem Ordner `ComfyUI/models/loras` ab. Laden Sie die Datei [MoXinV1.safetensors](https://civitai.com/api/download/models/14856?type=Model&format=SafeTensor&size=full&fp=fp16) herunter und legen Sie sie in Ihrem Ordner `ComfyUI/models/loras` ab.

## Workflow mit mehreren LoRAs

Laden Sie das Bild unten herunter und **ziehen Sie es in ComfyUI** , um den Workflow zu laden: ![ComfyUI-Workflow - Mehrere LoRAs](https://raw.githubusercontent.com/Comfy-Org/example_workflows/refs/heads/main/multiple_loras.png)

Bilder, die Workflow-JSON in ihren Metadaten enthalten, können direkt in ComfyUI gezogen oder über das Menü `Workflows` -> `Open (ctrl+o)` geladen werden.

## Workflow Schritt für Schritt vervollständigen

Folgen Sie den Schritten im untenstehenden Diagramm, damit der Workflow korrekt ausgeführt wird. ![Diagramm des Workflows mit mehreren LoRAs](https://mintcdn.com/dripart/OltlUSVBSNcJsDMs/images/tutorial/basic/multiple_loras/flow_diagram.png?fit=max&auto=format&n=OltlUSVBSNcJsDMs&q=85&s=daa5ef546221542dfe0b2ec8b408f689)

  1. Stellen Sie sicher, dass `Load Checkpoint` **dreamshaper_8.safetensors** lädt
  2. Stellen Sie sicher, dass der erste `Load LoRA` **blindbox_V1Mix.safetensors** lädt
  3. Stellen Sie sicher, dass der zweite `Load LoRA` **MoXinV1.safetensors** lädt
  4. Klicken Sie auf `Queue` oder drücken Sie `Ctrl/Cmd + Enter`, um zu generieren



## Selbst ausprobieren

  1. Passen Sie die Werte für `strength_model` in beiden `Load LoRA`-Nodes an, um den Einfluss jedes LoRA zu steuern
  2. Entdecken Sie weitere LoRAs auf [CivitAI](https://civitai.com/models) und erstellen Sie eigene Kombinationen



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/basic/multiple-loras.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/basic/multiple-loras)

[LoRA](https://docs.comfy.org/de/tutorials/basic/lora)[Batch-Generierung](https://docs.comfy.org/de/tutorials/basic/batch-generation)
