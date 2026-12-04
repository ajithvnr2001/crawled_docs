---
url: https://docs.comfy.org/de/tutorials/partner-nodes/happyhorse/happyhorse1-1/
title: HappyHorse 1.1 Videogenerierung in ComfyUI - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:46.603726+00:00
---

# HappyHorse 1.1 Videogenerierung in ComfyUI - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/happyhorse/happyhorse1-1/

## Auf dieser Seite

Nach oben

  * Was HappyHorse 1.1 gut kann
  * HappyHorse 1.1 Text zu Video
  * HappyHorse 1.1 Bild zu Video
  * HappyHorse 1.1 reference-to-video
  * Erste Schritte



HappyHorse

# HappyHorse 1.1 Videogenerierung in ComfyUI

Seite kopierenSeite kopieren

HappyHorse 1.1 über ComfyUI Partner-Nodes für Bild zu Video, Text zu Video und Referenz zu Video mit synchronem Audio und Multi-Shot-Szenen.

Seite kopierenSeite kopieren

HappyHorse 1.1 ist die neueste Version von Alibabas produktionsreifem Modell zur Video-Generierung und jetzt in ComfyUI als Partner Node verfügbar. Es wurde für die kreative Produktion in der Praxis entwickelt: kurze Episodenserien, E-Commerce-Werbespots, Marken-Marketing-Inhalte und Zwischensequenzen in Spielen. Ein herausragendes Merkmal ist die **native synchronisierte Audio-Generierung** : HappyHorse 1.1 erzeugt Dialoge, Toneffekte und Hintergrundmusik in einem einzigen Render-Durchlauf, wobei das Audio eng an die visuelle Zeitachse gebunden ist. Zusätzliche Audio-Schritte sind nicht nötig. Version 1.1 zielt auf fünf produktionskritische Kernfähigkeiten: dynamische, ausdrucksstarke Bewegung, konsistente Charakterdarstellung, zuverlässige Prompt-Treue, stabile Textdarstellung und authentische filmische Bildkomposition.

## Was HappyHorse 1.1 gut kann

  * **Native Audio-Video-Synchronisierung** : Dialog, SFX und Hintergrundmusik in einem Durchgang (ohne zusätzliche Schritte)
  * **Drei Erstellungswege** : Text zu Video (T2V), Bild zu Video (I2V), Referenz zu Video (R2V)
  * **R2V mit mehreren Bildern** : Bis zu **9 Referenzbilder** pro Generierung bei erhaltener Identität
  * **Konsistenz bei mehreren Charakteren** : Mehrere Charakterreferenzen bleiben klar getrennt, ohne visuelle Kreuzkontamination
  * **Trennung von Charakter und Szene** : Übergeben Sie Charaktere und Szenen als unabhängige Referenzen; die Charaktere bleiben konsistent, während sich der Hintergrund ändert
  * **Prompts mit langem Kontext** : Verarbeitet Prompts mit mehr als 2.500 Zeichen; ein einzelner Prompt kann 6–8 aufeinanderfolgende Szenen beschreiben, wobei das Modell die Zeit autonom einteilt und die Kamerawinkel wechselt
  * **Filmische Sprache** : Vollständige Unterstützung für Schuss-Gegenschuss, Tracking-Shot und kohärente Übergänge und ein stimmiges Tempo zwischen den Einstellungen
  * **Flexible Ausgabe** : 720p und 1080p, 3–15 Sekunden, Seitenverhältnisse 16:9 / 9:16 / 1:1 / 4:3 / 3:4 / 21:9 und mehr
  * **Produktionsreifes Bildmaterial** : Behebt die Probleme mit glänzender Haut und Überschärfung aus v1.0 für natürlich wirkende Nahaufnahmen und Serieninhalte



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

## HappyHorse 1.1 Text zu Video

Erstellen Sie eine komplette Szene von Grund auf. Stil, Aufnahmegröße, Beleuchtung, Handlung und Audio steuern Sie vollständig über den Prompt. HappyHorse 1.1 liefert ein einzelnes Video, in dem Dialog, Soundeffekte und Musik bereits enthalten sind.

## HappyHorse 1.1 T2V in Comfy Cloud ausführen

Testen Sie den Text-zu-Video-Workflow sofort in Comfy Cloud.

## HappyHorse 1.1 T2V Workflow herunterladen

Laden Sie die Workflow-JSON herunter oder suchen Sie in der Vorlagenbibliothek nach „HappyHorse 1.1: Text to Video“.

![Vorschau des HappyHorse 1.1 Text-zu-Video-Workflows](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_happyhorse1_1_t2v-1.webp)

## HappyHorse 1.1 Bild zu Video

Animieren Sie ein statisches erstes Einzelbild. Das Bild gibt den Look bereits vor, daher beschreiben Sie die Bewegung und die Kamerafahrt. HappyHorse 1.1 gibt ein Video zurück, in dem das Audio bereits enthalten ist.

## HappyHorse 1.1 I2V in der Cloud ausführen

Testen Sie den Bild-zu-Video-Workflow sofort auf Comfy Cloud.

## HappyHorse 1.1 I2V Workflow herunterladen

Laden Sie das Workflow-JSON herunter oder suchen Sie in der Vorlagenbibliothek nach „HappyHorse 1.1“.

## Beispielbild herunterladen

Holen Sie sich das Beispiel-Eingabebild für diesen Workflow.

![Vorschau des HappyHorse 1.1 Bild-zu-Video-Workflows](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_happyhorse1_1_i2v-1.webp)

## HappyHorse 1.1 reference-to-video

Inszenieren Sie ein Bühnenstück mit mehreren Charakteren. Ordnen Sie Charaktere und Szenen Referenzbildern zu und führen Sie sie dann durch ein Storyboard mit Zeitstempeln und Dialog pro Charakter. Bis zu 9 Referenzbilder pro Generierung, wobei Charakter- und Szenenreferenzen getrennt sind, damit Charaktere bei Hintergrundwechseln konsistent bleiben.

## HappyHorse 1.1 R2V auf Cloud ausführen

Testen Sie den Workflow für Referenz-zu-Video sofort auf Comfy Cloud.

## HappyHorse 1.1 R2V Workflow herunterladen

Laden Sie das Workflow-JSON herunter oder suchen Sie in der Vorlagenbibliothek nach „HappyHorse 1.1: Reference to Video“.

## Charakterreferenz herunterladen

Holen Sie sich das Beispielbild für die Charakterreferenz.

## Szenenreferenz herunterladen

Holen Sie sich das Beispielbild für die Szenenreferenz.

![Vorschau des Workflows für HappyHorse 1.1 Referenz-zu-Video](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_happyhorse1_1_r2v-1.webp)

## Erste Schritte

  1. Aktualisieren Sie ComfyUI auf die neueste Version
  2. Finden Sie die HappyHorse Nodes über die Node-Bibliothek (suchen Sie nach „HappyHorse“) oder laden Sie eine fertige Vorlage aus der Vorlagen-Bibliothek
  3. Wählen Sie Ihren Modus: Text zu Video, Bild zu Video oder Referenz zu Video
  4. Fügen Sie Ihren Prompt und eventuelle Referenzbilder ein und starten Sie dann den Lauf
  5. Die Ausgabe enthält bereits Audio in 720p oder 1080p



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/happyhorse/happyhorse1-1.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/happyhorse/happyhorse1-1)

[Grok Imagine Video 1 5](https://docs.comfy.org/de/tutorials/partner-nodes/grok/grok-imagine-video-1-5)[Happyhorse1 0](https://docs.comfy.org/de/tutorials/partner-nodes/happyhorse/happyhorse1-0)
