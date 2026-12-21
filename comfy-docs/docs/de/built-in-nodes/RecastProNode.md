---
url: https://docs.comfy.org/de/built-in-nodes/RecastProNode/
title: Recast Pro - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-21T16:43:28.107426+00:00
---

# Recast Pro - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/RecastProNode/

Video

# Recast Pro - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Ersetzt eine oder zwei Personen oder Tiere in einem Video durch die Personen oder Tiere aus Ihren Fotos und behält Bewegung, Kamerabewegung

Seite kopierenSeite kopieren

Ersetzt eine oder zwei Personen oder Tiere in einem Video durch die Personen oder Tiere aus Ihren Fotos und behält Bewegung, Kamerabewegung, Schnitte und Ton des Videos bei. Verbinden Sie den Quellclip und 1 bis 10 Referenzfotos; ein optionaler Prompt legt fest, wer zu wem wird.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`video`| Quellvideo, 5 bis 45 Sekunden lang, mindestens 256x256.| VIDEO| Ja| 5 bis 45 Sekunden  
`reference_images`| 1 bis 10 Fotos der neuen Person oder des neuen Tieres bzw. der beiden neuen Personen oder Tiere, mindestens 256x256 mit einem Seitenverhältnis von 0.4 bis 2.5. Ohne Prompt müssen alle Fotos dieselbe Person bzw. dasselbe Tier zeigen.| AUTOGROW| Ja| 1 bis 10 Bilder  
`prompt`| Optional: Wer zu wem wird. Beziehen Sie sich auf die Fotos als @Image1, @Image2, …, z. B. ‘Ersetzen Sie den Mann links durch @Image1 und die Frau durch @Image2.’ Benennen Sie jedes Foto oder keines. Höchstens zwei Personen oder Tiere. Standard: leerer String.| STRING| Ja| 0 bis 20000 Zeichen  
`keep_original_outfit`| An: Die neuen Personen behalten immer die Kleidung der Personen, die sie ersetzen. Aus: Sie behalten sie ebenfalls, es sei denn, der Prompt verlangt die Kleidung aus den Fotos. Standard: False.| BOOLEAN| Ja| True  
False  
`resolution`| Ausgabeauflösung. Standard: `"720p"`.| COMBO| Ja| `"480p"`  
`"720p"`  
`"1080p"`  
`seed`| Der Seed steuert, ob der Node erneut ausgeführt werden soll; die Ergebnisse sind unabhängig vom Seed nicht deterministisch. Standard: 42.| INT| Ja| 0 bis 2147483647  
  
**Einschränkungen und Verhalten:**

  * Das Quellvideo muss 5 bis 45 Sekunden lang und mindestens 256x256 Pixel groß sein.
  * Jedes Referenzfoto muss mindestens 256x256 Pixel groß sein und ein Seitenverhältnis zwischen 0.4 und 2.5 haben.
  * Wenn der Prompt irgendein Foto benennt, muss jedes verbundene Foto benannt werden, und ein Name jenseits der Anzahl der verbundenen Fotos löst einen Fehler aus. Es sind nur zwei gültige Möglichkeiten zulässig: alle Fotos benennen oder keines.
  * Der Prompt ist auf 20000 Zeichen begrenzt.
  * Die Ausgabe umfasst höchstens zwei Personen oder Tiere; Bewegung, Kamerabewegung, Schnitte und Audio des Quellclips bleiben erhalten.



## Ausgaben

Ausgabenname| Beschreibung| Datentyp  
---|---|---  
`video`| Das Ergebnisvideo: der Quellclip, bei dem die Personen oder Tiere durch Ihre Referenzfotos ersetzt wurden.| VIDEO  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/RecastProNode/de.md)

* * *

**Source fingerprint (SHA-256):** `3146b6b577ef6874d0f7bea76e4e854e8d72bea821313a800832e0cab803aff5`

Zuletzt geändert am 21. Dezember 2026

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/RecastProNode.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/RecastProNode)

[PixVerse V7 Text zu Video](https://docs.comfy.org/de/built-in-nodes/PixverseV7TextToVideoNode)[VEED Fabric 2.0](https://docs.comfy.org/de/built-in-nodes/VeedFabric2Node)
