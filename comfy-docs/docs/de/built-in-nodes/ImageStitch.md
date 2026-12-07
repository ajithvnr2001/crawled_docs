---
url: https://docs.comfy.org/de/built-in-nodes/ImageStitch/
title: Bilder zusammenf\u00fcgen - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:31.663142+00:00
---

# Bilder zusammenfügen - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/ImageStitch/

Transform

# Bilder zusammenfügen - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Dieser Node ermöglicht es Ihnen, zwei Bilder in einer angegebenen Richtung (oben, unten, links, rechts) zusammenzufügen

Seite kopierenSeite kopieren

Dieser Node ermöglicht es Ihnen, zwei Bilder in einer angegebenen Richtung (oben, unten, links, rechts) zusammenzufügen, mit Unterstützung für Größenanpassung und Abstand zwischen den Bildern.

## Eingaben

Parametername| Beschreibung| Datentyp| Eingabetyp| Standard| Bereich  
---|---|---|---|---|---  
`Bild 1`| Das erste Bild, das zusammengefügt werden soll| IMAGE| Erforderlich| -| -  
`Bild 2`| Das zweite Bild, das zusammengefügt werden soll; wenn nicht angegeben, wird nur das erste Bild zurückgegeben| IMAGE| Optional| None| -  
`Richtung`| Die Richtung zum Zusammenfügen des zweiten Bildes: right, down, left oder up| STRING| Erforderlich| right| right/down/left/up  
`Bildgrößen abgleichen`| Ob die Größe des zweiten Bildes angepasst werden soll, damit es den Abmessungen des ersten Bildes entspricht| BOOLEAN| Erforderlich| True| True/False  
`Abstandsbreite`| Breite des Abstands zwischen den Bildern; muss eine gerade Zahl sein| INT| Erforderlich| 0| 0-1024  
`Abstandsfarbe`| Farbe des Abstands zwischen zusammengefügten Bildern| STRING| Erforderlich| white| white/black/red/green/blue  
  
> Bei `spacing_color`: Wenn andere Farben als “white/black” verwendet werden und `match_image_size` auf `false` gesetzt ist, wird der Padding-Bereich mit black gefüllt

## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`IMAGE`| Das zusammengefügte Bild| IMAGE  
  
## Workflow-Beispiel

Im folgenden Workflow verwenden wir 3 Eingabebilder unterschiedlicher Größe als Beispiele:

  * image1: 500x300
  * image2: 400x250
  * image3: 300x300

![workflow](https://mintcdn.com/dripart/r1WgNOrRhVXUBgky/images/built-in-nodes/ImageStitch/workflow.webp?fit=max&auto=format&n=r1WgNOrRhVXUBgky&q=85&s=d7fc26a57f9cfe0d2f6dfa1a3cad2ab6) **Erster Image-Stitch-Node**

  * `match_image_size`: false, die Bilder werden in ihren Originalgrößen zusammengefügt
  * `direction`: up, `image2` wird über `image1` platziert
  * `spacing_width`: 20
  * `spacing_color`: black

Ausgabebild 1: ![output1](https://mintcdn.com/dripart/r1WgNOrRhVXUBgky/images/built-in-nodes/ImageStitch/output-1.webp?fit=max&auto=format&n=r1WgNOrRhVXUBgky&q=85&s=671f720ee4cca028cc03d8abe9aecac0) **Zweiter Image-Stitch-Node**

  * `match_image_size`: true, das zweite Bild wird skaliert, um der Höhe oder Breite des ersten Bildes zu entsprechen
  * `direction`: right, `image3` erscheint auf der rechten Seite
  * `spacing_width`: 20
  * `spacing_color`: white

Ausgabebild 2: ![output2](https://mintcdn.com/dripart/r1WgNOrRhVXUBgky/images/built-in-nodes/ImageStitch/output-2.webp?fit=max&auto=format&n=r1WgNOrRhVXUBgky&q=85&s=4ed7e7cbfcc3f1f35866b4472b2e517d)

> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ImageStitch/de.md)

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/ImageStitch.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/ImageStitch)

[Bild drehen](https://docs.comfy.org/de/built-in-nodes/ImageRotate)[Bild zuschneiden (zufällig)](https://docs.comfy.org/de/built-in-nodes/RandomCropImages)
