---
url: https://docs.comfy.org/de/tutorials/partner-nodes/wavespeed/overview/
title: WaveSpeed in ComfyUI: Upscaling f\u00fcr Bilder und Videos - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:53.600919+00:00
---

# WaveSpeed in ComfyUI: Upscaling für Bilder und Videos - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/wavespeed/overview/

## Auf dieser Seite

Nach oben

  * Wichtige Funktionen
  * Modelle



WaveSpeed

# WaveSpeed in ComfyUI: Upscaling für Bilder und Videos

Seite kopierenSeite kopieren

Videos hochskalieren und Bilder in ComfyUI mit WaveSpeed restaurieren: FLSH-VSR, SeedVR2 und allgemeines Upscaling.

Seite kopierenSeite kopieren

WaveSpeed ist eine leistungsstarke KI-Plattform zur Medienverbesserung, die jetzt als native Workflow-Nodes in ComfyUI verfügbar ist. Sie bietet **Bild-Upscaling** und **SeedVR2 AI image fix** für Fotos sowie **FLSH-VSR Video-Upscaling**. Alles läuft über ComfyCloud, ohne dass eine lokale GPU erforderlich ist.

## Wichtige Funktionen

  * **FLSH-VSR Video-Upscaling** : Zeitlich kohärente KI-Video-Superauflösung, die Details über die Frames hinweg konsistent hält. Ideal für Archivierung, KI-Videoverbesserung und die Konvertierung von SD zu HD.
  * **Allgemeines Bild-Upscaling** : Vielseitige Bildvergrößerung und Qualitätsverbesserung für Fotos, digitale Kunst, Renderings und Screenshots.
  * **SeedVR2 AI image fix** : Diffusionsbasiertes Restaurierungsmodell zur Wiederherstellung beschädigter, degradierter oder minderwertiger Bilder, einschließlich der Reparatur alter Fotos, der Entfernung von Rauschen und Artefakten sowie der Rekonstruktion verlorener Details.
  * **Keine lokale GPU erforderlich** : Die gesamte Verarbeitung läuft auf der Infrastruktur von ComfyCloud, sodass Ihre lokale Hardware für Generierung und Komposition frei bleibt.
  * **Einfache Pipeline-Integration** : Unkomplizierte Drop-in-Nodes, die als abschließender Verbesserungsschritt oder als vorbereitende Zwischenstufe in jedem ComfyUI-Workflow dienen.
  * **Breite Inhaltskompatibilität** : Die Modelle verarbeiten unterschiedliche Eingabetypen, darunter Fotos, KI-Kunst, Videoframes und komprimierte Bilder aus dem Web.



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

WaveSpeed bietet in ComfyUI zwei Modellgruppen. Die Gruppe **Upscale** umfasst allgemeines Bild-Upscaling und die SeedVR2-Restaurierung, während **FlashVSR** zeitlich kohärente Video-Superauflösung bietet.

## WaveSpeed Upscale

Allgemeines Bild-Upscaling und KI-Bildrestaurierung mit SeedVR2.

## WaveSpeed FlashVSR

Zeitlich kohärentes KI-Video-Upscaling.

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/wavespeed/overview.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/wavespeed/overview)

[Wan2 7](https://docs.comfy.org/de/tutorials/partner-nodes/wan/wan2-7)[WaveSpeed Upscale](https://docs.comfy.org/de/tutorials/partner-nodes/wavespeed/wavespeed-upscale)
