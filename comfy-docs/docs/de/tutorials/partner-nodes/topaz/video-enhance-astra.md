---
url: https://docs.comfy.org/de/tutorials/partner-nodes/topaz/video-enhance-astra/
title: Topaz Astra Video Creative Upscale - KI-Video-Upscaling - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:52.369456+00:00
---

# Topaz Astra Video Creative Upscale - KI-Video-Upscaling - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/topaz/video-enhance-astra/

## Auf dieser Seite

Nach oben

  * Wofür Topaz Astra Video Creative Upscale geeignet ist
  * Topaz Astra: Video Creative Upscale
    * Workflow-Übersicht
    * Schritte zum Ausführen
  * Loslegen



Topaz

# Topaz Astra Video Creative Upscale - KI-Video-Upscaling

Seite kopierenSeite kopieren

Videos mit Topaz Astra in ComfyUI upscalen: Starlight (Astra) Fast Upscaling mit optionaler apo-8 Frame-Interpolation

Seite kopierenSeite kopieren

Topaz Astra Video Creative Upscale ist in ComfyUI über die Topaz Partner-Nodes verfügbar. Es skaliert Videos mit dem Modell Starlight (Astra) Fast hoch und verbessert sie, optional kombiniert mit apo-8 Frame-Interpolation, um die Bildrate zu erhöhen. Der Workflow akzeptiert MP4-Eingaben und erzeugt verbesserte MP4-Ausgaben.

## Wofür Topaz Astra Video Creative Upscale geeignet ist

  * **Kreatives Video-Upscaling** : Skaliert Videos mit dem Modell Starlight (Astra) Fast hoch und verbessert sie
  * **Optionale Frame-Interpolation** : Wechseln Sie zum Interpolationsmodell apo-8, um die Bildrate zu erhöhen und Bewegungen glatter zu machen
  * **Auflösungsziele** : Ausgabe in FullHD (1080p) oder 4K (2160p)
  * **Einfache Ein- und Ausgabe** : Akzeptiert MP4-Eingaben und erzeugt verbesserte MP4-Ausgaben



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

## Topaz Astra: Video Creative Upscale

Skalieren und verbessern Sie ein Video mit dem Modell Starlight (Astra) Fast, optional mit apo-8 Frame-Interpolation für glattere Bewegungen. ![Vorschau des Workflows Topaz Astra Video Creative Upscale](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_topaz_video_enhance-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Video Upscale: Topaz Astra Fast“ suchen

### Workflow-Übersicht

Dieser Workflow verwendet drei Nodes:

  * **LoadVideo** : stellt das Quellvideo bereit
  * **TopazVideoEnhanceV2** : der zentrale Node, konfiguriert mit dem Upscaler-Modell `Starlight (Astra) Fast`
  * **SaveVideo** : speichert das verbesserte Video



### Schritte zum Ausführen

  1. **Video laden** : Verbinden Sie Ihr MP4-Video mit dem **LoadVideo** -Node
  2. **Upscaler auswählen** : Behalten Sie `Starlight (Astra) Fast` im **TopazVideoEnhanceV2** -Node
  3. **Auflösung festlegen** : `FullHD (1080p)` oder `4K (2160p)`
  4. **Optionale Frame-Interpolation** : Wechseln Sie das Interpolationsmodell auf `apo-8`, um die Bildrate zu erhöhen
  5. **Auf Warteschlange klicken** : Drücken Sie `Ctrl+Enter`, um zu generieren



## Loslegen

  1. ComfyUI auf die neueste Version aktualisieren
  2. Zur Vorlagenbibliothek gehen und nach `Topaz Astra` suchen



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/topaz/video-enhance-astra.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/topaz/video-enhance-astra)

[Starlight Precise 2.5](https://docs.comfy.org/de/tutorials/partner-nodes/topaz/video-enhance-starlight-precise-2-5)[Astra 2](https://docs.comfy.org/de/tutorials/partner-nodes/topaz/astra-2)
