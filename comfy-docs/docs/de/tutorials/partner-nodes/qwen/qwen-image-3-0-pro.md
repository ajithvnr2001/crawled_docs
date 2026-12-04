---
url: https://docs.comfy.org/de/tutorials/partner-nodes/qwen/qwen-image-3-0-pro/
title: Qwen Image 3.0 Pro - Erweiterte KI-Bildgenerierung - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:51.166377+00:00
---

# Qwen Image 3.0 Pro - Erweiterte KI-Bildgenerierung - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/qwen/qwen-image-3-0-pro/

## Auf dieser Seite

Nach oben

  * Was Qwen Image 3.0 Pro besonders gut kann
  * Beispielausgaben
  * Qwen Image 3.0 Pro Text-zu-Bild-Workflow
  * Qwen Image 3.0 Pro: Workflow zur Bildbearbeitung
  * Loslegen



Qwen

# Qwen Image 3.0 Pro - Erweiterte KI-Bildgenerierung

Seite kopierenSeite kopieren

Erzeugen Sie mit Qwen Image 3.0 Pro in ComfyUI informationsdichte Bilder mit ultra-langen Prompts, präzisem Kleinsttext und Bearbeitung mehrerer Bilder.

Seite kopierenSeite kopieren

Qwen Image 3.0 Pro ist Alibabas Bildgenerierungsmodell der dritten Generation, ausgerichtet auf nützliche Ergebnisse: Infografiken, Dokumente und instruktionsbasierte Bearbeitung statt reiner Ästhetik. Es ist als Werkzeug für dichte, informationsreiche Visuals in einem einzigen Durchlauf positioniert, mit dem Slogan „Rich Content, Authentic Details, Deep Knowledge“. Das Modell akzeptiert Prompts mit bis zu 4.500 Tokens, also etwa 4.5-mal so viel wie die Eingabelänge der vorherigen Generation. Dieses Budget nutzt es, um Zeitungsseiten, mehrteilige Infografiken, wissenschaftliche Arbeiten mit lesbarer mathematischer Notation und andere hochdichte Layouts zu komponieren, ohne das Briefing auf wenige Sätze zu verdichten. Es gibt außerdem lesbaren kleinen Text bis hinunter zu etwa 10 Pixeln in 12 Sprachen und über 20 Schriftarten wieder und integriert Weltwissen für Aufgaben wie Wetterkarten und die Nachbildung von Live-Stream-Oberflächen.

## Was Qwen Image 3.0 Pro besonders gut kann

  * **Extrem lange Prompts** : Akzeptiert bis zu 4.500 Tokens an Anweisungen für detaillierte, informationsdichte Kompositionen
  * **Dichte, praxisnahe Layouts** : Erzeugt vollständige Zeitungsseiten, mehrteilige Infografiken und wissenschaftliche Dokumente mit Formeln in einem Durchgang
  * **Wiedergabe kleiner Texte** : Erzeugt lesbaren Text bis hinunter zu etwa 10px in 12 Sprachen und 20+ Schriftarten
  * **Einbindung von Weltwissen** : Erzeugt Inhalte auf Basis realer Informationen, etwa Wetterkarten für benannte Städte
  * **Anweisungsbasierte Bearbeitung** : Bearbeitet bis zu 3 Referenzbilder mit gezielten Änderungen an Objekten, Stilen oder Bereichen
  * **Batch-Generierung** : Erzeugt 1 bis 6 Bilder pro Ausführung



## Beispielausgaben

Generierung von Text zu Bild, wobei das Modell Layout, Typografie und Komposition übernimmt: ![Qwen Image 3.0 Pro Beispiel für Text zu Bild](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/api_qwen3_t2i.png) Instruktionsbasierte Bildbearbeitung, die die ursprüngliche Struktur beibehält: ![Qwen Image 3.0 Pro Beispiel für Bildbearbeitung](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/api_qwen3_image_edit.png)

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

## Qwen Image 3.0 Pro Text-zu-Bild-Workflow

Generieren Sie ein detailliertes Bild aus einem Text-Prompt, wobei Qwen Image 3.0 Pro Layout, Typografie und Komposition übernimmt. ![Vorschau des Qwen Image 3.0 Pro Text-zu-Bild-Workflows](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_qwen3_t2i-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Qwen Image 3.0 Pro: Text to Image“ suchen

![Qwen Image 3.0 Pro Text-zu-Bild-Vorschau](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/api_qwen3_t2i.png)

## Qwen Image 3.0 Pro: Workflow zur Bildbearbeitung

Bearbeiten Sie vorhandene Bilder mit Textanweisungen. Kombinieren Sie bis zu 3 Referenzbilder, ändern Sie Objekte, tauschen Sie Stile aus oder setzen Sie Szenen neu zusammen, wobei die ursprüngliche Struktur erhalten bleibt. ![Vorschau des Workflows zur Bildbearbeitung mit Qwen Image 3.0 Pro](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_qwen3_image_edit-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Qwen Image 3.0 Pro: Image Edit“ suchen

![Eingabe für die Bildbearbeitung mit Qwen Image 3.0 Pro](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/wasteland_merchant.png) ![Ausgabe der Bildbearbeitung mit Qwen Image 3.0 Pro](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/api_qwen3_image_edit.png)

## Loslegen

  1. Aktualisieren Sie ComfyUI auf die neueste Version.
  2. Wechseln Sie zur Vorlagenbibliothek und suchen Sie nach `Qwen Image 3.0 Pro`.



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/qwen/qwen-image-3-0-pro.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/qwen/qwen-image-3-0-pro)

[Quiver SVG](https://docs.comfy.org/de/tutorials/partner-nodes/quiver/quiver-svg)[Recraft V4](https://docs.comfy.org/de/tutorials/partner-nodes/recraft/recraft-v4)
