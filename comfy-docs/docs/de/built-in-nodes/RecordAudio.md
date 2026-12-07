---
url: https://docs.comfy.org/de/built-in-nodes/RecordAudio/
title: Audio aufnehmen - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:38:01.275838+00:00
---

# Audio aufnehmen - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/RecordAudio/

Audio

# Audio aufnehmen - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der Node RecordAudio lädt Audiodateien, die über die Audioaufnahme-Schnittstelle aufgenommen oder ausgewählt wurden.

Seite kopierenSeite kopieren

Der Node `RecordAudio` lädt Audiodateien, die über die Audioaufnahme-Schnittstelle aufgenommen oder ausgewählt wurden. Er verarbeitet die Audiodatei und wandelt sie in ein Wellenformformat um, das von anderen Audioverarbeitungs-Nodes im Workflow verwendet werden kann. Der Node erkennt automatisch die Abtastrate und bereitet die Audiodaten für die weitere Bearbeitung vor.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`Audio`| Die Audioaufnahme-Eingabe von der Audioaufnahme-Schnittstelle| AUDIO_RECORD| Ja| N/A  
  
## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`AUDIO`| Die verarbeiteten Audiodaten mit Wellenform- und Abtastrateninformationen| AUDIO  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/RecordAudio/de.md)

* * *

**Source fingerprint (SHA-256):** `ca4dde492ecc4f57fcf87b022162692e3123ee90cce51186433ff8f14f606b70`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/RecordAudio.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/RecordAudio)

[Audio-Vorschau](https://docs.comfy.org/de/built-in-nodes/PreviewAudio)[Audio speichern (FLAC) (VERALTET)](https://docs.comfy.org/de/built-in-nodes/SaveAudio)
