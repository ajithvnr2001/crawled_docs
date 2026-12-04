---
url: https://docs.comfy.org/de/tutorials/partner-nodes/minimax/minimax-h3-image/
title: MiniMax H3 Image API: Text zu Bild und Bildbearbeitung in ComfyUI - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:49.192863+00:00
---

# MiniMax H3 Image API: Text zu Bild und Bildbearbeitung in ComfyUI - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/minimax/minimax-h3-image/

## Auf dieser Seite

Nach oben

  * Wofür MiniMax H3 Image sich eignet
  * Text zu Bild
  * Bildbearbeitung
  * Optionen
  * Loslegen



MiniMax

# MiniMax H3 Image API: Text zu Bild und Bildbearbeitung in ComfyUI

Seite kopierenSeite kopieren

Erzeugen Sie 2K- oder 4K-Bilder aus einem Prompt oder bearbeiten Sie bis zu 16 Referenzbilder mit MiniMax H3 Image über die Partner-API von ComfyUI.

Seite kopierenSeite kopieren

MiniMax H3 Image ist das Bildmodell von MiniMax und in ComfyUI über den Partner-Node **MiniMax H3 Image** verfügbar. Text zu Bild und Bildbearbeitung verwenden denselben Node: Ohne verbundene Referenzbilder generiert er aus Ihrem Prompt, mit verbundenen Referenzen bearbeitet oder kombiniert er sie. Die Workflows laufen über Ihr Comfy API-Konto auf den Servern von MiniMax. Es gibt daher keine Modell-Downloads und keine lokale GPU zu verwalten.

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

## Wofür MiniMax H3 Image sich eignet

  * **2K- und 4K-Ausgabe** : Wählen Sie eine Größenstufe und ein Seitenverhältnis oder legen Sie eine exakte Breite und Höhe fest
  * **Bildbearbeitung** : Bearbeiten oder kombinieren Sie bis zu 16 Referenzbilder, die Sie im Prompt als `@Image1` bis `@Image16` ansprechen
  * **Prompt-Umschreibung** : MiniMax erweitert einen kurzen Prompt standardmäßig zu einer detaillierten Szenenbeschreibung und gibt den umgeschriebenen Prompt zusammen mit dem Bild zurück
  * **Postertaugliche Detailtiefe** : geeignet für Poster, Verpackungen und redaktionelle Bilder, die lesbaren Text und dichte Details erfordern



## Text zu Bild

Generieren Sie aus einem Prompt ein Bild in 2K oder 4K. ![Vorschau des MiniMax H3 Image Workflows für Text zu Bild](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_minimax_h3_image_t2i-1.webp)

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach “MiniMax-H3-Image: Text to Image (API)” suchen

## Bildbearbeitung

Verbinden Sie ein Quellbild und beschreiben Sie die Änderung. Nur das, was der Prompt verlangt, wird neu geschrieben. Die Vorlage fügt einer fertigen Renderingszene eine Frau hinzu und behält den Rest des Bildausschnitts bei. ![Vorschau des MiniMax H3 Image Edit-Workflows](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_minimax_h3_image_image_edit-1.webp)

## Workflow herunterladen

Laden Sie die JSON-Datei herunter oder suchen Sie in der Vorlagenbibliothek nach “MiniMax-H3-Image: Image Edit (API)”

**Eingabematerialien**

## surreal_rendering_modern.png

`LoadImage` · `surreal_rendering_modern.png`

## Optionen

Eingabe| Werte| Hinweise  
---|---|---  
`model`| `MiniMax-H3-Image`, `MiniMax-H3-Image-Highspeed`| In der Vorlage wechseln Sie die Dropdown-Liste `model`, um umzuschalten  
`size`| `2K`, `4K`, `custom`| 2K und 4K leiten Breite und Höhe aus dem Seitenverhältnis ab. `custom` übernimmt eine Breite und Höhe von jeweils 512 bis 7680 px, mit insgesamt 655,360 bis 20,000,000 px und einem Seitenverhältnis von höchstens 3:1  
`aspect_ratio`| `auto` plus 15 feste Seitenverhältnisse| `auto` folgt dem Prompt, oder dem Referenzbild, wenn eines verbunden ist  
`enhance_prompt`| standardmäßig aktiviert| MiniMax schreibt den Prompt zuerst in eine detaillierte Szenenbeschreibung um. Bearbeitungen werden immer erweitert, daher wirkt sich das Deaktivieren nur auf Text zu Bild aus, das dann ein festes Seitenverhältnis oder eine benutzerdefinierte Größe benötigt  
`images`| bis zu 16| Referenzbilder zum Bearbeiten und Kombinieren. Verweisen Sie in Verbindungsreihenfolge im Prompt mit `@Image1`, `@Image2` und so weiter auf sie  
  
Prompts können bis zu 8,000 Zeichen lang sein, wenn Referenzbilder verbunden sind. Der Node gibt außerdem den umgeschriebenen `revised_prompt` neben dem Bild zurück.

## Loslegen

  1. Aktualisieren Sie ComfyUI auf Version 0.45.1 oder höher.
  2. Suchen Sie in der Vorlagenbibliothek nach `MiniMax-H3-Image`.



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/minimax/minimax-h3-image.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/minimax/minimax-h3-image)

[Muse Image](https://docs.comfy.org/de/tutorials/partner-nodes/meta/muse-image)[GPT Image 2.6](https://docs.comfy.org/de/tutorials/partner-nodes/openai/gpt-image-2-6)
