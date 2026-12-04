---
url: https://docs.comfy.org/de/tutorials/image/cosmos/cosmos-predict2-t2i/
title: Cosmos Predict2 in ComfyUI: Text zu Bild generieren - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:40.644261+00:00
---

# Cosmos Predict2 in ComfyUI: Text zu Bild generieren - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/image/cosmos/cosmos-predict2-t2i/

Bild

# Cosmos Predict2 in ComfyUI: Text zu Bild generieren

Seite kopierenSeite kopieren

NVIDIA Cosmos-Predict2 in ComfyUI für Text zu Bild nutzen: Modelle installieren und den Workflow mit einem Prompt abschließen.

Seite kopierenSeite kopieren

Cosmos-Predict2 ist NVIDIAs Foundation-Modell der nächsten Generation für die physische Welt und wurde speziell für hochwertige visuelle Generierungs- und Vorhersageaufgaben in Szenarien der physischen KI entwickelt. Das Modell zeichnet sich durch außergewöhnliche physikalische Genauigkeit, Interaktivität mit der Umgebung und Detailtreue aus und ermöglicht die realistische Simulation komplexer physikalischer Phänomene und dynamischer Szenen. Cosmos-Predict2 unterstützt verschiedene Generierungsmethoden, darunter Text zu Bild (Text2Image) und Video zu Welt (Video2World), und wird vielfach in der industriellen Simulation, im autonomen Fahren, in der Stadtplanung, in der wissenschaftlichen Forschung und in weiteren Bereichen eingesetzt. GitHub:[Cosmos-predict2](https://github.com/nvidia-cosmos/cosmos-predict2) Hugging Face: [Cosmos-Predict2](https://huggingface.co/collections/nvidia/cosmos-predict2-68028efc052239369a0f2959) Diese Anleitung führt Sie durch den Workflow für **Text zu Bild** in ComfyUI. Den Abschnitt zur Videogenerierung finden Sie hier:

## Cosmos Predict2 Video Generation

Cosmos-Predict2 für die Videogenerierung verwenden

  * Lokale Nutzer

  * Cloud-Nutzer




Stellen Sie sicher, dass Ihr ComfyUI aktualisiert ist.

  * [ComfyUI herunterladen](https://www.comfy.org/download)
  * [Aktualisierungsleitfaden](https://docs.comfy.org/de/installation/update_comfyui)

Die Workflows in dieser Anleitung finden Sie in den [Workflow-Vorlagen](https://docs.comfy.org/de/interface/features/template). Wenn Sie sie nicht in den Vorlagen finden, ist Ihr ComfyUI möglicherweise veraltet.Wenn beim Laden eines Workflows Nodes fehlen, kommen folgende Ursachen infrage:

  1. Sie verwenden nicht die neueste ComfyUI-Version (Nightly-Version)
  2. Einige Nodes konnten beim Start nicht importiert werden



  * [Cloud](https://cloud.comfy.org) wird nach der Veröffentlichung der stabilen ComfyUI-Version aktualisiert.

Wenn Sie also in diesem Dokument einen fehlenden Core-Node finden, kann das daran liegen, dass die neuen Core-Nodes noch nicht in der neuesten stabilen Version veröffentlicht wurden. Bitte warten Sie auf die nächste stabile Version.

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/image/cosmos/cosmos-predict2-t2i.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/image/cosmos/cosmos-predict2-t2i)

[Ming Image 0.2](https://docs.comfy.org/de/tutorials/image/ming-image/ming-image-0-1-design)[OmniGen2](https://docs.comfy.org/de/tutorials/image/omnigen/omnigen2)
