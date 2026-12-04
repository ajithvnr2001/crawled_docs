---
url: https://docs.comfy.org/de/tutorials/partner-nodes/topaz/astra-2/
title: Astra 2 - Kreatives Upscaling f\u00fcr Diffusion-Videos - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:52.049143+00:00
---

# Astra 2 - Kreatives Upscaling für Diffusion-Videos - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/topaz/astra-2/

## Auf dieser Seite

Nach oben

  * Was ist Astra 2?
  * Modellübersicht
  * Was Astra 2 gut kann
  * Verwandte Themen
  * In ComfyUI
  * Beispiel-Workflow



Topaz

# Astra 2 - Kreatives Upscaling für Diffusion-Videos

Seite kopierenSeite kopieren

Was Astra 2 in ComfyUI für Ihre Videos leistet, plus kreatives Upscaling mit Kontrolle über Detail und Stil.

Seite kopierenSeite kopieren

Verbessertes kreatives Upscaling für GenAI-Videos, mit erweiterter Kontrolle über Detail und Stil.

## Was ist Astra 2?

**Wenn Sie neu hier sind:** Astra 2 ist auf **KI-generierte und stilisierte Videos** ausgerichtet. Reines Upscaling vergrößert und schärft überwiegend die vorhandenen Pixel; Astra 2 kann **plausible neue Details und Texturen hinzufügen** , wo die Quelle weich ist, sodass der Clip reicher wirkt und nicht nur größer.

## Modellübersicht

Es baut auf Astra 1 auf und bietet eine klarere Kontrolle darüber, wie Details und Stilisierung entstehen (Kreativität, Schärfe, optionale **beschreibende** Prompts, keine Schrittlisten). Gut geeignet für: stilisiertes Material und GenAI-Material, Weitwinkelaufnahmen und Szenen mit wenigen Details sowie Material, das übermäßig glatt wirkt, bis die Textur wiederhergestellt ist.

## Was Astra 2 gut kann

  * **Fügt Textur und Details hinzu** : Nicht nur Schärfung.
  * **Steuerbarer Look** : Kreativität, Schärfe, optionale Prompt-Guidance.
  * **Stilisiert & Weitwinkel**: Wo abgeleitete Details zählen.



## Verwandte Themen

  * [Video-Upscaling in ComfyUI](https://docs.comfy.org/de/tutorials/utility/video-upscale): Hilfestellung bei der Wahl eines Upscaling-Ansatzes.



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

## In ComfyUI

Verwenden Sie **Topaz Video Enhance**. **Topaz Video Enhance (Legacy)** bietet **Astra 2** nicht an. Stellen Sie den Upscaler auf **Astra 2** und die Auflösung auf **FullHD** oder **4K** ein; die Eingabe muss **MP4** sein. Optionaler **Prompt** : max. **450** Frames (~15 s bei 30 fps). Leerer Prompt: bis zu **9000** Frames. Erweitern Sie bei Bedarf die erweiterten Steuerelemente für **Sharp** und **Realism**.

## Beispiel-Workflow

**Load Video** → **Topaz Video Enhance** → **Save Video**. Wählen Sie nach dem Öffnen der Vorlage **Astra 2** beim Upscaler aus, falls eine andere Voreinstellung ausgewählt ist. ![Astra 2 Workflow-Vorschau](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_topaz_astra2-1.webp)

## Auf Comfy Cloud ausführen

Öffnen Sie den Workflow direkt auf Comfy Cloud.

## Workflow herunterladen

Laden Sie das Workflow-JSON für lokales ComfyUI herunter.

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/topaz/astra-2.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/topaz/astra-2)

[Video Enhance Astra](https://docs.comfy.org/de/tutorials/partner-nodes/topaz/video-enhance-astra)[Fabric H3](https://docs.comfy.org/de/tutorials/partner-nodes/veed/veed-fabric-h3)
