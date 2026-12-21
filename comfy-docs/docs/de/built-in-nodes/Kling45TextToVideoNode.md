---
url: https://docs.comfy.org/de/built-in-nodes/Kling45TextToVideoNode/
title: Kling 4.5 Text zu Video - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-21T16:43:27.356903+00:00
---

# Kling 4.5 Text zu Video - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/Kling45TextToVideoNode/

Video

# Kling 4.5 Text zu Video - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Erzeugt ein Video mit Audio aus einem Text-Prompt mit dem Modell Kling 4.5.

Seite kopierenSeite kopieren

Erzeugt ein Video mit Audio aus einem Text-Prompt mit dem Modell Kling 4.5. Bei 480p ist das Ergebnis ein Entwurf: Verbinden Sie den `draft_id`-Ausgang des Nodes mit Kling 4.5 Draft to Final, um dasselbe Video in 1080p zu rendern.

## Eingaben

### Gemeinsame Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`model`| Modellauswahl. `"kling-4.5-preview"` rendert 480p-Entwürfe oder 1080p-Finalversionen mit einer Länge von 3 bis 45 Sekunden. Die Auswahl eines Modells blendet dessen Eingaben unten ein.| DYNAMIC_COMBO| Ja| `"kling-4.5-preview"`  
  
### kling-4.5-preview Eingaben

Diese Eingaben erscheinen, wenn `model` auf `"kling-4.5-preview"` gesetzt ist.

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`prompt`| Textbeschreibung des zu erzeugenden Videos. Muss mindestens ein Zeichen enthalten.| STRING| Ja| Mehrzeiliger Text  
`resolution`| Auflösung des Ausgabevideos. Ein 480p-Ergebnis ist ein Entwurf: Kling 4.5 Draft to Final verwandelt es in dasselbe Video in 1080p. Standard: `"480p"`.| COMBO| Ja| `"480p"`  
`"1080p"`  
`aspect_ratio`| Seitenverhältnis des Ausgabevideos. Standard: `"16:9"`.| COMBO| Ja| `"16:9"`  
`"9:16"`  
`"1:1"`  
`"21:9"`  
`"4:3"`  
`"3:4"`  
`duration`| Länge des erzeugten Videos in Sekunden. Standard: 5.| INT| Ja| 3 bis 45  
`seed`| Der Seed legt fest, ob der Node erneut ausgeführt werden soll; die Ergebnisse sind unabhängig vom Seed nicht deterministisch. Standard: 42.| INT| Ja| 0 bis 2147483647  
  
**Einschränkungen und Verhalten:**

  * Nur 480p-Ergebnisse sind Entwürfe. Wenn `resolution` auf `"1080p"` gesetzt ist, trennen Sie den `draft_id`-Ausgang; ein verknüpfter `draft_id` löst einen Fehler aus.
  * Der `draft_id`-Ausgang kennzeichnet die Aufgabe, sodass ein 480p-Ergebnis später durch Kling 4.5 Draft to Final in 1080p gerendert werden kann.



## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`video`| Das erzeugte Video, das nach Abschluss der Aufgabe vom Anbieter heruntergeladen wird.| VIDEO  
`draft_id`| Kling-ID eines 480p-Ergebnisses. Verbinden Sie sie mit Kling 4.5 Draft to Final, um die 1080p-Finalversion zu rendern.| STRING  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Kling45TextToVideoNode/de.md)

* * *

**Source fingerprint (SHA-256):** `564dac82fd84aba9fc4716c8d0eb0e1256e5cd7947e644ee12e18c18731045f6`

Zuletzt geändert am 21. Dezember 2026

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/Kling45TextToVideoNode.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/Kling45TextToVideoNode)

[Kling 4.5 Bild zu Video](https://docs.comfy.org/de/built-in-nodes/Kling45ImageToVideoNode)[LtxApiVideoLayoutToRender](https://docs.comfy.org/de/built-in-nodes/LtxApiVideoLayoutToRender)
