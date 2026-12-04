---
url: https://docs.comfy.org/de/tutorials/partner-nodes/tencent/hy-image-3-5/
title: Tencent Hunyuan Image 3.5 Preview in ComfyUI: Text-zu-Bild- und Bearbeitungs-Workflows - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:51.605249+00:00
---

# Tencent Hunyuan Image 3.5 Preview in ComfyUI: Text-zu-Bild- und Bearbeitungs-Workflows - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/tencent/hy-image-3-5/

## Auf dieser Seite

Nach oben

  * Was HY Image 3.5 Preview besonders gut kann
  * Text-zu-Bild-Workflow mit Tencent HY Image 3.5 Preview
    * Schritte zum Ausführen des Workflows
  * Workflow zum Bearbeiten von Bildern mit Tencent HY Image 3.5 Preview
    * Workflow ausführen
    * Tipps zum Prompting
  * Loslegen



Tencent

# Tencent Hunyuan Image 3.5 Preview in ComfyUI: Text-zu-Bild- und Bearbeitungs-Workflows

Seite kopierenSeite kopieren

Bilder mit Tencent Hunyuan Image 3.5 Preview in ComfyUI generieren und bearbeiten: mehrsprachige Textdarstellung, 5 Referenzbilder und 4K-Ausgabe.

Seite kopierenSeite kopieren

Tencent Hunyuan Image 3.5 Preview ist das Vorschaumodell von Tencent für Bilder und in ComfyUI über Partner-Nodes verfügbar. Es generiert Bilder aus Text und bearbeitet vorhandene Bilder anhand einer Anweisung, mit Fokus auf mehrsprachiger Textwiedergabe, Fotorealismus und Konsistenz zwischen einem Referenzbild und dem bearbeiteten Ergebnis. Im Vergleich zu früheren Hunyuan-Bildmodellen stärkt HY Image 3.5 Preview drei Bereiche: mehrsprachige Textwiedergabe und Typografie für Werbung, Infografiken und UI-Design; Fotorealismus und stilistische Bandbreite über Film, Comic, Werbefotografie und Illustration hinweg; sowie Bearbeitungskonsistenz, die die wesentlichen Merkmale von Personen und Produkten bei Änderungen von Hintergrund, Outfit und Stil bewahrt. Es sind zwei Workflows verfügbar. `Tencent HY Image: Text to Image` generiert ein Bild aus einem Prompt, und `Tencent HY Image: Edit` bearbeitet oder kombiniert bis zu fünf Referenzbilder. Beide laufen über die Comfy API auf Tencent-Servern, daher sind keine Modell-Downloads und keine lokale GPU erforderlich.

## Was HY Image 3.5 Preview besonders gut kann

  * **Mehrsprachiger Text und Satz** : rendert lesbaren Text für Poster, Infografiken und UI-Mockups statt reiner Szenenbilder
  * **Fotorealistische Bandbreite** : deckt von kurzen Prompts aus Filmstills, Comic-Art, kommerzielle Fotografie und Illustration ab
  * **Konsistenz beim Bearbeiten** : bewahrt die prägenden Merkmale von Personen und Produkten, wenn Sie Hintergrund, Outfit oder Stil ändern
  * **Bis zu 5 Referenzbilder** : Kombinieren Sie mehrere Bilder in einer Bearbeitung und referenzieren Sie jedes davon im Prompt
  * **Ausgabe bis 4K** : rendert nativ bis zu 2K und skaliert eine 4K-Ausgabe aus einem 2K-Render hoch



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

## Text-zu-Bild-Workflow mit Tencent HY Image 3.5 Preview

Generieren Sie ein Bild aus einem Text-Prompt. Das Modell schreibt den Prompt vor dem Rendern um und erweitert ihn, sodass auch kurze Prompts funktionieren.

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „HY Image 3.5 Preview: Text to Image“ suchen

![Poster mit der weißen Aufschrift HY Image 3.5 Preview über einer glänzenden Form aus flüssigem Metall mit irisierenden Glanzlichkeiten auf dunklem Hintergrund](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/api_tencent_hy_image_3_5_preview_t2i.png)

### Schritte zum Ausführen des Workflows

  1. Bearbeiten Sie den `prompt` im Node `Tencent HY Image: Text to Image`
  2. (Optional) Legen Sie `aspect_ratio` fest, um die Form der Ausgabe zu steuern. Mit `auto` wählt das Modell das Seitenverhältnis anhand des Prompts, und `auto` ist bei 4K nicht verfügbar
  3. (Optional) Ändern Sie `resolution` vom Standardwert `2K`. `1K` entspricht etwa 1024x1024 und `2K` etwa 2048x2048 Pixeln. Die `4K`-Ausgabe wird in 2K gerendert und anschließend vom Modell hochskaliert
  4. (Optional) Wechseln Sie `resolution` auf `custom`, um stattdessen eine exakte `width` und `height` festzulegen. Beide müssen Vielfache von 16 sein, und die Gesamtfläche kann bis zu 4096x4096 betragen. Ab einem Seitenverhältnis von etwa 6:1 beginnt das Modell, das Motiv zu wiederholen
  5. Klicken Sie auf `Run` oder drücken Sie `Ctrl(cmd) + Enter`, um das Bild zu generieren
  6. Betrachten Sie das Ergebnis im Node `Save Image`



## Workflow zum Bearbeiten von Bildern mit Tencent HY Image 3.5 Preview

Bearbeiten oder kombinieren Sie bis zu fünf Referenzbilder anhand einer Textanweisung. Nutzen Sie das, um einen Hintergrund zu ändern, ein Outfit zu tauschen, eine Produktaufnahme neu zu gestalten oder mehrere Referenzen zu einem Bild zusammenzuführen, wobei die prägenden Merkmale des Motivs erhalten bleiben. ![Beispielausgabe der Bildbearbeitung mit Tencent HY Image 3.5 Preview](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_tencent_hy_image_3_5_preview_image_edit-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „HY Image 3.5 Preview: Image Edit“ suchen

![Kantiges, mattschwarzes Concept-Motorrad auf einem orangefarbenen Montageständer vor einem tiefroten Hintergrund](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/futuristic_brutalist_motorcycle.png)

### Workflow ausführen

  1. Laden Sie das Beispielbild in den Node `Load Image` hoch, der bereits mit dem Node `Tencent HY Image: Edit` verbunden ist. Der heruntergeladene Workflow verweist über den Dateinamen (`futuristic_brutalist_motorcycle.png`) auf die Datei, daher bleibt dieser Node leer, bis Sie sie hochladen. Wenn Sie stattdessen eigene Bilder bearbeiten möchten, verbinden Sie 1 bis 5 Bilder mit dem Eingang `images` des Nodes `Tencent HY Image: Edit`
  2. Schreiben Sie die Bearbeitungsanweisung in `prompt`. Verweisen Sie der Reihenfolge nach mit `@Image1`, `@Image2` und so weiter auf die Eingänge. Ein gebündelter Eingang zählt einmal pro Bild
  3. (Optional) Legen Sie `aspect_ratio` und `resolution` fest. Bei `auto` folgt die Ausgabe dem Seitenverhältnis des ersten Referenzbilds. Eine `4K`-Ausgabe wird in 2K gerendert und anschließend vom Modell hochskaliert
  4. (Optional) Setzen Sie `reference_detail` auf `high`, damit das Modell Referenzen mit bis zu 2048x2048 Pixeln statt 1024x1024 sieht. Das erhält kleinen Text und feine Details besser, dauert aber länger
  5. Klicken Sie auf `Run` oder drücken Sie `Ctrl(cmd) + Enter`, um das Bild zu generieren
  6. Sehen Sie sich das Ergebnis im Node `Save Image` an



### Tipps zum Prompting

  * Beschreiben Sie die Bearbeitung und die Teile, die unverändert bleiben müssen, getrennt, zum Beispiel `@Image1 change the background to a night market, keep the subject and jacket unchanged`
  * Nummerieren Sie die Referenzen in der Reihenfolge, in der sie verbunden sind. Die Nummerierung im Prompt muss der Reihenfolge der Eingänge entsprechen
  * `watermark` befindet sich in den erweiterten Optionen des Nodes und ist standardmäßig deaktiviert. Aktivieren Sie es, um der Ausgabe ein KI-generiertes Wasserzeichen hinzuzufügen



## Loslegen

  1. Aktualisieren Sie ComfyUI auf die neueste Version oder verwenden Sie [Comfy Cloud](https://cloud.comfy.org/?utm_source=docs&utm_medium=referral&utm_campaign=hy-image-3-5)
  2. Öffnen Sie die Vorlagenbibliothek und suchen Sie nach `HY Image 3.5`
  3. Öffnen Sie den Workflow für Text zu Bild oder Bildbearbeitung und führen Sie ihn aus



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/tencent/hy-image-3-5.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/tencent/hy-image-3-5)

[HY4](https://docs.comfy.org/de/tutorials/partner-nodes/tencent/hy-4)[Topaz Labs](https://docs.comfy.org/de/tutorials/partner-nodes/topaz/overview)
