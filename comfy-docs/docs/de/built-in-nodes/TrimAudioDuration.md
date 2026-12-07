---
url: https://docs.comfy.org/de/built-in-nodes/TrimAudioDuration/
title: Audiodauer k\u00fcrzen - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:38:20.281443+00:00
---

# Audiodauer kürzen - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/TrimAudioDuration/

Audio

# Audiodauer kürzen - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der Node TrimAudioDuration ermöglicht das Ausschneiden eines bestimmten Zeitsegments aus einer Audiodatei.

Seite kopierenSeite kopieren

Der Node TrimAudioDuration ermöglicht das Ausschneiden eines bestimmten Zeitsegments aus einer Audiodatei. Sie können angeben, wann der Schnitt beginnen soll und wie lang der resultierende Audioclip sein soll. Der Node funktioniert, indem er Zeitwerte in Audio-Frame-Positionen umwandelt und den entsprechenden Abschnitt der Audiowellenform extrahiert.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`audio`| Die zu kürzende Audioeingabe| AUDIO| Ja| -  
`start_index`| Startzeit in Sekunden; kann negativ sein, um vom Ende zu zählen (unterstützt Sekundenbruchteile). Standard: 0.0| FLOAT| Ja| -0xffffffffffffffff bis 0xffffffffffffffff  
`duration`| Dauer in Sekunden. Standard: 60.0| FLOAT| Ja| 0.0 bis 0xffffffffffffffff  
  
**Hinweis:** Die Startzeit muss vor der Endzeit liegen und innerhalb der Audiolänge liegen. Negative Startwerte zählen vom Ende des Audios rückwärts. Wenn die Startzeit negativ ist, wird sie in eine Frame-Position umgewandelt, die vom Ende des Audios aus zählt. Die Start- und End-Frames werden auf die Audiogrenzen begrenzt. Wenn die Startzeit gleich der Endzeit ist oder diese überschreitet, gibt der Node einen Fehler aus.

## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`audio`| Das gekürzte Audiosegment mit der angegebenen Startzeit und Dauer| AUDIO  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/TrimAudioDuration/de.md)

* * *

**Source fingerprint (SHA-256):** `4f8c9f966fec8c1d1a1a2bb531014fe7460d61abbafdc367adb667a5044752ef`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/TrimAudioDuration.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/TrimAudioDuration)

[Audiokanäle aufteilen](https://docs.comfy.org/de/built-in-nodes/SplitAudioChannels)[SVD_img2vid_Conditioning](https://docs.comfy.org/de/built-in-nodes/SVD_img2vid_Conditioning)
