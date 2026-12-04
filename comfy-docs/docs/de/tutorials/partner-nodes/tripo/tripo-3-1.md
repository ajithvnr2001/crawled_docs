---
url: https://docs.comfy.org/de/tutorials/partner-nodes/tripo/tripo-3-1/
title: Tripo 3.1 in ComfyUI: Hochdetaillierte 3D-Assets generieren - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:52.705437+00:00
---

# Tripo 3.1 in ComfyUI: Hochdetaillierte 3D-Assets generieren - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/tripo/tripo-3-1/

## Auf dieser Seite

Nach oben

  * Wofür Tripo 3.1 geeignet ist
  * Anwendungsfälle
  * Versionsvergleich
  * Text-to-Model
  * Bild-zu-Modell
  * Multiview-to-Model



Tripo

# Tripo 3.1 in ComfyUI: Hochdetaillierte 3D-Assets generieren

Seite kopierenSeite kopieren

Erzeugen Sie hochdetaillierte 3D-Assets mit Tripo 3.1 in den ComfyUI Partner-Nodes: dichtere Geometrie, bessere Oberflächen und PBR-Materialien.

Seite kopierenSeite kopieren

Tripo 3.1 ist die neueste Modellversion, die über die Tripo Partner-Nodes in ComfyUI verfügbar ist. Sie bietet eine höhere Geometriedichte und eine verbesserte Oberflächenqualität im Vergleich zu vorherigen Versionen und eignet sich damit für den Einsatz in Nahaufnahmen in der Produktion.

## Wofür Tripo 3.1 geeignet ist

Im Vergleich zu vorherigen Versionen des Tripo-Modells bietet 3.1 folgende Verbesserungen:

  * **Hochdichte Geometrie** : Schärfere Kanten, sauberere Silhouetten und präzisere Formen für 3D-Assets auf Produktionsniveau.
  * **PBR-bereite Materialien** : Zuverlässigere Reaktion auf Beleuchtung in unterschiedlichen Render-Umgebungen.
  * **Qualität für Hero-Assets** : Stabile Detailtreue in Nahaufnahmen.
  * **Wiederverwendung über verschiedene Szenarien hinweg** : Ein einzelnes Modell kann ohne Neugenerierung in Game-, Marketing- und Render-Pipelines eingesetzt werden.



## Anwendungsfälle

  * **Hero-Assets für Spiele** : Für Nahaufnahmen mit der Kamera und Key-Art für die Vermarktung.
  * **Marketing-Visuals** : Wenn geometrische Genauigkeit und Materialqualität entscheidend sind.
  * **Produktvisualisierung** : Klarere Formdefinition in Studio-Renders.
  * **Vorbereitung für den 3D-Druck** : Bessere strukturelle Klarheit.



## Versionsvergleich

Aspekt| Tripo 3.1| Vorherige Versionen  
---|---|---  
Geometriedichte| Hochdicht, produktionsbereit| Standarddichte  
Oberflächenqualität| Sauberere Kanten und Silhouetten| Gut, kann aber für Nahaufnahmen Nachbearbeitung erfordern  
Materialausgabe| PBR-bereit| Standard-Materialmaps  
  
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

## Text-to-Model

Generieren Sie mit Tripo 3.1 ein hochdetailliertes 3D-Modell aus einem Text-Prompt. ![Vorschau des Tripo 3.1 Text-to-Model Workflows](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_tripo3_1_text_to_model-1.webp)

## Text-to-Model in der Cloud ausführen

Testen Sie den Text-to-Model-Workflow direkt in Comfy Cloud.

## Text-to-Model-Workflow herunterladen

Laden Sie die JSON-Datei herunter oder suchen Sie in der Vorlagenbibliothek nach „Tripo 3.1 Text-to-Model“.

## Bild-zu-Modell

Generieren Sie mit Tripo 3.1 ein hochdetailliertes 3D-Modell aus einer Bildeingabe. ![Vorschau des Tripo 3.1 Workflows „Bild-zu-Modell“](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_tripo3_1_image_to_model-1.webp)

## Bild-zu-Modell auf Cloud ausführen

Testen Sie den Workflow „Bild-zu-Modell“ direkt auf Comfy Cloud.

## Workflow „Bild-zu-Modell“ herunterladen

Laden Sie das JSON herunter oder suchen Sie in der Vorlagenbibliothek nach „Tripo 3.1 Image-to-Model“.

## Multiview-to-Model

Generieren Sie mit Tripo 3.1 ein hochdetailliertes 3D-Modell aus mehreren Ansichtsbildern. ![Tripo 3.1 Multiview-to-Model Workflow-Vorschau](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_tripo3_1_multiview_to_model-1.webp)

## Multiview-to-Model in der Cloud ausführen

Testen Sie den Workflow Multiview-to-Model sofort auf Comfy Cloud.

## Workflow Multiview-to-Model herunterladen

Laden Sie die JSON-Datei herunter oder suchen Sie in der Vorlagenbibliothek nach „Tripo 3.1 Multiview-to-Model“.

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/tripo/tripo-3-1.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/tripo/tripo-3-1)

[Tripo P1](https://docs.comfy.org/de/tutorials/partner-nodes/tripo/tripo-p1)[Modellgenerierung](https://docs.comfy.org/de/tutorials/partner-nodes/tripo/model-generation)
