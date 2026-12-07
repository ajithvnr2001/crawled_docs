---
url: https://docs.comfy.org/de/built-in-nodes/HeyGenVideoTranslateNode/
title: HeyGen Video\u00fcbersetzung - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:26.545419+00:00
---

# HeyGen Videoübersetzung - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/HeyGenVideoTranslateNode/

Heygen

# HeyGen Videoübersetzung - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Übersetzen Sie ein gesprochenes Video mit Voice-Cloning und Lip-Sync in eine andere Sprache.

Seite kopierenSeite kopieren

Übersetzen Sie ein gesprochenes Video mit Voice-Cloning und Lip-Sync in eine andere Sprache. Dieser Node klont die Stimme des ursprünglichen Sprechers und animiert den Mund neu, damit er zur übersetzten Sprachausgabe passt, wodurch ein natürlich wirkendes Ergebnis entsteht.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`video`| Video mit zu übersetzender Sprachaufnahme.| VIDEO| Ja| -  
`output_language`| Zielsprache für das übersetzte Video.| COMBO| Ja| ”Arabic"  
"Bengali"  
"Chinese"  
"Danish"  
"Dutch"  
"English"  
"French"  
"German"  
"Greek"  
"Hindi"  
"Indonesian"  
"Italian"  
"Japanese"  
"Korean"  
"Malay"  
"Polish"  
"Portuguese"  
"Russian"  
"Spanish"  
"Swedish"  
"Tamil"  
"Telugu"  
"Thai"  
"Turkish"  
"Ukrainian"  
"Vietnamese”  
`mode`| ’speed’ ist schneller; ‘precision’ erzeugt Lip-Sync in höherer Qualität zu einem höheren Preis. (Standard: “speed”)| COMBO| Ja| ”speed"  
"precision”  
`translate_audio_only`| Nur die Audiospur austauschen, wobei die ursprünglichen Mundbewegungen beibehalten werden (kein Lip-Sync). (Standard: False)| BOOLEAN| Nein| True  
False  
`speaker_count`| Anzahl der Sprecher im Video. 0 = automatisch erkennen. Werte über 0 werden als Anzahl der Sprecher an die API gesendet. (Standard: 0)| INT| Nein| 0 bis 10  
`seed`| Wird nicht an HeyGen gesendet; ändern Sie ihn, um einen erneuten Durchlauf zu erzwingen. (Standard: 42)| INT| Nein| 0 bis 2147483647  
  
## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`video`| Das übersetzte Video mit angewendetem Voice-Cloning und Lip-Sync.| VIDEO  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/HeyGenVideoTranslateNode/de.md)

* * *

**Source fingerprint (SHA-256):** `709438c0c713d6db750643cc48f75352c6f293ae1ff2fd82c1bacb03b2581923`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/HeyGenVideoTranslateNode.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/HeyGenVideoTranslateNode)

[HeyGen-Sprechendes Foto](https://docs.comfy.org/de/built-in-nodes/HeyGenTalkingPhotoNode)[Higgsfield Genjutsu Motion Transfer](https://docs.comfy.org/de/built-in-nodes/HiggsfieldMotionTransferNode)
