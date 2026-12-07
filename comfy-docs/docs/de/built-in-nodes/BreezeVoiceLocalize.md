---
url: https://docs.comfy.org/de/built-in-nodes/BreezeVoiceLocalize/
title: Breeze-Sprachlokalisierung - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:00.652752+00:00
---

# Breeze-Sprachlokalisierung - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/BreezeVoiceLocalize/

Audio

# Breeze-Sprachlokalisierung - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Erstellt eine Kopie einer Stimme, die eine andere Sprache muttersprachlich spricht, anstatt eine Fremdsprache mit ihrem ursprünglichen Akzent vorzulesen.

Seite kopierenSeite kopieren

Erstellt eine Kopie einer Stimme, die eine andere Sprache muttersprachlich spricht, anstatt eine Fremdsprache mit ihrem ursprünglichen Akzent vorzulesen. Die Kopie wird in Ihrem Konto gespeichert und mit einer Audiovorschau zurückgegeben.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`Stimme`| Zu kopierende Breeze-Stimme.| BREEZE_VOICE| Ja| -  
`Sprache`| Sprache, die die neue Stimme spricht. Standard: `"English"`.| COMBO| Ja| Mehrere Optionen verfügbar  
`Seed`| Steuert, ob der Node erneut ausgeführt wird; die Ergebnisse sind unabhängig vom Seed nicht deterministisch. Standard: 42.| INT| Nein| 0 bis 2147483647  
  
## Ausgaben

Ausgabenname| Beschreibung| Datentyp  
---|---|---  
`voice`| Die lokalisierte Kopie der Stimme, benannt nach der Originalstimme und der Sprache.| BREEZE_VOICE  
`preview`| Audiovorschau der lokalisierten Stimme.| AUDIO  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/BreezeVoiceLocalize/de.md)

* * *

**Source fingerprint (SHA-256):** `a997fbc3426669f6e5725c455f49f3e16d5e14806ea3fac26657459f63e99db1`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/BreezeVoiceLocalize.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/BreezeVoiceLocalize)

[Breeze-Stimmendesign](https://docs.comfy.org/de/built-in-nodes/BreezeVoiceDesign)[Breeze-Stimmenremix](https://docs.comfy.org/de/built-in-nodes/BreezeVoiceRemix)
