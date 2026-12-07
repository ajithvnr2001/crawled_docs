---
url: https://docs.comfy.org/de/built-in-nodes/SaveAudioMP3/
title: Audio speichern (MP3) (VERALTET) - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:38:09.848944+00:00
---

# Audio speichern (MP3) (VERALTET) - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/SaveAudioMP3/

Audio

# Audio speichern (MP3) (VERALTET) - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der Node SaveAudioMP3 speichert Audiodaten als MP3-Datei.

Seite kopierenSeite kopieren

Der Node SaveAudioMP3 speichert Audiodaten als MP3-Datei. Er nimmt eine Audio-Eingabe entgegen und exportiert sie in das Ausgabeverzeichnis, mit anpassbarem Dateinamen und Qualitätseinstellung; dabei werden Dateibenennung und MP3-Formatkonvertierung automatisch übernommen. **Dieser Node ist veraltet und könnte in zukünftigen Versionen entfernt werden.**

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`audio`| Die Audiodaten, die als MP3-Datei gespeichert werden sollen| AUDIO| Ja| -  
`filename_prefix`| Das Präfix für den Namen der Ausgabedatei (Standard: “audio/ComfyUI”)| STRING| Nein| -  
`quality`| Die Audioqualitätseinstellung für die MP3-Datei (Standard: “V0”)| COMBO| Nein| `"V0"`  
`"128k"`  
`"320k"`  
`prompt`| Interne Prompt-Daten, automatisch vom System bereitgestellt| PROMPT| Nein| -  
`extra_pnginfo`| Zusätzliche PNG-Informationen, automatisch vom System bereitgestellt| EXTRA_PNGINFO| Nein| -  
  
**Hinweis:** Wenn die Eingabe `audio` None ist (zum Beispiel, wenn das Quellvideo keine Audiospur hat), löst der Node einen ValueError aus.

## Ausgaben

Ausgabenname| Beschreibung| Datentyp  
---|---|---  
`audio`| Die Audiodaten, die als MP3-Datei gespeichert wurden| AUDIO  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/SaveAudioMP3/de.md)

* * *

**Source fingerprint (SHA-256):** `7d3b439dfd7cb211dd6568f6b5124bb225909dcf0ae150addc4ca226d947a4f0`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/SaveAudioMP3.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/SaveAudioMP3)

[Audio speichern (Erweitert)](https://docs.comfy.org/de/built-in-nodes/SaveAudioAdvanced)[Audio speichern (Opus) (VERALTET)](https://docs.comfy.org/de/built-in-nodes/SaveAudioOpus)
