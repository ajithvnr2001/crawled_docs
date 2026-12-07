---
url: https://docs.comfy.org/de/built-in-nodes/SenseNovaInterleaveDecode/
title: SenseNova Interleave-Dekodierung - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:38:12.323501+00:00
---

# SenseNova Interleave-Dekodierung - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/SenseNovaInterleaveDecode/

Sensenova

# SenseNova Interleave-Dekodierung - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Wandelt den von SenseNova Conditioning hinterlassenen Interleave-Verlauf in nutzbaren Text, Bilder und Denken um.

Seite kopierenSeite kopieren

Wandelt den von SenseNova Conditioning hinterlassenen Interleave-Verlauf in nutzbaren Text, Bilder und Denken um. Führe ihn am Ende der Schleife aus, wobei „End Loop accumulate” deaktiviert ist, um alles zu sammeln, was das Modell in einem Durchlauf erzeugt hat.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`clip`| SenseNova CLIP-Modell, das zum Dekodieren der generierten Tokens verwendet wird.| CLIP| Ja| -  
`Conditioning`| Interleave-Conditioning von SenseNova Conditioning.| CONDITIONING| Ja| -  
`Samples`| Letzter KSampler-Pixel-Latent, erforderlich, wenn die Schleife mit einer Bildanforderung endete.| LATENT| Nein| -  
  
**Einschränkungen und Verhalten:**

  * Das Conditioning muss von SenseNova Conditioning in der Aufgabe `interleave` oder `self-correction` stammen; alles andere löst einen Fehler aus.
  * Wenn das Modell auf ein Bild wartet, verbinde die LATENT-Ausgabe des Samplers mit `samples`.
  * Referenzbilder, die zu Beginn des Laufs verbunden wurden, sind von der Ausgabe ausgeschlossen, und Bildkonsumenten werden übersprungen, wenn kein Bild generiert wurde.



## Ausgaben

Ausgabenname| Beschreibung| Datentyp  
---|---|---  
`text`| Aus dem Interleave-Verlauf dekodierter Text, wobei Bildmarker durch Leerzeilen ersetzt sind.| STRING  
`images`| Die Bilder, die das Modell während des Laufs generiert hat.| IMAGE  
`thinking`| Der Denktext des Modells, wenn es einen erzeugt hat.| STRING  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/SenseNovaInterleaveDecode/de.md)

* * *

**Source fingerprint (SHA-256):** `62c7ded50c1348e2242319209729a17d543d80e4d01ddf173cf8b77e4fd0be50`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/SenseNovaInterleaveDecode.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/SenseNovaInterleaveDecode)

[SenseNova Conditioning](https://docs.comfy.org/de/built-in-nodes/SenseNovaConditioning)[Trainingsdatensatz laden](https://docs.comfy.org/de/built-in-nodes/LoadTrainingDataset)
