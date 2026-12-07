---
url: https://docs.comfy.org/de/built-in-nodes/PairConditioningSetDefaultCombine/
title: Cond-Paar mit Standardwerten kombinieren - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:56.289215+00:00
---

# Cond-Paar mit Standardwerten kombinieren - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/PairConditioningSetDefaultCombine/

Hooks

# Cond-Paar mit Standardwerten kombinieren - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der PairConditioningSetDefaultAndCombine-Node legt Standard-Conditioning-Werte fest und kombiniert sie mit den eingegebenen Conditioning-Daten.

Seite kopierenSeite kopieren

Der **PairConditioningSetDefaultAndCombine** -Node legt Standard-Conditioning-Werte fest und kombiniert sie mit den eingegebenen Conditioning-Daten. Er nimmt positive und negative Conditioning-Eingaben zusammen mit ihren Standard-Gegenstücken entgegen und verarbeitet sie anschließend durch das Hook-System von ComfyUI, um finale Conditioning-Ausgaben zu erzeugen, die die Standardwerte einbeziehen.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`positive`| Die primäre positive Conditioning-Eingabe, die verarbeitet werden soll| CONDITIONING| Ja| -  
`negative`| Die primäre negative Conditioning-Eingabe, die verarbeitet werden soll| CONDITIONING| Ja| -  
`positive_DEFAULT`| Die standardmäßigen positiven Conditioning-Werte, die als Fallback verwendet werden sollen| CONDITIONING| Ja| -  
`negative_DEFAULT`| Die standardmäßigen negativen Conditioning-Werte, die als Fallback verwendet werden sollen| CONDITIONING| Ja| -  
`hooks`| Optionale Hook-Gruppe für benutzerdefinierte Verarbeitungslogik| HOOKS| Nein| -  
  
## Ausgaben

Ausgabenamen| Beschreibung| Datentyp  
---|---|---  
`positive`| Die verarbeitete positive Conditioning-Ausgabe mit einbezogenen Standardwerten| CONDITIONING  
`negative`| Die verarbeitete negative Conditioning-Ausgabe mit einbezogenen Standardwerten| CONDITIONING  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/PairConditioningSetDefaultCombine/de.md)

* * *

**Source fingerprint (SHA-256):** `dfa47d0fe02e81db8b68d20ae9b765c2518773f4f7fc8caf774cb870267dbb21`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/PairConditioningSetDefaultCombine.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/PairConditioningSetDefaultCombine)

[Kond.-Standardkombination festlegen](https://docs.comfy.org/de/built-in-nodes/ConditioningSetDefaultCombine)[DeprecatedCheckpointLoader](https://docs.comfy.org/de/built-in-nodes/DeprecatedCheckpointLoader)
