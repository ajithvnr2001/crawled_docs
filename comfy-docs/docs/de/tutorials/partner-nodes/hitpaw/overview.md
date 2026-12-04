---
url: https://docs.comfy.org/de/tutorials/partner-nodes/hitpaw/overview/
title: Bilder und Videos mit HitPaw verbessern - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:47.289134+00:00
---

# Bilder und Videos mit HitPaw verbessern - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/hitpaw/overview/

## Auf dieser Seite

Nach oben

  * Wichtige Funktionen
  * Modelle



HitPaw

# Bilder und Videos mit HitPaw verbessern

Seite kopierenSeite kopieren

Bilder und Videos mit den KI-Modellen von HitPaw in ComfyUI verbessern und hochskalieren, inklusive Workflows für Bild- und Videoverbesserung.

Seite kopierenSeite kopieren

HitPaw bringt KI-Bild- und Videoverbesserung in Produktionsqualität als native Nodes in ComfyUI. Die Modelle für **Bildverbesserung** und **Videoverbesserung** übernehmen Upscaling, Denoising und Restaurierung mit minimalem Konfigurationsaufwand. Alles läuft über ComfyCloud, eine lokale GPU ist nicht erforderlich.

## Wichtige Funktionen

  * **Allgemeine Bildverbesserung** : Multifunktionales KI-Upscaling und Restaurierung, das Rauschen, Unschärfe, Artefakte und niedrige Auflösung bei Fotos, Renderings und KI-generierten Bildern behebt.
  * **Videoverbesserung** : Frame-für-Frame-Upscaling und Denoising von Videos mit zeitlicher Konsistenz, geeignet für komprimiertes Filmmaterial, Bildschirmaufnahmen und Archivvideos.
  * **Inhaltsbewusste Verarbeitung** : Erkennt automatisch den Inhaltstyp des Bildes (Porträt, Landschaft, Text usw.) und wendet optimierte Verbesserungsstrategien für natürliche Ergebnisse an.
  * **Keine lokale GPU erforderlich** : Die gesamte Verarbeitung läuft auf der Infrastruktur von ComfyCloud und entlastet Ihre lokale Hardware für andere Aufgaben.
  * **Minimaler Konfigurationsaufwand** : Einfache Drop-in-Nodes, die ohne umfangreiches Parameter-Tuning zuverlässige Ergebnisse liefern, ideal zur Integration in größere ComfyUI-Pipelines.
  * **Breite Formatunterstützung** : Kompatibel mit gängigen Bild- und Videoformaten und damit ein vielseitiger Nachbearbeitungsschritt für jeden ComfyUI-Workflow.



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

HitPaw bietet in ComfyUI zwei KI-Workflows zur Verbesserung: einen für Bilder und einen für Videos. Beide sind als einfache Drop-in-Nodes mit minimalem Konfigurationsaufwand konzipiert und eignen sich zur Integration in jede Pipeline.

## HitPaw Bildverbesserung

Multifunktionales KI-Upscaling und Restaurierung von Bildern.

## HitPaw Videobearbeitung

Frame-für-Frame-Upscaling und Denoising von Videos.

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/hitpaw/overview.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/hitpaw/overview)

[Grok Image Quality](https://docs.comfy.org/de/tutorials/partner-nodes/grok/grok-image-quality)[HitPaw Image Enhance](https://docs.comfy.org/de/tutorials/partner-nodes/hitpaw/hitpaw-image-enhance)
