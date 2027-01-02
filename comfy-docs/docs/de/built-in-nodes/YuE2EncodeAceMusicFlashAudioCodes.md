---
url: https://docs.comfy.org/de/built-in-nodes/YuE2EncodeAceMusicFlashAudioCodes/
title: YuE2 ACE Music Flash Audio-Codes kodieren - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2027-01-02T14:19:19.377262+00:00
---

# YuE2 ACE Music Flash Audio-Codes kodieren - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/YuE2EncodeAceMusicFlashAudioCodes/

Yue2

# YuE2 ACE Music Flash Audio-Codes kodieren - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der Node YuE2 Encode ACE Music Flash Audio Codes kodiert die Audiocodes, die von ACE Music Flash Generate Music erzeugt wurden, mit dem YuE2-Textencoder.

Seite kopierenSeite kopieren

Der Node YuE2 Encode ACE Music Flash Audio Codes kodiert die Audiocodes, die von ACE Music Flash Generate Music erzeugt wurden, mit dem YuE2-Textencoder. Er tokenisiert den Stil und den Liedtext zusammen mit diesen Audiocodes und gibt YuE2-Conditioning sowie die Länge in Sekunden zurück, die mit Empty YuE2 Latent Audio verbunden wird.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`clip`| CLIP aus dem YuE2-Checkpoint.| CLIP| Ja| N/A  
`Konditionierung`| Conditioning aus ACE Music Flash Generate Music.| CONDITIONING| Ja| N/A  
`Stil`| Textbeschreibung des Musikstils. Unterstützt mehrere Zeilen und dynamische Prompts.| STRING| Ja| Mehrzeiliger Text  
`Liedtext`| Der zu kodierende Liedtext. Unterstützt mehrere Zeilen und dynamische Prompts.| STRING| Ja| Mehrzeiliger Text  
  
**Hinweis:** Die Eingabe `conditioning` muss genau eine Sequenz von Audiocodes aus ACE Music Flash Generate Music enthalten, und das CLIP muss aus einem YuE2-Checkpoint stammen; andernfalls gibt der Node einen Fehler aus.

## Ausgaben

Ausgabenname| Beschreibung| Datentyp  
---|---|---  
`CONDITIONING`| YuE2-Conditioning, das aus dem Stil, dem Liedtext und den eingegebenen Audiocodes erstellt wurde.| CONDITIONING  
`Sekunden`| Dauer der kodierten Musik in Sekunden. Verbinden Sie diesen Wert mit Empty YuE2 Latent Audio.| FLOAT  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/YuE2EncodeAceMusicFlashAudioCodes/de.md)

* * *

**Source fingerprint (SHA-256):** `cc0eef8a124e1c62db156bdc9a1434763b034de77e1671e909615aa12d82d8a8`

Zuletzt geändert am 1. Januar 2027

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/YuE2EncodeAceMusicFlashAudioCodes.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/YuE2EncodeAceMusicFlashAudioCodes)

[SheetSage2-Audio zu ABC](https://docs.comfy.org/de/built-in-nodes/SheetSage2AudioToABC)[YuE2 ABC generieren](https://docs.comfy.org/de/built-in-nodes/YuE2GenerateABC)
