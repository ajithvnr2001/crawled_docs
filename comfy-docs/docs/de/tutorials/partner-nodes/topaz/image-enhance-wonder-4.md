---
url: https://docs.comfy.org/de/tutorials/partner-nodes/topaz/image-enhance-wonder-4/
title: Topaz Image Enhance Wonder 4 in ComfyUI: Bilder hochskalieren - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:52.316803+00:00
---

# Topaz Image Enhance Wonder 4 in ComfyUI: Bilder hochskalieren - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/topaz/image-enhance-wonder-4/

## Auf dieser Seite

Nach oben

  * Wofür Topaz Image Enhance Wonder 4 geeignet ist
  * Topaz Image Enhance Wonder 4
    * Steuerelemente
    * Workflow ausführen
  * Wann Sie Wonder 4 verwenden
  * Loslegen



Topaz

# Topaz Image Enhance Wonder 4 in ComfyUI: Bilder hochskalieren

Seite kopierenSeite kopieren

Unscharfe oder komprimierte Bilder mit Topaz Image Enhance Wonder 4 in ComfyUI bis zu 6x hochskalieren und plausible Details in einem Durchgang rekonstruieren.

Seite kopierenSeite kopieren

Topaz Image Enhance Wonder 4 ist ein Bild-Upscaling-Modell, das in ComfyUI über die Topaz Partner-Nodes verfügbar ist. Es rekonstruiert plausible Details, anstatt Pixel zu strecken, sodass ein kleines, weiches Bild sauber in bis zu sechsfacher Größe zurückkommt. Es behält das Seitenverhältnis der Eingabe bei und akzeptiert Upscale-Faktoren von 1x bis 6x.

## Wofür Topaz Image Enhance Wonder 4 geeignet ist

  * **Detailrekonstruktion** : Rekonstruiert plausible Details in weichen oder komprimierten Bildern, statt Pixel zu interpolieren
  * **Ein einzelner Durchgang** : Ein Durchgang in der Zielgröße, ohne dass Stärke- oder Körnungseinstellungen angepasst werden müssen
  * **Kleine Quellen wiederherstellen** : Nützlich für alte Scans, Screenshots, KI-Vorschaubilder und Ausschnitte von Handyfotos
  * **Flexible Ausgabe** : Behält das Seitenverhältnis der Eingabe bei und akzeptiert Upscale-Faktoren von 1x bis 6x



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

## Topaz Image Enhance Wonder 4

Skalieren Sie ein einzelnes Bild mit Wonder 4 hoch, das Details in einem Durchgang auf die Zielgröße neu aufbaut. Der Workflow nimmt 1 Eingabebild entgegen und erzeugt 1 hochskaliertes Ergebnis zusammen mit einem direkten Vergleich. ![Vorschau des Workflows Topaz Image Enhance Wonder 4](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_topaz_image_enhance_wonder4-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Image Upscale: Topaz Wonder 4“ suchen

### Steuerelemente

Steuerelement| Funktion  
---|---  
`model`| Auf `Wonder 4` gesetzt. `Wonder 3.5` und `Bloom 2` bringen eigene Einstellungen mit, etwa die Verbesserungsstärke oder einen Prompt  
`scale_by`| Am Node **ImageScaleBy** : der Skalierungsfaktor. Wonder 4 akzeptiert 1x bis 6x; Bloom 2 bis zu 12x  
`output_width` / `output_height`| Am Node **TopazImageEnhanceV2** : die Zielgröße in Pixeln, hier aus **GetImageSize** gefüllt. Belassen Sie beide bei 0, um die Ausgabegröße automatisch zu bestimmen  
`filename_prefix`| Am Node **SaveImageAdvanced** : das Präfix des Ausgabedateinamens  
  
Wonder 4 behält das Seitenverhältnis der Quelle bei: Wenn die angeforderte Breite und Höhe nicht zueinander passen, gewinnt der größere Skalierungsfaktor und die Ausgabe ist größer als angefordert. Die Ausgabe ist auf 179 Megapixel und 32.000 Pixel pro Seite begrenzt, und der Node skaliert die Eingabe vor dem Senden auf etwa 16 Megapixel herunter.

### Workflow ausführen

  1. **Bild laden** : Laden Sie Ihr Eingabebild im Node **LoadImage** hoch oder wählen Sie es dort aus
  2. **Modell auswählen** : Behalten Sie `Wonder 4` am Node **TopazImageEnhanceV2** bei
  3. **Zielgröße festlegen** : Ändern Sie `scale_by` am Node **ImageScaleBy** , von 1x bis 6x
  4. **Optionale Überschreibung** : Geben Sie eine Pixelgröße in `output_width` oder `output_height` am Node ein (belassen Sie beide bei 0, um die automatische Größe beizubehalten)
  5. **In Warteschlange einreihen** : Drücken Sie `Ctrl+Enter`, um zu generieren



## Wann Sie Wonder 4 verwenden

Greifen Sie bei kleinen, mittleren, weichen, verrauschten oder komprimierten Bildern zu Wonder 4: alte Scans, Screenshots, KI-Vorschaubilder und Handy-Ausschnitte. Ein grafisches, strukturiertes Bild ist ein guter Test, denn ausgefranste Kanten, Nähte und gleichmäßige Farbflächen zeigen sofort, ob das Modell Details erfindet oder das Original beibehält. Bei einem bereits scharfen Foto mit hoher Auflösung bewahrt ein präziser Upscaler mehr vom Original.

## Loslegen

  1. Aktualisieren Sie ComfyUI auf Version 0.44.0 oder neuer
  2. Gehen Sie zur Vorlagenbibliothek und suchen Sie nach `Image Upscale: Topaz Wonder 4`



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/topaz/image-enhance-wonder-4.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/topaz/image-enhance-wonder-4)

[Image Enhance Wonder 3 5](https://docs.comfy.org/de/tutorials/partner-nodes/topaz/image-enhance-wonder-3-5)[Image Enhance Bloom 2](https://docs.comfy.org/de/tutorials/partner-nodes/topaz/image-enhance-bloom-2)
