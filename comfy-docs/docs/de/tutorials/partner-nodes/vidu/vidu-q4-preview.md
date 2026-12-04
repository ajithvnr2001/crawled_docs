---
url: https://docs.comfy.org/de/tutorials/partner-nodes/vidu/vidu-q4-preview/
title: Vidu Q4 Preview in ComfyUI: Bild und Referenz zu Video - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:53.507019+00:00
---

# Vidu Q4 Preview in ComfyUI: Bild und Referenz zu Video - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/vidu/vidu-q4-preview/

## Auf dieser Seite

Nach oben

  * Verfügbare Workflows
    * Bild zu Video
    * Referenz zu Video
    * Workflow-Übersicht
    * Schritte zum Ausführen
  * Node-Steuerung
  * Prompting-Tipps
  * Loslegen



Vidu

# Vidu Q4 Preview in ComfyUI: Bild und Referenz zu Video

Seite kopierenSeite kopieren

Generieren Sie mit den Vidu Q4 Preview Partner-Nodes in ComfyUI 3 bis 16 Sekunden Videos mit nativem Audio aus einem Startbild oder bis zu 15 Referenzbildern.

Seite kopierenSeite kopieren

**Vidu Q4 Preview** ist ein Video-Generierungsmodell von Vidu, das in ComfyUI über zwei Partner-Nodes verfügbar ist. Es erzeugt Clips von 3 bis 16 Sekunden mit nativem Audio, sodass Bild, Dialog und Toneffekte in einem einzigen Durchlauf aus dem Modell kommen. Die Ausgabe reicht von 540p bis 4K. In ComfyUI animiert die **Vidu Q4 Bild-zu-Video-Generierung** ein einzelnes erstes Bild mit einem optionalen Prompt, und die **Vidu Q4 Referenz-zu-Video-Generierung** erstellt einen Clip aus bis zu 15 Referenzbildern, optionalem Referenzaudio und einem Prompt. Beide sind Cloud-API-Nodes: Sie benötigen ein Comfy-Konto mit Credits und laden kein lokales Modell herunter. Die Preise pro Sekunde finden Sie unter [Preise für Partner-Nodes](https://docs.comfy.org/de/tutorials/partner-nodes/pricing). Bild zu Video behält das Seitenverhältnis des Eingabebildes bei. Referenz zu Video verwendet ein explizites `aspect_ratio`, und beide Nodes bieten `duration`, `resolution` und einen `audio`-Schalter.

## Verfügbare Workflows

### Bild zu Video

Animieren Sie ein einzelnes Bild. Das Bild ist das erste Frame des Clips und die Ausgabe behält sein Seitenverhältnis bei; schneiden Sie das Bild daher zu, wenn Sie eine andere Form benötigen. Der Prompt ist optional und beschreibt, was in der Einstellung passiert. ![Vidu Q4 Preview: Workflow-Vorschau für Bild zu Video](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_vidu_q4_preview_i2v-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Vidu Q4 Preview: Image to Video“ suchen

**Eingabematerial**

## model_turquoise_yellow_outfit.png

In den `LoadImage`-Node laden, der den Vidu Q4 Image-to-Video-Node speist

### Referenz zu Video

Erstellen Sie einen Clip aus Referenzbildern, optionalem Referenzaudio und einem Prompt. Verbinden Sie bis zu 15 Referenzbilder und bis zu 3 Audioclips und sprechen Sie diese im Prompt der Reihe nach an: `image 1`, `image 2` und so weiter. Die Vorlage verwendet zwei Referenzbilder, damit eine Figur und ein Requisit über die Einstellung hinweg konsistent bleiben. ![Vidu Q4 Preview: Workflow-Vorschau für Referenz zu Video](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_vidu_q4_preview_r2v-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Vidu Q4 Preview: Reference to Video“ suchen

**Eingabematerialien**

## clay_man_smiley_sweater.png

In den zweiten Referenzbild-Slot laden · `image 2`

## yellow_fuzzy_smiley.png

In den ersten Referenzbild-Slot laden · `image 1`

### Workflow-Übersicht

Beide Vorlagen verwenden einen kleinen Node-Graph:

  * **LoadImage** : liefert das erste Frame (Bild zu Video) oder die Referenzbilder (Referenz zu Video)
  * **Vidu4ImageToVideoNode** / **Vidu4ReferenceVideoNode** : die zentralen Nodes, konfiguriert mit dem Modell `Vidu Q4 Preview`
  * **SaveVideo** : schreibt den fertigen Clip



### Schritte zum Ausführen

  1. **Eingabe laden** : Legen Sie das erste Frame für Bild zu Video oder die Referenzbilder für Referenz zu Video fest
  2. **Modell auswählen** : Behalten Sie `Vidu Q4 Preview` auf dem Node
  3. **Auflösung und Dauer wählen** : von `540p` bis `4K` und 3 bis 16 Sekunden
  4. **Audio umschalten** : eingeschaltet lassen, um Dialoge und Toneffekte zu behalten, für einen stummen Clip ausschalten
  5. **Klicken Sie auf Queue** oder drücken Sie `Ctrl+Enter`, um zu generieren



## Node-Steuerung

Steuerelement| Werte| Gilt für| Wirkung  
---|---|---|---  
`image`| ein Bild| Image to Video| Erstes Einzelbild des Clips. Das Seitenverhältnis muss zwischen 1:5 und 5:1 liegen  
`reference_images`| bis zu 15| Reference to Video| Ein Bild pro Slot; ein Batch auf einem einzelnen Slot zählt pro Bild. Adressieren Sie sie im Prompt der Reihenfolge nach als `image 1`, `image 2`  
`reference_audios`| bis zu 3, jeweils 3 bis 12 Sekunden| Reference to Video| Stimmreferenzen. Es wird nur die Stimme verwendet, nicht der Wortlaut. Erfordert, dass `audio` aktiviert ist. Weisen Sie im Prompt eine Stimme zu, zum Beispiel `image 1 says "Hello!" in the voice from audio 1`  
`prompt`| Text, bis zu 5000 Zeichen| beide Nodes| Optional für Image to Video, erforderlich für Reference to Video  
`aspect_ratio`| `16:9`, `9:16`, `1:1`, `3:4`, `4:3`| Reference to Video| Seitenverhältnis der Ausgabe. Image to Video richtet sich stattdessen nach dem Eingabebild  
`resolution`| `540p`, `720p`, `1080p`, `2K`, `4K`| beide Nodes| Auflösung der Ausgabe, Standard `720p`  
`duration`| 3 bis 16 Sekunden| beide Nodes| Schieberegler, Standard 5  
`audio`| on (Standard), off| beide Nodes| Behält natives Audio bei, einschließlich Dialogen und Soundeffekten  
`seed`| Ganzzahl| beide Nodes| Ergebnisse können mit demselben Seed zwischen Durchläufen weiterhin variieren  
  
## Prompting-Tipps

  * **Beschreiben Sie die Aufnahme, den gesprochenen Text und den Ton**. Das Modell rendert Bild und Audio zusammen, schreiben Sie also die Aktion, den gesprochenen Text in Anführungszeichen und die Atmosphäre in denselben Prompt.
  * **Bezeichnen Sie Referenzen nach ihrer Reihenfolge**. Referenzbilder werden als `image 1`, `image 2` adressiert. Geben Sie an, was jedes davon behalten soll, zum Beispiel das Gesicht und das Outfit einer Figur aus `image 1`.
  * **Schreiben Sie Dialoge für eine Stimmreferenz**. Referenzaudio trägt die Stimme, nicht die Wörter, schreiben Sie also den Text in den Prompt und verweisen Sie auf eine Stimme, etwa `image 1 says "Welcome back!" in the voice from audio 1`.
  * **Halten Sie das Seitenverhältnis im erlaubten Bereich**. Referenzbilder müssen zwischen 1:5 und 5:1 liegen.
  * **Rechnen Sie mit Abweichungen zwischen Durchläufen**. Der Seed legt das Ergebnis nicht fest; dieselben Einstellungen können trotzdem eine andere Variante erzeugen.



## Loslegen

  1. ComfyUI aktualisieren auf die neueste Version
  2. In der Vorlagenbibliothek nach `Vidu Q4 Preview` suchen



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/vidu/vidu-q4-preview.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/vidu/vidu-q4-preview)

[Vidu Q3](https://docs.comfy.org/de/tutorials/partner-nodes/vidu/vidu-q3)[Wan3 0](https://docs.comfy.org/de/tutorials/partner-nodes/wan/wan3-0)
