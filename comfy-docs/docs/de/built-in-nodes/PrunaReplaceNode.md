---
url: https://docs.comfy.org/de/built-in-nodes/PrunaReplaceNode/
title: PrunaReplaceNode - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2027-01-02T14:19:18.715390+00:00
---

# PrunaReplaceNode - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/PrunaReplaceNode/

Pruna

# PrunaReplaceNode - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Ersetzen Sie eine oder zwei Personen in einem Video durch die Personen von Ihren Fotos mit Pruna P-Video-2 Pro Replace.

Seite kopierenSeite kopieren

Ersetzen Sie eine oder zwei Personen in einem Video durch die Personen von Ihren Fotos mit Pruna P-Video-2 Pro Replace. Die Bewegung, die Kameraführung und der Ton des Videos bleiben erhalten, und die Ausgabe wird mit 24 fps gerendert.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`video`| Quellvideo, 1 bis 120 Sekunden lang, mit einem Seitenverhältnis von 1:4 bis 4:1.| VIDEO| Ja| 1 bis 120 Sekunden; Seitenverhältnis 1:4 bis 4:1  
`images`| Ein Foto pro neuer Person. Zwei Fotos sind für zwei Personen: Ohne Prompt ersetzen sie die Personen von links nach rechts, und wenn das Video nur eine Person zeigt, wird eine zweite hinzugefügt.| AUTOGROW| Ja| 1 bis 2 Bilder  
`prompt`| Optional: wer durch wen ersetzt wird. Wenn das Video mehrere Personen oder Schnitte enthält, geben Sie an, wer in jeder Einstellung ersetzt werden soll, zum Beispiel: „In jeder Einstellung nur die junge Frau durch die Frau aus Bild 1 ersetzen. Den alten Mann unverändert lassen.“ (Standard: leer) Bis zu 5000 Zeichen.| STRING| Ja| Bis zu 5000 Zeichen  
`resolution`| Ausgabeauflösung (Standard: `"768p"`).| COMBO| Ja| `"480p"`  
`"768p"`  
`"1080p"`  
`"2k"`  
`"4k"`  
`seed`| Der Seed steuert, ob der Node erneut ausgeführt werden soll; die Ergebnisse sind unabhängig vom Seed nicht deterministisch (Standard: 42).| INT| Ja| 0 bis 2147483647  
Schritt: 1  
  
**Hinweise:**

  * Verbinden Sie mindestens ein Foto der neuen Person; der Node löst einen Fehler aus, wenn kein Foto verbunden ist.
  * Das Quellvideo muss 1 bis 120 Sekunden lang sein und ein Seitenverhältnis von 1:4 bis 4:1 haben. Der Prompt akzeptiert höchstens 5000 Zeichen.
  * Wenn das Quellvideo eine Audiospur hat, bleibt diese in der Ausgabe erhalten.



## Ausgaben

Ausgabenname| Beschreibung| Datentyp  
---|---|---  
`video`| Das Video mit den ersetzten Personen.| VIDEO  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/PrunaReplaceNode/de.md)

* * *

**Source fingerprint (SHA-256):** `fdc507c234137b3894d21dc7eef80319604985011ad71d0f8abaddae513fab08`

Zuletzt geändert am 1. Januar 2027

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/PrunaReplaceNode.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/PrunaReplaceNode)

[PrunaLipsyncNode](https://docs.comfy.org/de/built-in-nodes/PrunaLipsyncNode)[Pruna P-Video-2 Text zu Video](https://docs.comfy.org/de/built-in-nodes/PrunaTextToVideoNode)
