---
url: https://docs.comfy.org/de/tutorials/partner-nodes/grok/grok-image-quality/
title: Grok Imagine Image Quality in ComfyUI: eingestelltes Bildmodell - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:46.418095+00:00
---

# Grok Imagine Image Quality in ComfyUI: eingestelltes Bildmodell - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/grok/grok-image-quality/

## Auf dieser Seite

Nach oben

  * Was Grok Imagine Image Quality gut kann
  * Beispielausgaben
  * Grok Imagine Image Quality: Generierung
    * Workflow-Übersicht
    * So führen Sie den Workflow aus



Grok

# Grok Imagine Image Quality in ComfyUI: eingestelltes Bildmodell

Seite kopierenSeite kopieren

Wie das eingestellte Modell Grok Imagine Image Quality heute in ComfyUI läuft und welches Modell Sie stattdessen nutzen.

Seite kopierenSeite kopieren

**Eingestellt** : xAI hat `grok-imagine-image-quality` eingestellt. Die Option bleibt in der Modellliste des Nodes, und Ausführungen gehen jetzt an `grok-imagine-image-2.0` mit niedriger Qualität. Nutzen Sie [Grok Imagine Image 2.0](https://docs.comfy.org/de/tutorials/partner-nodes/grok/grok-image-2-0) für neue Arbeiten: Die Qualitätssteuerung ist dort direkt verfügbar.

Grok Imagine Image Quality war xAIs Bildmodell mit höherer Detailtreue, verfügbar in ComfyUI über die Grok Partner-Nodes. Es bot verbesserte Details, eine bessere Textwiedergabe und eine stärkere kreative Kontrolle im Vergleich zum Standard-Bildmodell von Grok.

## Was Grok Imagine Image Quality gut kann

  * **Verbesserte Details** : Ausgabe mit höherer Detailtreue als das Standard-Bildmodell von Grok
  * **Bessere Textwiedergabe** : verarbeitet Prompts, die Text enthalten, der im Bild dargestellt werden soll
  * **Stärkere kreative Kontrolle** : mehr Kontrolle über das generierte Ergebnis im Vergleich zum Standardmodell
  * **Auflösungsoptionen** : Ausgabe in 1K oder 2K



## Beispielausgaben

Beispielausgabe aus der Vorlage: ![Ausgabe der Generierung mit Grok Imagine Image Quality](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/api_grok_imagine_image_quality_image_generation.png)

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

## Grok Imagine Image Quality: Generierung

Diese Vorlage wählt weiterhin `grok-imagine-image-quality` aus. Ausführungen werden von `grok-imagine-image-2.0` mit niedriger Qualität bedient. ![Vorschau des Generierungs-Workflows für Grok Imagine Image Quality](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_grok_imagine_image_quality_image_generation-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Template Library nach „Grok Imagine Image Quality“ suchen

![Ausgabe der Generierung mit Grok Imagine Image Quality](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/api_grok_imagine_image_quality_image_generation.png)

### Workflow-Übersicht

Dieser Workflow verwendet zwei Nodes:

  * **GrokImageNode** : der zentrale Node, konfiguriert mit dem Modell `grok-imagine-image-quality`
  * **SaveImage** : speichert das generierte Bild



### So führen Sie den Workflow aus

  1. **Prompt eingeben** : Beschreiben Sie im **GrokImageNode** die Szene und jeden Text, der im Bild dargestellt werden soll
  2. **Seitenverhältnis wählen** : wählen Sie aus den verfügbaren Seitenverhältnissen
  3. **Auflösung festlegen** : `1K` oder `2K`
  4. **Auf Queue klicken** : drücken Sie `Ctrl+Enter`, um zu generieren



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/grok/grok-image-quality.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/grok/grok-image-quality)

[Grok Image 2 0](https://docs.comfy.org/de/tutorials/partner-nodes/grok/grok-image-2-0)[HitPaw](https://docs.comfy.org/de/tutorials/partner-nodes/hitpaw/overview)
