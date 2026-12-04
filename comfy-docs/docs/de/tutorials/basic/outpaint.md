---
url: https://docs.comfy.org/de/tutorials/basic/outpaint/
title: Outpainting in ComfyUI: Ein Bild \u00fcber seine R\u00e4nder hinaus erweitern - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:39.265844+00:00
---

# Outpainting in ComfyUI: Ein Bild über seine Ränder hinaus erweitern - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/basic/outpaint/

## Auf dieser Seite

Nach oben

  * Über Outpainting
  * Beispiel-Workflow für Outpainting in ComfyUI: Erklärung
    * Vorbereitung
    * 1\. Modell installieren
    * 2\. Eingabebild
    * 3\. Outpainting-Workflow
    * Erklärung zur Nutzung des Outpainting-Workflows
    * Node „Pad Image for outpainting“
    * Eingabeparameter
    * Ausgabeparameter
    * Inhalt der Node-Ausgaben



Einfache Beispiele

# Outpainting in ComfyUI: Ein Bild über seine Ränder hinaus erweitern

Seite kopierenSeite kopieren

Erweitern Sie den Canvas mit dem Node Pad Image for Outpainting und einem Inpainting-Modell, sodass die neuen Kanten zum Originalbild passen.

Seite kopierenSeite kopieren

Diese Anleitung führt Sie in das Konzept des Outpaintings in der KI-Bildgenerierung ein und zeigt Ihnen, wie Sie einen Outpainting-Workflow in ComfyUI erstellen. Wir behandeln:

  * Verwenden eines Outpainting-Workflows, um ein Bild zu erweitern
  * Outpainting-bezogene Nodes in ComfyUI verstehen und verwenden
  * Beherrschen des grundlegenden Outpainting-Prozesses



## Über Outpainting

In der KI-Bildgenerierung gibt es häufig Situationen, in denen ein vorhandenes Bild eine gute Komposition hat, aber die Canvas-Fläche zu klein ist, sodass der Canvas erweitert werden muss, um eine größere Szene zu erhalten. Genau hier kommt Outpainting ins Spiel. Grundsätzlich werden ähnliche Inhalte wie bei [Inpainting](https://docs.comfy.org/de/tutorials/basic/inpaint) benötigt, aber wir verwenden andere Nodes, um die **Maskierung zu erstellen**. Anwendungsfälle für Outpainting sind:

  * **Szenenerweiterung:** Erweitern Sie den Szenenbereich des Originalbilds, um eine vollständigere Umgebung zu zeigen
  * **Kompositionsanpassung:** Optimieren Sie die Gesamtkomposition durch Erweitern des Canvas
  * **Inhaltsergänzung:** Fügen Sie dem Originalbild weitere zugehörige Szenenelemente hinzu



## Beispiel-Workflow für Outpainting in ComfyUI: Erklärung

### Vorbereitung

#### 1\. Modell installieren

Laden Sie die folgende Modelldatei herunter und speichern Sie sie im Verzeichnis `ComfyUI/models/checkpoints`:

  * [512-inpainting-ema.safetensors](https://huggingface.co/Comfy-Org/stable_diffusion_2.1_repackaged/blob/main/512-inpainting-ema.safetensors)



#### 2\. Eingabebild

Bereiten Sie ein Bild vor, das Sie erweitern möchten. In diesem Beispiel verwenden wir das folgende Bild: ![ComfyUI Outpainting: Eingabebild](https://mintcdn.com/dripart/OltlUSVBSNcJsDMs/images/tutorial/basic/outpaint/input.png?fit=max&auto=format&n=OltlUSVBSNcJsDMs&q=85&s=70f072d92be155e740f8763e0265240f)

#### 3\. Outpainting-Workflow

Laden Sie das untenstehende Bild herunter und **ziehen Sie es in ComfyUI** , um den Workflow zu laden: ![ComfyUI Outpainting-Workflow](https://raw.githubusercontent.com/Comfy-Org/example_workflows/refs/heads/main/image/basic/outpaint.png)

Bilder, die Workflow-JSON in ihren Metadaten enthalten, können direkt in ComfyUI gezogen oder über das Menü `Workflows` -> `Open (ctrl+o)` geladen werden.

### Erklärung zur Nutzung des Outpainting-Workflows

![ComfyUI Outpainting-Workflowdiagramm](https://mintcdn.com/dripart/OltlUSVBSNcJsDMs/images/tutorial/basic/outpaint/outpainting_workflow.jpg?fit=max&auto=format&n=OltlUSVBSNcJsDMs&q=85&s=b56842f634fedc85c66bccd0ead52bb6) Die wichtigsten Schritte des Outpainting-Workflows sind:

  1. Laden Sie die lokal installierte Modelldatei im Node `Load Checkpoint`
  2. Klicken Sie im Node `Load Image` auf die Schaltfläche `Upload`, um Ihr Bild hochzuladen
  3. Klicken Sie auf die Schaltfläche `Queue` oder verwenden Sie die Tastenkombination `Ctrl + Enter`, um die Bilderzeugung auszuführen

In diesem Workflow verwenden wir hauptsächlich den Node `Pad Image for outpainting`, um Richtung und Reichweite der Bild-Erweiterung zu steuern. Dies ist eigentlich ein [Inpaint](https://docs.comfy.org/de/tutorials/basic/inpaint)-Workflow, aber wir verwenden andere Nodes, um die Maskierung zu erstellen.

### Node „Pad Image for outpainting“

![Node Pad Image for Outpainting](https://mintcdn.com/dripart/Rig0_LOInmwVbVSB/images/comfy_core/image/pad_image_for_outpainting.jpg?fit=max&auto=format&n=Rig0_LOInmwVbVSB&q=85&s=9a9eaf8b01a18692b50a684cbff5d8e1) Dieser Node nimmt ein Eingabebild entgegen und gibt ein erweitertes Bild mit einer entsprechenden Maskierung aus, wobei die Maskierung anhand der Node-Parameter erstellt wird.

#### Eingabeparameter

Parametername| Funktion  
---|---  
`image`| Eingabebild  
`left`| Auffüllmenge links  
`top`| Auffüllmenge oben  
`right`| Auffüllmenge rechts  
`bottom`| Auffüllmenge unten  
`feathering`| Steuert die Weichheit des Übergangs zwischen dem Originalbild und der hinzugefügten Auffüllung; höhere Werte erzeugen weichere Übergänge  
  
#### Ausgabeparameter

Parametername| Funktion  
---|---  
`image`| Die Ausgabe `image` ist das aufgefüllte Bild  
`mask`| Die Ausgabe `mask` kennzeichnet den Bereich des Originalbilds und den hinzugefügten Auffüllbereich  
  
#### Inhalt der Node-Ausgaben

Nach der Verarbeitung durch den Node `Pad Image for outpainting` sehen die Vorschau des Ausgabebilds und der Maskierung wie folgt aus: ![Ergebnisse des Nodes Pad Image for Outpainting](https://mintcdn.com/dripart/OltlUSVBSNcJsDMs/images/tutorial/basic/outpaint/pad_Image_for_outpainting_result.jpg?fit=max&auto=format&n=OltlUSVBSNcJsDMs&q=85&s=cc8fd3e8159dca0e8abf9def1bfe6d39) Sie können die entsprechenden Ausgaben sehen:

  * Die Ausgabe `Image` ist das erweiterte Bild
  * Die Ausgabe `Mask` ist die Maskierung, die die Erweiterungsbereiche markiert



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/basic/outpaint.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/basic/outpaint)

[Inpaint](https://docs.comfy.org/de/tutorials/basic/inpaint)[Upscale](https://docs.comfy.org/de/tutorials/basic/upscale)
