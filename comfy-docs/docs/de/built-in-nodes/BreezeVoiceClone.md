---
url: https://docs.comfy.org/de/built-in-nodes/BreezeVoiceClone/
title: Breeze Voice Clone - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:00.010246+00:00
---

# Breeze Voice Clone - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/BreezeVoiceClone/

Audio

# Breeze Voice Clone - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Erstellt eine Breeze-Stimme aus einer Aufnahme eines einzelnen Sprechers.

Seite kopierenSeite kopieren

Erstellt eine Breeze-Stimme aus einer Aufnahme eines einzelnen Sprechers. Die Stimme wird in Ihrem Konto gespeichert und als Voice-Handle zurückgegeben, zusammen mit einer Audiovorschau, die zeigt, wie sie klingt.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`Audio`| Aufnahme eines einzelnen Sprechers, mindestens 3 Sekunden lang. Nur die ersten 60 Sekunden werden verwendet.| AUDIO| Ja| -  
`Hintergrundgeräusche entfernen`| Bereinigt die Aufnahme vor dem Klonen. Standard: false.| BOOLEAN| Nein| true  
false  
`Seed`| Steuert, ob der Node erneut ausgeführt wird; die Ergebnisse sind unabhängig vom Seed nicht deterministisch. Standard: 42.| INT| Nein| 0 bis 2147483647  
  
## Ausgaben

Ausgabenname| Beschreibung| Datentyp  
---|---|---  
`voice`| Die neue Breeze-Stimme für Breeze Text to Speech.| BREEZE_VOICE  
`preview`| Audiovorschau der geklonten Stimme.| AUDIO  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/BreezeVoiceClone/de.md)

* * *

**Source fingerprint (SHA-256):** `3c2e461a8e1a38bfa494a687f5b77a375e9e81c77964493181d7c622a682c56f`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/BreezeVoiceClone.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/BreezeVoiceClone)

[Breeze Text to Speech](https://docs.comfy.org/de/built-in-nodes/BreezeTextToSpeech)[Breeze-Stimmendesign](https://docs.comfy.org/de/built-in-nodes/BreezeVoiceDesign)
