---
url: https://docs.comfy.org/de/tutorials/partner-nodes/bria/upscale-exact/
title: Bria Upscale Exact in ComfyUI: 4x-Bildvergr\u00f6\u00dferung - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:43.936089+00:00
---

# Bria Upscale Exact in ComfyUI: 4x-Bildvergrößerung - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/bria/upscale-exact/

## Auf dieser Seite

Nach oben

  * Bria Upscale Exact
  * Wichtige Hinweise



Bria

# Bria Upscale Exact in ComfyUI: 4x-Bildvergrößerung

Seite kopierenSeite kopieren

Bilder mit dem Bria Upscale Exact Partner-Node in ComfyUI bis 4x vergrößern, detailgetreu dank 70-Megapixel-Limit.

Seite kopierenSeite kopieren

Bria Upscale Exact vergrößert ein Bild um einen Faktor Ihrer Wahl, von 1x bis 4x, und rekonstruiert dabei feine Texturen und harte Kanten. Das Bild wird nicht neu generiert, daher bleibt das vergrößerte Bild originalgetreu zur Quelle. Es gibt keinen Text-Prompt: Der Node rekonstruiert Details, er zeichnet keine neuen Inhalte.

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

## Bria Upscale Exact

Die Vorlage vergrößert ein 512x512-Produktfoto um das 4-fache auf 2048x2048 und stellt Eingabe und Ergebnis in einem **Image Compare** -Node nebeneinander. ![Vorschau des Bria Upscale Exact Workflows](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/utility_bria_upscale_exact-1.webp)

## Download Workflow

Laden Sie die JSON herunter oder suchen Sie in der Vorlagenbibliothek nach „Image Upscale: Bria Upscale Exact“

**Eingabematerial**

## pocket_watch_on_linen.png

In den `LoadImage`-Node laden. Eine 512x512-Quelle, in der Vorlage um das 4-fache vergrößert

![Eingabebild](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/pocket_watch_on_linen.png)![Ausgabe von Bria Upscale Exact](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/utility_bria_upscale_exact.png)

## Wichtige Hinweise

  * **Faktor** : `upscale_factor` akzeptiert jeden Wert von 1.0 bis 4.0 in Schritten von 0.1 und multipliziert beide Seiten. Die Ausgabe ist auf 70 Megapixel begrenzt.
  * **Über dem Limit** : Ist `auto_downscale` ausgeschaltet, bricht ein Bild, das das Limit überschreiten würde, mit einem Fehler ab, der den größten unterstützten Faktor nennt. Schalten Sie die Option ein, damit der Node diesen Faktor selbst wählt oder eine Eingabe mit mehr als 16,777,216 Pixeln (4096x4096) zuerst verkleinert.
  * **Grenzen der Eingabe** : mindestens 256x256, höchstens 16.777.216 Pixel (4096x4096) und ein Seitenverhältnis von höchstens 15.9:1.
  * **Seed** : ändert nur die feinen Details, die das Modell hinzufügt. Gleicher Seed und gleiches Bild ergeben dasselbe Ergebnis.



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/bria/upscale-exact.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/bria/upscale-exact)

[Beeble Switchx](https://docs.comfy.org/de/tutorials/partner-nodes/beeble/beeble-switchx)[Produkt-Anprobe](https://docs.comfy.org/de/tutorials/partner-nodes/bria/product-compositing)
