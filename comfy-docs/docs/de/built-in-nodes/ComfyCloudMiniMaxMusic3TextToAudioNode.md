---
url: https://docs.comfy.org/de/built-in-nodes/ComfyCloudMiniMaxMusic3TextToAudioNode/
title: Comfy Cloud MiniMax Music 3 Text zu Audio [BETA] - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:08.491337+00:00
---

# Comfy Cloud MiniMax Music 3 Text zu Audio [BETA] - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/ComfyCloudMiniMaxMusic3TextToAudioNode/

Advanced

# Comfy Cloud MiniMax Music 3 Text zu Audio [BETA] - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Führt den Workflow MiniMax Music 3 auf einer Comfy Cloud GPU aus und gibt einen generierten Song zurück.

Seite kopierenSeite kopieren

Führt den Workflow MiniMax Music 3 auf einer Comfy Cloud GPU aus und gibt einen generierten Song zurück. Der Prompt gibt Stil, Instrumentierung und Stimmung vor; Gesangstexte werden gesungen statt beschrieben, und ein leerer Gesangstext führt zu einem Instrumentalstück. Dies ist ein Beta-Node und wird pro GPU-Sekunde abgerechnet.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`Prompt`| Beschreibung des Songs: Stil, Instrumentierung und Stimmung. Führende und nachfolgende Leerzeichen werden vor dem Absenden entfernt.| STRING| Ja| 1 bis 4096 Zeichen  
`Liedtext`| Zu singende Wörter. Leer lassen für ein Instrumental.| STRING| Nein| 0 bis 4096 Zeichen  
`Seed`| Zufälliger Seed, der das generierte Ergebnis steuert (Standard: 42).| INT| Ja| 0 bis 9223372036854775807  
`maximale Dauer`| Maximale Laufzeit des Tracks in Sekunden (Standard: 120.0). Das Modell kann den Song früher beenden.| FLOAT| Ja| 0.04 bis 360.0 (Schritt 0.04)  
`Audioqualität`| Ausgabe-Bitrate. `"V0"` ist variabel und die höchste Qualität der drei (Standard: `"V0"`).| COMBO| Ja| `"V0"`  
`"128k"`  
`"320k"`  
  
## Ausgaben

Ausgabenname| Beschreibung| Datentyp  
---|---|---  
`AUDIO`| Der generierte Song.| AUDIO  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ComfyCloudMiniMaxMusic3TextToAudioNode/de.md)

* * *

**Source fingerprint (SHA-256):** `defc8d97071f2eaef4b00c6df721f4d10756e4867fefa22c1db7b8c3aafb6b7b`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/ComfyCloudMiniMaxMusic3TextToAudioNode.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/ComfyCloudMiniMaxMusic3TextToAudioNode)

[Comfy Cloud MiniMax H3 Text zu Video [BETA]](https://docs.comfy.org/de/built-in-nodes/ComfyCloudMiniMaxH3TextToVideoNode)[Audiolautstärke anpassen](https://docs.comfy.org/de/built-in-nodes/AudioAdjustVolume)
