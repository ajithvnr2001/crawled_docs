---
url: https://docs.comfy.org/de/tutorials/partner-nodes/runway/video-generation/
title: Runway Gen4 Turbo in ComfyUI: Workflow f\u00fcr Bild zu Video - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:52.098525+00:00
---

# Runway Gen4 Turbo in ComfyUI: Workflow für Bild zu Video - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/runway/video-generation/

## Auf dieser Seite

Nach oben

  * Wofür Runway Video Generation geeignet ist
    * Eingestellte Workflows und Ersatz
  * Gen4 turbo Bild-zu-Video-Workflow
    * 1\. Workflow-Datei herunterladen
    * 2\. Die Workflow-Ausführung Schritt für Schritt abschließen



Runway

# Runway Gen4 Turbo in ComfyUI: Workflow für Bild zu Video

Seite kopierenSeite kopieren

Erzeugen Sie mit dem Runway Gen4 Turbo Partner-Node in ComfyUI Video aus einem Standbild, mit anpassbarer Dauer und Seitenverhältnis.

Seite kopierenSeite kopieren

Runway ist ein Unternehmen mit Fokus auf generative KI, das leistungsstarke Funktionen zur Videogenerierung bietet. Derzeit hat ComfyUI die Runway API integriert, sodass Sie die zugehörigen Nodes direkt in ComfyUI für die Videogenerierung nutzen können. Derzeit integriert ComfyUI nativ das folgende Runway-Modell zur Videogenerierung:

  * Runway Gen4 turbo



**End of Life (EOL)** : **Runway Gen3a Turbo** und **Runway First-Last-Frame to Video** haben am **30\. Juli 2026** das End of Life erreicht. Runway hat Gen-3 Alpha Turbo an diesem Datum eingestellt. Die zugehörigen Partner-Nodes (`RunwayImageToVideoNodeGen3a`, `RunwayFirstLastFrameNode`) und Workflow-Vorlagen sind veraltet und werden nicht mehr unterstützt.

## Wofür Runway Video Generation geeignet ist

  * **Bild-zu-Video-Generierung** : Der Node `Runway Gen4 turbo` erzeugt aus einem Eingabebild und einem Text-Prompt, der den Videoinhalt beschreibt, ein Video
  * **Anpassbare Videolänge** : Ändern Sie den Parameter `duration`, um die Länge des Videos festzulegen
  * **Anpassbares Seitenverhältnis** : Ändern Sie den Parameter `ratio`, um das Seitenverhältnis des Videos festzulegen



**End of Life (EOL)** : **Runway Gen3a Turbo** und **Runway First-Last-Frame to Video** wurden am **30\. Juli 2026** eingestellt. Runway hat Gen-3 Alpha Turbo an diesem Datum außer Betrieb genommen. Die zugehörigen Partner-Nodes (`RunwayImageToVideoNodeGen3a`, `RunwayFirstLastFrameNode`) und Workflow-Vorlagen sind veraltet und werden nicht mehr unterstützt.

### Eingestellte Workflows und Ersatz

Entfernte Vorlage| Empfohlener Ersatz  
---|---  
`api_runway_gen3a_turbo_image_to_video`| [`api_runway_gen4_turbo_image_to_video`](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_runway_gen4_turbo_image_to_video.json) (Gen4 Turbo)  
`api_runway_first_last_frame`| [Kling 3.0 FLF2V](https://docs.comfy.org/de/tutorials/partner-nodes/kling/kling-3-0) (`api_kling_v3_flf2v`) oder andere First-Last-Frame-Vorlagen  
  
Um die Partner-Nodes zu verwenden, müssen Sie sicherstellen, dass Sie ordnungsgemäß angemeldet sind und sich in einer zulässigen Netzwerkumgebung befinden. Lesen Sie den Abschnitt [Partner Nodes Overview](https://docs.comfy.org/de/tutorials/partner-nodes/overview) der Dokumentation, um die spezifischen Anforderungen für die Verwendung der Partner-Nodes zu verstehen.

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

## Gen4 turbo Bild-zu-Video-Workflow

### 1\. Workflow-Datei herunterladen

Das folgende Video enthält Workflow-Informationen in seinen `metadata`. Bitte laden Sie es herunter und ziehen Sie es in ComfyUI, um den entsprechenden Workflow zu laden. [Workflow-Datei im JSON-Format herunterladen](https://raw.githubusercontent.com/Comfy-Org/example_workflows/refs/heads/main/api_nodes/runway/gen4_turbo_image_to_video/runway_gen4_turo_image_to_video.json) Laden Sie das folgende Bild als Eingabebild herunter ![ComfyUI Runway Gen4 turbo Bild zu Video Eingabebild](https://raw.githubusercontent.com/Comfy-Org/example_workflows/refs/heads/main/api_nodes/runway/gen4_turbo_image_to_video/godfather.jpg)

### 2\. Die Workflow-Ausführung Schritt für Schritt abschließen

![ComfyUI Runway Gen4 turbo Bild zu Video Schritt-für-Schritt-Anleitung](https://mintcdn.com/dripart/OVkvfOwYrH10fL3Y/images/tutorial/api_nodes/runway/runway_gen4_turbo_image_to_video_step_guide.jpg?fit=max&auto=format&n=OVkvfOwYrH10fL3Y&q=85&s=1c2df6f00cd1a0fc221a058621cd1449) Anhand der Zahlen im Bild können Sie die grundlegende Ausführung des Bild-zu-Video-Workflows abschließen:

  1. Laden Sie im Node `Load Image` das bereitgestellte Eingabebild.
  2. Legen Sie im Node `Runway Gen4 turbo` den `prompt` fest, um den Videoinhalt zu beschreiben, ändern Sie den Parameter `duration`, um die Videolänge festzulegen, und ändern Sie den Parameter `ratio`, um das Seitenverhältnis des Videos festzulegen.
  3. Klicken Sie auf die Schaltfläche `Run` oder verwenden Sie die Tastenkombination `Ctrl(cmd) + Enter`, um die Videogenerierung auszuführen.
  4. Nachdem Sie auf die Rückgabe der Ergebnisse durch die API gewartet haben, können Sie das generierte Video im Node `Save Video` ansehen (Rechtsklick zum Speichern). Das entsprechende Video wird außerdem im Verzeichnis `ComfyUI/output/` gespeichert.



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/runway/video-generation.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/runway/video-generation)

[Pruna P-Video Upscale](https://docs.comfy.org/de/tutorials/partner-nodes/pruna/p-video-upscale)[MAGI-2](https://docs.comfy.org/de/tutorials/partner-nodes/sandbase/magi-2)
