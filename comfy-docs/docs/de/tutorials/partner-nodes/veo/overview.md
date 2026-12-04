---
url: https://docs.comfy.org/de/tutorials/partner-nodes/veo/overview/
title: Videoerstellung mit Google Veo in ComfyUI - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:52.951703+00:00
---

# Videoerstellung mit Google Veo in ComfyUI - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/veo/overview/

## Auf dieser Seite

Nach oben

  * Zentrale Funktionen
  * Modelle



Veo

# Videoerstellung mit Google Veo in ComfyUI

Seite kopierenSeite kopieren

Erzeugen Sie Video mit Google DeepMinds Veo 3.1 in ComfyUI: 4K mit nativem Audio, in den Tarifen Standard, Fast und Lite.

Seite kopierenSeite kopieren

**Veo 3.1** von Google DeepMind generiert Video mit synchronisiertem nativem Audio über ComfyUI Partner-Nodes. Das Rendering läuft also auf Googles Servern, und die Ausgabe lässt sich direkt in die Upscaling-, Audio- und Compositing-Nodes von ComfyUI weiterverarbeiten.

## Zentrale Funktionen

  * **4K-Video in Kinoqualität** : Veo 3.1 rendert bis zu 4K-Auflösung mit natürlicher Beleuchtung und realistischer Bewegung.
  * **Synchrones natives Audio** : Das Ausgabevideo enthält synchronisiertes Audio, sodass kein separater Audio-Durchlauf abgestimmt werden muss.
  * **Drei Geschwindigkeitsstufen** : Standard, Fast und Lite tauschen Qualität und Latenz gegen Kosten, was sowohl für finale Renderings als auch für schnelle Iterationen geeignet ist.
  * **Bildsteuerung** : Der Text-zu-Video-Node akzeptiert optional ein Referenzbild, und ein eigener Node animiert zwischen einem ersten und einem letzten Frame.
  * **Nahtlose ComfyUI-Pipeline** : Verketten Sie die Ausgabe von Veo mit Upscaling-, Audio- und Compositing-Nodes, ohne Dateien zu exportieren.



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

## Modelle

Veo 3.1 ist das aktuelle Modell in ComfyUI. Veo 2.0 wurde eingestellt: Der Node wurde in ComfyUI #15883 entfernt und der Workflow archiviert, daher dient diese Seite nur als Referenz.

## Veo 3.1

Text zu Video mit nativem Audio. Tarife Standard, Fast und Lite.

## Veo 2.0

Eingestelltes Bild-zu-Video-Modell, nur als Referenz erhalten.

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/veo/overview.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/veo/overview)

[Video-Nodes](https://docs.comfy.org/de/tutorials/partner-nodes/veed/veed-video)[Veo 3.1](https://docs.comfy.org/de/tutorials/partner-nodes/veo/veo-3-1)
