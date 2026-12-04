---
url: https://docs.comfy.org/de/tutorials/partner-nodes/krea/krea-2-t2i/
title: Krea 2 in ComfyUI: Text zu Bild mit Stilreferenzen - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:48.177860+00:00
---

# Krea 2 in ComfyUI: Text zu Bild mit Stilreferenzen - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/krea/krea-2-t2i/

## Auf dieser Seite

Nach oben

  * Was Krea 2 Text zu Bild besonders gut kann
  * Dokumentation zum Node „Krea 2 Image“
  * Krea 2 Text zu Bild Workflow
  * Krea 2 Stilreferenz-Workflow
  * Zusätzliche Hinweise



Krea

# Krea 2 in ComfyUI: Text zu Bild mit Stilreferenzen

Seite kopierenSeite kopieren

Bilder mit dem Krea 2 Bild Node in ComfyUI erzeugen: Krea 2 Medium oder Large, bis zu 10 Stilreferenzen, Moodboards und anpassbare Kreativität.

Seite kopierenSeite kopieren

Der [Krea 2 Image Node](https://docs.comfy.org/built-in-nodes/Krea2ImageNode) ermöglicht es Ihnen, mit dem Modell der nächsten Generation von Krea AI hochwertige Bilder aus Text-Prompts zu generieren. Er unterstützt zwei Modellvarianten: **Krea 2 Medium** für ausdrucksstarke Illustrationen und **Krea 2 Large** für ausdrucksstarken Fotorealismus, jeweils mit optionalen Eingängen für Moodboard und Stil-Referenz.

## Was Krea 2 Text zu Bild besonders gut kann

  * **Zwei Modellvarianten** : Krea 2 Medium für ausdrucksstarke Illustrationen, Krea 2 Large für ausdrucksstarken Fotorealismus
  * **Stilreferenzen** : Übertragen Sie die ästhetische Stilrichtung, Stimmung und visuelle Ausrichtung von bis zu 10 Referenzbildern auf Ihre Generierung
  * **Moodboard-Support** : Nutzen Sie den Parameter `moodboard_id` mit einem Moodboard von [Kreas Website](https://www.krea.ai)
  * **Anpassbare Einstellungen für die Generierung** : Steuern Sie Seitenverhältnis, Auflösung, Kreativitätsstufe und Seed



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

## Dokumentation zum Node „Krea 2 Image“

In der folgenden Dokumentation finden Sie detaillierte Informationen zu den Parametereinstellungen der Nodes:

  * [Node „Krea 2 Image“](https://docs.comfy.org/built-in-nodes/Krea2ImageNode)
  * [Node „Krea 2 Style Reference“](https://docs.comfy.org/built-in-nodes/Krea2StyleReferenceNode)



## Krea 2 Text zu Bild Workflow

![Krea 2 Text zu Bild Workflow](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_krea2_t2i-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Krea2: Text to Image“ suchen

  1. **Prompt eingeben** : Geben Sie eine Textbeschreibung im **Krea2ImageNode** ein.
  2. **Modellvariante auswählen** : Wählen Sie zwischen **Krea 2 Medium** (Illustrationen) oder **Krea 2 Large** (Fotorealismus).
  3. **Parameter anpassen** : Legen Sie Seitenverhältnis, Auflösung, Kreativitätsstufe und Seed fest.
  4. **Queue anklicken** : Drücken Sie `Ctrl+Enter` oder klicken Sie auf die Queue-Schaltfläche, um zu generieren.
  5. **Ergebnis ansehen** : Das generierte Bild erscheint im **SaveImage** -Node und wird unter `ComfyUI/output/` gespeichert.



## Krea 2 Stilreferenz-Workflow

![Krea 2 Stilreferenz-Workflow](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_krea2_style_reference-1.webp) Der Workflow zur Stilreferenz fügt einen zusätzlichen Schritt hinzu: Laden Sie ein oder mehrere Referenzbilder hoch, die den ästhetischen Stil, die Stimmung und die visuelle Richtung definieren. Das generierte Bild entspricht Ihrem Prompt und übernimmt dabei den Stil aus Ihren Referenzbildern.

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Krea 2: Style Reference“ suchen

  1. **Referenzbilder hochladen** : Verwenden Sie die **LoadImage** -Nodes, um Stilreferenzbilder zu laden (unterstützt bis zu 10)
  2. **Prompt eingeben** : Beschreiben Sie im **Krea2ImageNode** die Szene, die Sie möchten
  3. **Modellvariante auswählen** : Wählen Sie zwischen Medium und Large
  4. **Stilstärke anpassen** : Ändern Sie die Stärke der Stilreferenz in den **Krea2StyleReferenceNode** -Nodes
  5. **Warteschlange anklicken** : Drücken Sie `Ctrl+Enter`, um zu generieren
  6. **Ergebnis ansehen** : Das generierte Bild erscheint im **SaveImage** -Node



## Zusätzliche Hinweise

  * Der Node `Krea 2 Image` unterstützt bis zu **10 Stil-Referenzbilder** gleichzeitig.
  * Der Parameter `moodboard_id` erfordert eine gültige UUID von einem Krea-Moodboard auf der [Website von Krea](https://www.krea.ai).



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/krea/krea-2-t2i.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/krea/krea-2-t2i)

[Krea 3](https://docs.comfy.org/de/tutorials/partner-nodes/krea/krea-3)[Luma Uni 1](https://docs.comfy.org/de/tutorials/partner-nodes/luma/luma-uni-1)
