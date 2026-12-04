---
url: https://docs.comfy.org/de/tutorials/partner-nodes/wan/wan2-7/
title: Wan2.7 in ComfyUI: T2V, I2V, R2V und Videobearbeitung - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:53.658476+00:00
---

# Wan2.7 in ComfyUI: T2V, I2V, R2V und Videobearbeitung - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/wan/wan2-7/

## Auf dieser Seite

Nach oben

  * Wofür Wan2.7 geeignet ist
  * Highlights
  * Wan2.7 Bild zu Video
  * Wan2.7 Text zu Video
  * Wan2.7 Referenz zu Video
  * Wan2.7 Video-Bearbeitung



Wan

# Wan2.7 in ComfyUI: T2V, I2V, R2V und Videobearbeitung

Seite kopierenSeite kopieren

Videos mit Wan2.7 über ComfyUI Partner-Nodes generieren: Bild zu Video, Text zu Video, Referenz zu Video, Videofortsetzung und Prompt-basierte Bearbeitung.

Seite kopierenSeite kopieren

Wan2.7 ist Alibabas neuestes Video-Generierungsmodell und jetzt in ComfyUI über Partner-Nodes verfügbar. Es ist ein umfassendes Upgrade gegenüber Version 2.6 mit deutlichen Verbesserungen bei Bildqualität, Audio, Bewegungsdynamik, Stilisierung und Konsistenz. Dieses Release bringt eine vollständig überarbeitete multimodale Video-Pipeline direkt in Ihren Node-Graph. Sie unterstützt Text-, Bild-, Audio- und Video-Eingänge über fünf Aufgabentypen hinweg.

## Wofür Wan2.7 geeignet ist

  * **Bild zu Video** : Generierung aus dem ersten Frame, aus erstem und letztem Frame sowie audiogesteuerte Generierung
  * **Text zu Video** : Reine Text-Prompts mit optionaler Audio-Eingabe und Multi-Shot-Erzählung
  * **Video-Fortsetzung** : Einen vorhandenen Clip mit neuen Inhalten erweitern, gesteuert durch einen Text-Prompt
  * **Referenz zu Video** : Referenzieren sowohl das visuelle Erscheinungsbild als auch die Stimmklangfarbe einer Person; unterstützt bis zu 5 Eingaben mit echten Personen sowie Interaktionen zwischen mehreren Charakteren
  * **Videobearbeitung** : Videos über Text-Prompts, Referenzbild oder Style-Transfer bearbeiten oder replizieren



## Highlights

  * Unterstützt bis zu **5 Eingänge für Bilder realer Personen** für Szenen mit mehreren Charakteren
  * Referenz der Stimmklangfarbe für eine konsistente audio-visuelle Identität
  * Bildgenerierung auf Basis eines 3x3-Rasters
  * Deutliche Verbesserungen bei Bewegungsdynamik, Stilisierung und Konsistenz gegenüber Wan2.6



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

## Wan2.7 Bild zu Video

Generieren Sie Videos aus Bildeingängen. Unterstützt die Modi Erstes Bild, Erstes + letztes Bild sowie audiogesteuerte Generierung. ![Wan2.7 I2V Workflow-Vorschau](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_wan2_7_i2v-1.webp)

## Wan2.7 I2V Workflow

Laden Sie die Workflow-Datei für Wan2.7 Bild zu Video herunter.

## Wan2.7 I2V in Comfy Cloud ausführen

Testen Sie den Bild-zu-Video-Workflow direkt auf Comfy Cloud.

## Wan2.7 Text zu Video

Generieren Sie Video aus reinen Text-Prompts. Optional können Sie Audio-Eingaben und Multi-Shot-Narration für ein reichhaltigeres Storytelling hinzufügen. ![Vorschau des Wan2.7 T2V Workflows](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_wan2_7_t2v-1.webp)

## Wan2.7 T2V Workflow

Laden Sie die Workflow-Datei für Wan2.7 Text zu Video herunter.

## Wan2.7 T2V auf Comfy Cloud ausführen

Testen Sie den Text zu Video Workflow sofort auf Comfy Cloud.

## Wan2.7 Referenz zu Video

Verwenden Sie Referenzbilder für das Erscheinungsbild einer Person zusammen mit einer optionalen Referenz zur Stimmklangfarbe. Unterstützt bis zu 5 Eingaben mit realen Personen für Szenen mit mehreren Charakteren. ![Wan2.7 R2V Workflow-Vorschau](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_wan2_7_r2v-1.webp)

## Wan2.7 R2V Workflow

Laden Sie die Workflow-Datei für Wan2.7 Reference-to-Video herunter.

## Wan2.7 R2V in der Cloud ausführen

Testen Sie den Reference-to-Video-Workflow direkt auf Comfy Cloud.

## Wan2.7 Video-Bearbeitung

Bearbeiten oder replizieren Sie vorhandene Videos mit Text-Prompts, einem Referenzbild oder Style Transfer. ![Vorschau des Wan2.7 Video Edit Workflows](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_wan2_7_video_edit-1.webp)

## Wan2.7 Video Edit Workflow

Laden Sie die Workflow-Datei für Wan2.7 Video Edit herunter.

## Wan2.7 Video Edit auf Comfy Cloud ausführen

Testen Sie den Video Edit Workflow direkt auf Comfy Cloud.

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/wan/wan2-7.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/wan/wan2-7)

[Wan3 0](https://docs.comfy.org/de/tutorials/partner-nodes/wan/wan3-0)[WaveSpeed](https://docs.comfy.org/de/tutorials/partner-nodes/wavespeed/overview)
