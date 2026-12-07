---
url: https://docs.comfy.org/de/built-in-nodes/SaveAudio/
title: Audio speichern (FLAC) (VERALTET) - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:38:09.633611+00:00
---

# Audio speichern (FLAC) (VERALTET) - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/SaveAudio/

Audio

# Audio speichern (FLAC) (VERALTET) - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Dieser Node speichert Audiodaten in einer Datei im FLAC-Format.

Seite kopierenSeite kopieren

Dieser Node speichert Audiodaten in einer Datei im FLAC-Format. Er nimmt eine Audio-Eingabe entgegen und schreibt sie unter Verwendung des angegebenen Dateinamenpräfixes in das Ausgabeverzeichnis. Außerdem reicht er die Audiodaten an seinen Ausgang weiter. Dieser Node ist veraltet und sollte durch den aktuellen Save Audio-Node ersetzt werden.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`audio`| Die zu speichernden Audiodaten| AUDIO| Ja| -  
`filename_prefix`| Das Präfix für den Ausgabedateinamen (Standard: “audio/ComfyUI”)| STRING| Nein| -  
  
_Hinweis: Die Parameter`prompt` und `extra_pnginfo` sind ausgeblendet und werden automatisch vom System verarbeitet._ Wenn die Eingabe `audio` keine Daten empfängt (zum Beispiel, wenn das Quellvideo keine Audiospur hat), löst der Node einen Fehler aus und es wird keine Datei gespeichert.

## Ausgaben

Ausgabenname| Beschreibung| Datentyp  
---|---|---  
`audio`| Die Audiodaten, die an die Eingabe übergeben wurden, nach dem Speichern der Datei weitergeleitet| AUDIO  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/SaveAudio/de.md)

* * *

**Source fingerprint (SHA-256):** `6ac62d315f14213091cd179a05f0bbd51f1b1a5056bb5c06ca137d2b574d6017`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/SaveAudio.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/SaveAudio)

[Audio aufnehmen](https://docs.comfy.org/de/built-in-nodes/RecordAudio)[Audio speichern (Erweitert)](https://docs.comfy.org/de/built-in-nodes/SaveAudioAdvanced)
