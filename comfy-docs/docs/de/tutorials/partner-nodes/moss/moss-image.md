---
url: https://docs.comfy.org/de/tutorials/partner-nodes/moss/moss-image/
title: MOSS Image in ComfyUI: Text zu Bild und Layout zu Bild bis 2K - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-24T14:43:43.025464+00:00
---

# MOSS Image in ComfyUI: Text zu Bild und Layout zu Bild bis 2K - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/moss/moss-image/

## Auf dieser Seite

Nach oben

  * Modell-Highlights
  * MOSS Image: Text zu Bild (API)
  * MOSS Image: Layout zu Bild (API)
  * Einstellungen
  * Loslegen
  * Weitere MOSS Image-Seiten



MOSS

# MOSS Image in ComfyUI: Text zu Bild und Layout zu Bild bis 2K

Seite kopierenSeite kopieren

Erzeugen Sie Bilder mit dem MOSS Image Partner-Node in ComfyUI: nur per Prompt oder mit gezeichneten Layout-Boxen für Objekte und Textzeilen, in 1K oder 2K.

Seite kopierenSeite kopieren

**MOSS Image** erzeugt ein Bild aus einem Prompt und optional aus Layout-Boxen, die angeben, wo jedes Objekt und jede Textzeile hingehört. Der Node läuft als ein Partner-Node mit zwei Vorlagen: eine für einen Prompt allein, eine, die zusätzlich Boxen annimmt. Der Node ruft MOSS Image auf den Servern von Comfy auf, daher wird nichts heruntergeladen und keine lokale GPU verwendet. Jeder Rendervorgang verbraucht Comfy Credits. Diese Seite behandelt den API-Node. Für das Open-Weights-Modell, das lokal mit eigenen Checkpoints läuft, siehe [MOSS-Image](https://docs.comfy.org/de/tutorials/image/moss-image/moss-image).

Um die Partner-Nodes zu verwenden, müssen Sie sicherstellen, dass Sie ordnungsgemäß angemeldet sind und sich in einer zulässigen Netzwerkumgebung befinden. Lesen Sie den Abschnitt [Partner Nodes Overview](https://docs.comfy.org/de/tutorials/partner-nodes/overview) der Dokumentation, um die spezifischen Anforderungen für die Verwendung der Partner-Nodes zu verstehen.

## Modell-Highlights

  * **Text, der gerendert wird** : Ein als Text markiertes Rechteck enthält die zu zeichnenden Zeichen, und der SFT-Checkpoint rendert Schriftzüge zuverlässiger
  * **Layout-Rechtecke** : Zeichnen Sie pro Element ein Rechteck, versehen Sie jedes mit einer Beschriftung, und das Modell baut die Szene aus den Rechtecken plus einem Szenen-Prompt auf
  * **Zwei Checkpoints** : `MOSS-Image-SFT-1.0` (Standard) ordnet Szenen sauberer an, `MOSS-Image-Base-1.0` hat einen eigenen Look
  * **Elf Seitenverhältnisse** : von `21:9` bis `9:21`, einschließlich quadratisch, in 1K oder 2K
  * **Optionale Prompt-Erweiterung** : Kurze Prompts können vor der Generierung erweitert werden; sind Rechtecke verbunden, wird die Option übersprungen und nicht berechnet
  * **Anpassbare Guidance und Schritte** : Die Guidance-Skalierung reicht von 1 bis 10, die Schritte von 1 bis 100, beides unter Erweiterte Einstellungen



## MOSS Image: Text zu Bild (API)

Erstellen Sie ein Modeporträt mit gerichtetem Licht und einem kräftigen Farbkontrast. Die Vorlage sendet einen langen Prompt im Format 1:1 in 2K mit dem SFT-Checkpoint. ![Vorschau des MOSS Image Text-zu-Bild-Workflows](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_moss_image_t2i-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „MOSS Image: Text zu Bild (API)“ suchen

Diese Vorlage erfordert keine Eingabedateien. Beschreiben Sie das fertige Bild statt einer Anfrage: Das Modell wurde auf Bildunterschriften trainiert, daher gehören Licht, Objektiv, Material und Komposition in den Prompt. Schreiben Sie das, was Sie nicht möchten, in den Negativ-Prompt, der bei einer Guidance-Skalierung von 1 keine Wirkung hat.

## MOSS Image: Layout zu Bild (API)

Gestalten Sie ein Parfüm-Poster mit getrennten Rechtecken für den Markennamen, die Glasflasche und eine Blumen-Collage. Die Vorlage enthält ein quadratisches Canvas, auf dem bereits drei Rechtecke gezeichnet sind. ![Vorschau des MOSS Image Workflows Layout zu Bild](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_moss_image_layout-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „MOSS Image: Layout to Image (API)“ suchen

**Rechtecke zeichnen** Öffnen Sie **Create Bounding Boxes** mit Nodes 2.0, um die Rechtecke zu bearbeiten. Jedes Rechteck hat einen Typ, `text` oder `object`, eine Beschriftung, die beschreibt, was sich darin befindet, und bei einem Textrechteck die darzustellenden Zeichen. Positionen sind relativ zum Canvas, geben Sie dem Canvas daher das Seitenverhältnis des gewünschten Bildes und halten Sie das Seitenverhältnis am Node dazu passend. Prompt und Rechtecke funktionieren zusammen am besten unter 10.000 Zeichen. Der Prompt beschreibt die gesamte Szene und ihren Stil, während die Rechtecke die einzelnen Bestandteile platzieren; MOSS erstellt das Layout aus beiden. Wenn Rechtecke verbunden sind, ignoriert der Node `prompt_enhance`, sodass das Layout unverändert an das Modell gelangt. Wenn Sie nichts mit der Eingabe für die Rechtecke verbinden, verhält sich derselbe Node wie die Text-zu-Bild-Vorlage.

## Einstellungen

Einstellung| Werte| Hinweise  
---|---|---  
`model`| `MOSS-Image-SFT-1.0` (Standard), `MOSS-Image-Base-1.0`| SFT stellt Schriftzüge zuverlässiger dar und ordnet Szenen sauberer an  
`resolution`| `1K` (Standard), `2K`| 1K quadratisch ist 1024x1024, 2K quadratisch ist 1440x1440. Beide Vorlagen werden mit 2K ausgeliefert  
`aspect_ratio`| `21:9`, `2:1`, `16:9`, `3:2`, `4:3`, `1:1`, `3:4`, `2:3`, `9:16`, `1:2`, `9:21`| Beide Vorlagen werden mit `1:1` ausgeliefert  
`guidance_scale`| 1.0 bis 10.0, Standard 3.0| Empfohlener Bereich ist 3 bis 6, höher bei kurzen Prompts  
`steps`| 1 bis 100, Standard 50| Mindestens 50 sind empfohlen  
`prompt_enhance`| standardmäßig aus| Schreibt kurze Prompts mit mehr Details neu. Wird nicht genutzt und nicht berechnet, solange Boxen verbunden sind  
`watermark`| standardmäßig aus| Fügt dem Bild ein KI-generiertes Wasserzeichen hinzu  
  
`seed` fixiert ein Rendering, solange der Prompt unverändert bleibt und `prompt_enhance` ausgeschaltet ist. Bei aktivierter Verbesserung kann die Neufassung das Ergebnis auch bei festem Seed verändern.

## Loslegen

  1. Aktualisieren Sie ComfyUI auf 0.49.4 oder höher: Dieser Node liefert den Partner-Node MOSS Image mit
  2. Öffnen Sie die Vorlagenbibliothek und suchen Sie nach `MOSS Image`
  3. Geben Sie den Prompt ein oder zeichnen Sie die Boxen und klicken Sie dann auf **Queue**



## Weitere MOSS Image-Seiten

  * [MOSS-Image](https://docs.comfy.org/de/tutorials/image/moss-image/moss-image): das Open-Weights-Modell, das mit lokalen Checkpoints läuft und Text zu Bild, Bildbearbeitung, Layout-Boxen sowie Tiefensteuerung unterstützt
  * [Preise für Partner-Nodes](https://docs.comfy.org/de/tutorials/partner-nodes/pricing) für die aktuellen Credits



Zuletzt geändert am 24. Dezember 2026

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/moss/moss-image.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/moss/moss-image)

[MiniMax H3 Image](https://docs.comfy.org/de/tutorials/partner-nodes/minimax/minimax-h3-image)[GPT Image 2.6](https://docs.comfy.org/de/tutorials/partner-nodes/openai/gpt-image-2-6)
