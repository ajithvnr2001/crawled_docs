---
url: https://docs.comfy.org/de/built-in-nodes/ConvertDictionaryToString/
title: W\u00f6rterbuch in Zeichenfolge konvertieren - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:11.216759+00:00
---

# Wörterbuch in Zeichenfolge konvertieren - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/ConvertDictionaryToString/

Text

# Wörterbuch in Zeichenfolge konvertieren - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Dieser Node wandelt ein Dictionary (eine Sammlung von Schlüssel-Wert-Paaren) in einen Text-String im JSON-Format um.

Seite kopierenSeite kopieren

Dieser Node wandelt ein Dictionary (eine Sammlung von Schlüssel-Wert-Paaren) in einen Text-String im JSON-Format um. Sie können die Einrückungsebene steuern, um die Ausgabe lesbarer oder kompakter zu machen.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`Wörterbuch`| Das Dictionary, das in einen String umgewandelt werden soll| DICT| Ja| -  
`Einrückung`| Leerzeichen pro Einrückungsebene. 0 erzeugt einen kompakten einzeiligen String (Standard: 2)| INT| Nein| 0 bis 8  
  
## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`STRING`| Das in einen JSON-formatierten String umgewandelte Dictionary| STRING  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ConvertDictionaryToString/de.md)

* * *

**Source fingerprint (SHA-256):** `ae4e9889d5347acfc69166bac66f2ba63f5cd37dafab25a9e0aff6bfe7381219`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/ConvertDictionaryToString.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/ConvertDictionaryToString)

[Array in Zeichenfolge konvertieren](https://docs.comfy.org/de/built-in-nodes/ConvertArrayToString)[Text aus JSON extrahieren](https://docs.comfy.org/de/built-in-nodes/JsonExtractString)
