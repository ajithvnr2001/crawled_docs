---
url: https://docs.comfy.org/de/tutorials/controlnet/depth-controlnet/
title: Depth ControlNet in ComfyUI: Szenenstruktur steuern - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:39.545189+00:00
---

# Depth ControlNet in ComfyUI: Szenenstruktur steuern - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/controlnet/depth-controlnet/

## Auf dieser Seite

Nach oben

  * Einführung in Tiefenkarten und Depth ControlNet
    * Anwendungsszenarien für Tiefenkarten mit ControlNet
  * Beispiel-Workflow für ControlNet in ComfyUI
    * 1\. Dateien für den ControlNet-Workflow
    * 2\. Modelle installieren
    * 3\. Schrittweise Ausführung des Workflows
  * Tiefensteuerung mit anderen Techniken kombinieren



ControlNet

# Depth ControlNet in ComfyUI: Szenenstruktur steuern

Seite kopierenSeite kopieren

Lesen Sie eine Tiefenkarte, binden Sie sie in ControlNet ein und halten Sie Architektur, Porträts und Produktaufnahmen im gewünschten räumlichen Layout.

Seite kopierenSeite kopieren

## Einführung in Tiefenkarten und Depth ControlNet

Eine Tiefenkarte ist eine besondere Art von Bild, bei der Graustufenwerte den Abstand zwischen Objekten in einer Szene und dem Beobachter oder der Kamera darstellen. In einer Tiefenkarte ist der Graustufenwert umgekehrt proportional zur Entfernung: Hellere Bereiche (näher an Weiß) zeigen Objekte an, die näher liegen, während dunklere Bereiche (näher an Schwarz) Objekte anzeigen, die weiter entfernt sind. ![Tiefenbild](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/controlnet/depth_input.png) Depth ControlNet ist ein ControlNet-Modell, das speziell darauf trainiert wurde, Informationen aus Tiefenkarten zu verstehen und zu nutzen. Es hilft der KI, räumliche Beziehungen korrekt zu interpretieren, und stellt sicher, dass generierte Bilder der durch die Tiefenkarte vorgegebenen räumlichen Struktur entsprechen. Dadurch ist eine präzise Kontrolle über dreidimensionale räumliche Anordnungen möglich.

### Anwendungsszenarien für Tiefenkarten mit ControlNet

Tiefenkarten werden in zahlreichen Szenarien eingesetzt:

  1. **Porträtszenen** : Die räumlichen Beziehungen zwischen Motiven und Hintergründen steuern, um Verzerrungen in kritischen Bereichen wie Gesichtern zu vermeiden
  2. **Landschaftsszenen** : Die Hierarchie zwischen Vordergrund, Mittelgrund und Hintergrund steuern
  3. **Architekturszenen** : Die räumliche Struktur und die perspektivischen Beziehungen von Gebäuden steuern
  4. **Produktpräsentation** : Die Abgrenzung und räumliche Positionierung von Produkten gegenüber ihren Hintergründen steuern

In diesem Beispiel verwenden Sie eine Tiefenkarte, um eine architektonische Visualisierungsszene zu generieren.

## Beispiel-Workflow für ControlNet in ComfyUI

### 1\. Dateien für den ControlNet-Workflow

Laden Sie das untenstehende Workflow-Bild herunter und ziehen Sie es in ComfyUI, um den Workflow zu laden: ![Tiefen-Workflow](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/controlnet/depth_controlnet.png)

Bilder mit Workflow-JSON in ihren Metadaten können direkt in ComfyUI gezogen oder über das Menü `Workflows` -> `Open (ctrl+o)` geladen werden. Dieses Bild enthält bereits Download-Links für die zugehörigen Modelle. Wenn Sie es in ComfyUI ziehen, werden die Downloads automatisch angefragt.

Laden Sie das untenstehende Bild herunter, das wir als Eingabe verwenden: ![Tiefenbild](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/controlnet/depth_input.png)

### 2\. Modelle installieren

Falls Ihr Netzwerk den automatischen Download der entsprechenden Modelle nicht erfolgreich abschließen kann, versuchen Sie bitte, die untenstehenden Modelle manuell herunterzuladen und in die angegebenen Verzeichnisse zu legen:

  * [architecturerealmix_v11.safetensors](https://civitai.com/api/download/models/431755?type=Model&format=SafeTensor&size=full&fp=fp16)
  * [control_v11f1p_sd15_depth_fp16.safetensors](https://huggingface.co/comfyanonymous/ControlNet-v1-1_fp16_safetensors/blob/main/control_v11f1p_sd15_depth_fp16.safetensors?download=true)


    
    
    ComfyUI/
    ├── models/
    │   ├── checkpoints/
    │   │   └── architecturerealmix_v11.safetensors
    │   └── controlnet/
    │       └── control_v11f1p_sd15_depth_fp16.safetensors
    

### 3\. Schrittweise Ausführung des Workflows

![ComfyUI-Workflow: Ablaufdiagramm für Depth-ControlNet](https://mintcdn.com/dripart/TwfNQ2dEaWQA7tIL/images/tutorial/controlnet/flow_diagram_depth.jpg?fit=max&auto=format&n=TwfNQ2dEaWQA7tIL&q=85&s=7bcb7a518e96e88c6ccb73c1a7eb7087)

  1. Stellen Sie sicher, dass `Load Checkpoint` **architecturerealmix_v11.safetensors** laden kann
  2. Stellen Sie sicher, dass `Load ControlNet` **control_v11f1p_sd15_depth_fp16.safetensors** laden kann
  3. Klicken Sie im Node `Load Image` auf `Upload`, um das zuvor bereitgestellte Tiefenbild hochzuladen
  4. Klicken Sie auf die Schaltfläche `Queue` oder verwenden Sie die Tastenkombination `Ctrl(cmd) + Enter`, um die Bilderzeugung auszuführen



## Tiefensteuerung mit anderen Techniken kombinieren

Je nach kreativem Bedarf können Sie Depth ControlNet mit anderen Arten von ControlNet kombinieren, um bessere Ergebnisse zu erzielen:

  1. **Depth + Lineart** : Räumliche Beziehungen beibehalten und gleichzeitig Konturen verstärken, geeignet für Architektur, Produkte und Charakterdesign
  2. **Depth + Pose** : Die Körperhaltung einer Figur steuern und gleichzeitig korrekte räumliche Beziehungen beibehalten, geeignet für Charakterszenen

Weitere Informationen zur gemeinsamen Verwendung mehrerer ControlNet-Modelle finden Sie im Beispiel [Kombinieren von ControlNet-Modellen](https://docs.comfy.org/de/tutorials/controlnet/mixing-controlnets).

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/controlnet/depth-controlnet.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/controlnet/depth-controlnet)

[Pose ControlNet](https://docs.comfy.org/de/tutorials/controlnet/pose-controlnet-2-pass)[Depth T2I Adapter](https://docs.comfy.org/de/tutorials/controlnet/depth-t2i-adapter)
