---
url: https://docs.comfy.org/de/tutorials/partner-nodes/kling/kling-image-4-0/
title: Kling Image 4.0 in ComfyUI: Text zu Bild, Bildbearbeitung und lange Bilder - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:47.904924+00:00
---

# Kling Image 4.0 in ComfyUI: Text zu Bild, Bildbearbeitung und lange Bilder - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/kling/kling-image-4-0/

## Auf dieser Seite

Nach oben

  * Kling 4.0: Text zu Bild
  * Kling 4.0: Bildbearbeitung
  * Kling 4.0: Langformat-Bild
  * Eingabegrenzen



Kling

# Kling Image 4.0 in ComfyUI: Text zu Bild, Bildbearbeitung und lange Bilder

Seite kopierenSeite kopieren

Kling Image 4.0 in ComfyUI: Bilder erzeugen und überarbeiten, Standbilder bis 8K, Gesicht und Bildausschnitt bleiben erhalten, lange Seiten für E-Commerce.

Seite kopierenSeite kopieren

Kling Image 4.0 ist das Bildmodell von Kling AI und in ComfyUI als Partner-Nodes verfügbar. `Kling 4.0 Image` erzeugt aus einem Prompt Standbilder bis 8K, mit bis zu zehn Referenzbildern und einem optionalen Satz zugehöriger Varianten. `Kling 4.0 Long Image` rendert eine hohe Seite für eine Website oder eine Produktliste. Drei Vorlagen decken die folgenden Workflows ab.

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

## Kling 4.0: Text zu Bild

Erzeugt ein Bild aus einem Prompt in 2K, 4K oder 8K, in acht Seitenverhältnissen oder mit `auto`, um den Referenzbildern zu folgen. Verbinden Sie bis zu zehn Referenzbilder und benennen Sie sie im Prompt ab `@Image1`, um das Ergebnis zu steuern. Setzen Sie `series_amount` auf `auto` oder eine Zahl von 2 bis 10, um eine Reihe zusammengehöriger Bilder zu erhalten, die dieselben Charaktere und denselben Stil beibehalten. ![Kling 4.0: Text zu Bild Workflow-Vorschau](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_kling4_image_t2i-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Kling 4.0: Text to Image“ suchen

## Kling 4.0: Bildbearbeitung

Ändert den Stil eines Bildes, während erhalten bleibt, was sich nicht ändern soll. Verbinden Sie das Foto als erstes Referenzbild und beschreiben Sie dann sowohl die Änderung als auch das, was erhalten bleibt: Die Vorlage behält das Gesicht, den Bildausschnitt und den Hintergrund bei und ändert nur die Haare, das Make-up und das Outfit. Der Node ist derselbe wie bei Text zu Bild, jedoch mit einem verbundenen Referenzbild. ![Vorschau des Workflows „Kling 4.0: Image Edit“](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_kling4_image_edit-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach “Kling 4.0: Image Edit” suchen

**Eingabematerial**

## kling4_image_edit_portrait.png

In den ersten Slot für Referenzbilder laden · `@Image1`

## Kling 4.0: Langformat-Bild

Erzeugt ein sehr hohes Bild in einem einzigen Durchlauf. Wählen Sie die Art der Seite mit `skill` aus:

  * `webpage`: optionale Stil- und Motivbilder, adressiert als `@Image1` und `@Image2`. Beschreiben Sie die Seite Abschnitt für Abschnitt und geben Sie die Sprache des sichtbaren Textes an.
  * `ecommerce`: ein bis drei Produktbilder, adressiert als `@Image1` und folgende, sowie eine `length` von `short`, `medium` oder `long`.

Beide Skills rendern mit 1K oder 2K. ![Vorschau des Workflows Kling 4.0: Long Image](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_kling4_long_image-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Kling 4.0: Long Image (Webpage)“ suchen

## Eingabegrenzen

  * Bilder: mindestens 300 x 300 px, Seitenverhältnis zwischen 2:5 und 5:2. `Kling 4.0 Image` nimmt bis zu zehn Referenzbilder entgegen, und `Kling 4.0 Long Image` nimmt im Modus `ecommerce` ein bis drei Produktbilder entgegen.
  * In den Bild-Nodes schlägt der Lauf fehl, wenn ein Prompt `@ImageN` mit einer Nummer nennt, die über die Anzahl der verbundenen Eingänge hinausgeht. Im Skill `webpage` ist `@Image1` gleich `style_image` und `@Image2` gleich `subject_image`, daher funktioniert `@Image2` weiterhin, wenn nur das Subjektbild verbunden ist.



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/kling/kling-image-4-0.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/kling/kling-image-4-0)

[HitPaw Video Enhance](https://docs.comfy.org/de/tutorials/partner-nodes/hitpaw/hitpaw-video-enhance)[Kling 4.0](https://docs.comfy.org/de/tutorials/partner-nodes/kling/kling-4-0)
